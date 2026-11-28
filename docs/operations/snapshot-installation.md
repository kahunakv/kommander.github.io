# Snapshot Installation

Snapshot installation repairs a node that is too far behind to catch up from the log. If there is no snapshot installation, a node that was offline during a compaction can't catch up. A new node that joins after a compaction also can't catch up.

Kommander starts snapshot installation automatically. However, Kommander doesn't know the format of your application state. Your application must supply the export and the import. Register the transfer hook that your state needs on all nodes, before `JoinCluster`. Kommander has three hooks.

- `RegisterPartitionStateTransfer` repairs a lagging replica of a user partition. If it is not registered, Kommander uses the range hook below.
- `RegisterStateMachineTransfer` moves a key range during a split or a merge.
- `RegisterSystemStateTransfer` repairs the application state on partition `0`.

If no suitable hook is registered, a follower below the compaction floor can't catch up. `GetSnapshotStatuses` on the leader then shows `Unproducible = true` for that follower. Read this page to implement the hooks correctly, and to size the memory and the timeouts of a transfer.

Kommander uses snapshot installation when ordinary log backfill cannot repair a node that lags behind. Backfill is the transfer of missing committed log entries from the leader.

Backfill works while the leader has the missing committed log entries. Compaction removes those entries. After that, a follower or a learner needs a compact snapshot of the application state. The individual log records are no longer available.

## When Kommander Uses It

Snapshot installation can happen in five cases.

- A follower is below the compaction floor of the leader.
- A learner joins after the compaction of old history.
- The application deltas on partition `0` need a repair of the whole state.
- A split or a merge of a user partition needs a move of the range state.
- A replica asks the leader for a forced reseed because its application projection is missing or untrusted.

Snapshot installation is a fallback after log repair cannot produce the missing committed entries. If the leader has the needed log range, Kommander prefers backfill because it is smaller and preserves ordinary log convergence.

Kommander selects the snapshot kind from the partition and the registered transfer hooks.

| Snapshot kind | Used for | Required hook |
| --- | --- | --- |
| `Range` | The move of a user-partition range for a split or a merge. It is also the fallback for the catch-up of a user partition when `IRaftPartitionStateTransfer` is not registered. The fallback calls `ExportRange` with a boundless plan. It works only if your `ExportRange` can serve a whole partition. | `IRaftStateMachineTransfer` |
| `PartitionState` | All the application state of a user partition, for the catch-up of a lagging replica. | `IRaftPartitionStateTransfer` |
| `SystemState` | All the application state on partition `0`. | `IRaftSystemStateTransfer` |

Partition `0` is reserved for system-wide state. An application write there must use a log type of its choice, other than `_RaftSystem`.

## Implement The Partition State Transfer

Implement `IRaftPartitionStateTransfer` when your application has state for user partitions and the cluster compacts its WAL. This hook is the primary way to seed a replica under [replica placement](../guides/replica-placement.md). A new replica of a range whose WAL is already compacted catches up this way, or through the range fallback if your `ExportRange` can export all of a partition.

```csharp
public interface IRaftPartitionStateTransfer
{
    Task<Stream> ExportPartitionState(int partitionId, long upToIndex, CancellationToken ct);
    Task ImportPartitionState(int partitionId, Stream snapshot, CancellationToken ct);
}
```

Register it on all nodes that can host or lead a user partition. The leader needs the export, and the follower needs the import. The registration is not replicated.

```csharp
raft.RegisterPartitionStateTransfer(new OrderStoreTransfer(store));
```

The implementation must follow five rules.

- `ExportPartitionState` must include at least all entries applied up to `upToIndex`. It can include newer state, for example from an MVCC snapshot. If it includes less, data is lost.
- The receiver replays the retained entries above `upToIndex` onto the imported state. An entry that the snapshot already contains must therefore have no effect when it is applied again.
- `ImportPartitionState` must replace the state of the partition atomically. A crash during the import must leave the old state intact.
- Kommander can call `ImportPartitionState` more than once for the same snapshot. A repeated import must give the same result.
- Both methods run on background tasks. If one instance serves several partitions, it must be thread-safe.

Kommander reads the exported stream in chunks, and then disposes it.

:::warning Mixed-version clusters
A node with an older Kommander version does not know the `PartitionState` snapshot kind. That node gives the snapshot to `IRaftStateMachineTransfer.ImportRange` instead. This means that your application receives data in the wrong format. During a rolling upgrade, do not register the partition-state transfer until all nodes have a version that supports it.
:::

## Receive Contract

Kommander divides a large snapshot into bounded chunks. The chunks of one transfer carry the same session metadata.

- `SessionId`
- `PartitionId`
- `SnapshotIndex`
- `LeaderTerm`
- `LeaderEndpoint`
- `LastIncludedTerm`
- `SnapshotKind`.

The receiver processes the chunks in order only. An exact duplicate of the immediately previous chunk counts as an idempotent success. A skipped, reordered, or negative chunk is refused, and the receiver drops the session. A chunk that changes the metadata is also refused.

## Bounded Memory

The in-progress receive sessions on a follower are bounded.

| Setting | Default | Description |
| --- | ---: | --- |
| `SnapshotReceiveSessionTtl` | `30 s` | The idle time before the next receive sweep expires an incomplete receive session. |
| `SnapshotMaxPendingSessions` | `8` | The maximum number of concurrent receive sessions across all partitions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | The maximum total bytes that the active sessions and the sessions in install hold in a buffer. |
| `SnapshotStagingDirectory` | `null` | A node-private directory for snapshot spill files. `null` means that all receive sessions stay in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | The resident staging budget when a spill directory is configured. `0` stages all sessions on disk. |
| `AllowLegacySnapshotSenders` | `false` | **Safety option.** Allows snapshot senders that do not fill the leader fields and the boundary fields. See the warning below. |
| `SnapshotTransferStepTimeout` | `2 min` | The maximum time an outbound export step, stream read, or chunk send may make no progress before Kommander fails that attempt and retries later. |
| `SnapshotChunkAckTimeout` | `15 s` | The maximum time a sender waits for one chunk acknowledgement. This is also the transport deadline for the chunk request on supported transports. |
| `SnapshotRescueMaxConsecutiveCycles` | `3` | Consecutive below-floor rescue cycles before the leader trips a convergence breaker for that follower. |
| `SnapshotRescueProbeInterval` | `5 min` | How often the leader allows one probe rescue while the breaker is tripped. |
| `SnapshotExportRetryCacheMaxBytes` | `64 MiB` | Maximum snapshot export kept in memory for retries at the same snapshot index. Larger snapshots stream and aren't cached for retries. |
| `ReseedRequestTimeout` | `3 min` | Maximum time a follower-requested reseed may hold committed applies while waiting for the forced snapshot. |
| `WalStallWarnThreshold` | `500 ms` | Pending WAL-write age at which snapshot open or transfer is deferred for a durable-write stall. |

:::warning Safety option
With `AllowLegacySnapshotSenders = true`, the receiver allows snapshot chunks that carry no leader term or endpoint. A chunk from a superseded leader then cannot be fenced by term. Turn it on only while you must accept such a sender, and turn it off again afterward.
:::

A new session or a new chunk can exceed the count cap or the byte cap. Kommander then evicts the pending sessions with the oldest activity first. A single snapshot that can't fit in `SnapshotMaxPendingBytes` is refused.

A completed snapshot is charged against the byte cap until its install ends. Therefore, a slow application import can't make the total staged data grow past the cap.

If `SnapshotStagingDirectory` isn't set, `SnapshotMaxPendingBytes` is both the memory limit and the largest snapshot the node can receive. With a directory configured, the same option bounds memory and spill files together, while `SnapshotStagingMemoryBytes` bounds only resident staged bytes. A session moves to a spill file before its next chunk would exceed the resident budget. This lets a memory-limited node receive a partition snapshot larger than its heap budget.

The directory must be private to one Kommander node. Session cleanup removes normal spill files, and startup removes files left by a crash. A full disk or another spill write failure fails only that receive session; the sender retries through the normal path.

Snapshot receive staging uses a segmented buffer, which avoids repeated growth-copy costs for large snapshots. The memory overhead also stays closer to the data that is actually staged. The configured caps are counted in payload bytes.

A receiver doesn't open a new snapshot session while its local WAL has a durable-write stall at or above `WalStallWarnThreshold`. The snapshot could not install until the disk answers, and buffering it would only consume the bounded receive budget. The leader retries after the stall clears.

## Chunk Outcomes

Snapshot chunk acknowledgements carry a typed `SnapshotInstallOutcome`.

| Outcome | Meaning |
| --- | --- |
| `ChunkAccepted` | A non-terminal chunk was staged in order. It doesn't tell you yet whether the final installation succeeds. |
| `InstallPending` | The snapshot is staged and an install for this partition is queued or running. The sender polls for its outcome. |
| `Installed` | The application import completed and the durable WAL boundary was written. |
| `SkippedAlreadyCovered` | No import ran. Either the receiver's application already applied entries above this index, or the receiver already had a compatible snapshot boundary at or above it. |
| `NoInstall` | A status query found no running install or retained outcome for the named session. The sender restarts the transfer. |
| `Rejected` | The chunk or install was refused. The sender records a failure and retries later. |

The terminal chunk starts installation on the partition executor and returns `InstallPending` as soon as the snapshot is staged and verified. The leader then sends status queries until the receiver returns `Installed`, `SkippedAlreadyCovered`, or a failure. This means that a slow import isn't misclassified as a failed chunk.

```mermaid
sequenceDiagram
    participant L as Leader
    participant R as Follower receiver
    participant X as Follower partition executor
    participant A as Application import hook
    loop each non-terminal chunk, in order
        L->>R: chunk with session metadata
        R-->>L: ChunkAccepted
    end
    L->>R: terminal chunk
    R->>X: queue the install
    R-->>L: InstallPending
    Note over X: reject a stale leader, adopt a higher term
    X->>A: import the snapshot
    A-->>X: import done
    Note over X: durable CommittedCheckpoint at SnapshotIndex
    Note over X: seed commit and apply frontiers
    loop until a terminal outcome
        L->>R: install status query
        R-->>L: InstallPending, Installed, SkippedAlreadyCovered, or Rejected
    end
```

Only one install per partition can be queued or running. During the install, the receiver doesn't stage another snapshot for that partition. A retry or a new leader finds the existing install and waits for its outcome. It doesn't export and buffer a duplicate.

A terminal success means the receiver's boundary covers the snapshot index, but `Installed` and `SkippedAlreadyCovered` tell you whether the receiver actually imported state during this attempt. A missing outcome is treated as `Rejected`.

`SnapshotChunkAckTimeout` bounds one request/response for a chunk or install-status query. It does not bound the duration of the application import. `SnapshotTransferStepTimeout` bounds the export and the stream reads. It also bounds how long an install can go before it shows progress. For a chunk send, the effective timeout is the smaller of the two.

`GetSnapshotStatuses(partitionId)` sets `AwaitingInstall` and `AwaitingInstallIndex` while a transfer has finished sending and waits for the receiver's install. `InFlightFor` can exceed `SnapshotTransferStepTimeout` in this state when the importer continues to report progress.

## Rescue Breaker And Retry Cache

Snapshot rescue handles a follower that has fallen below the leader's compaction floor. Normally, one successful snapshot install lets the follower resume from the snapshot boundary.

A follower can report itself below the floor again and again after successful installs. After `SnapshotRescueMaxConsecutiveCycles` such cycles, the leader trips a convergence breaker. While the breaker is tripped, Kommander stops the repeated export of the same full snapshot. However, it allows one probe per `SnapshotRescueProbeInterval`. This means that a follower can recover automatically when the underlying problem clears.

`GetSnapshotStatuses(partitionId)` shows this condition as `RescueNotConverging`.

The leader can cache a produced snapshot export for retries at the same snapshot index when the export is no larger than `SnapshotExportRetryCacheMaxBytes`. Retries during a transient send failure then don't run the application's export hook again. Larger snapshots are streamed chunk-by-chunk and are not cached.

If a follower's acknowledgements show a durable-write stall, the leader defers snapshot transfer even when the follower is below the compaction floor. The follower continues to receive heartbeats, and the leader retains a bounded log tail at the follower's durable frontier. Once the disk answers, catch-up can often resume from log backfill, and a large snapshot isn't necessary.

## Forced Reseed Snapshots

`IRaft.RequestReseedAsync(partitionId)` lets a replica request a fresh whole-partition snapshot from the current leader even when normal Raft catch-up does not require one. Use this when the local application projection is incomplete or untrusted, even if the replica's Raft log looks caught up.

```csharp
// On the replica whose application state is suspect.
raft.SetCandidacyWithheld(partitionId, true);

RaftOperationStatus status = await raft.RequestReseedAsync(partitionId, cancellationToken);
```

| Status | Meaning |
| --- | --- |
| `Success` | The request was sent and applies are held. This is also the answer when a request is already pending. It does not mean that the install finished. Your `ImportPartitionState` hook shows that. |
| `NodeIsNotLeader` | This node leads the partition. A leader must give up leadership first, for example with `TransferLeadershipAsync`. |
| `Errored` | No leader is known, this node does not host the partition, or this node has not joined the cluster yet. |

The request is made on the replica that needs repair. That replica pauses the delivery of committed application entries for the partition and sends a reseed request to the leader. Then it waits for a fresh checkpoint. The leader commits a checkpoint newer than the request and ships a forced snapshot. The receiver imports that snapshot even when its existing boundary already covers the snapshot index. The goal is to repair the application state, and the Raft log boundary doesn't need to advance.

There is one exception. The receiver skips the import if its application already applied entries above the snapshot index. An import would rewind those entries. With the pause from the start of the request, the apply cursor normally doesn't pass the index.

```mermaid
sequenceDiagram
    participant App as Application
    participant F as Replica
    participant L as Leader
    App->>F: RequestReseedAsync(partitionId)
    Note over F: hold committed application delivery
    F->>L: reseed request
    Note over L: commit a checkpoint newer than the request
    alt snapshot arrives within ReseedRequestTimeout
        L->>F: forced snapshot
        Note over F: import even if the boundary already covers the index
    else ReseedRequestTimeout expires
        Note over F: release held applies, reseed can be requested again
    end
```

The import and durability rules of a normal snapshot also apply here.

- the application transfer hook must be registered before the snapshot arrives
- the final install happens on the partition executor
- stale leader checks and WAL boundary writes remain serialized with partition work
- WAL-stall deferral protects a receiver whose disk is not answering.

The snapshot rescue breaker doesn't make a forced reseed skip the import. However, `ReseedRequestTimeout` bounds a forced reseed. If the timeout expires, the follower releases the held applies. It can request a reseed again when the operator or the application decides that the repair is necessary.

Pair reseed with `SetCandidacyWithheld(partitionId, true)` while the application state is suspect, and release it with `false` after the import. A withheld replica remains a follower participant, but it does not campaign and it ignores a leadership transfer addressed to it. The setting is in memory and per node. Set it again after a restart. It does not step down a replica that leads now.

## Durable Install Order

Kommander does not import the final chunk directly on the transport thread. It stages the complete snapshot. It then sends the install to the single-writer executor of that partition.

The executor does the durable sequence in six steps.

1. It fences a stale leader by the term and the accepted leader endpoint.
2. It adopts a higher leader term with the same step-down rule as the other leader RPCs.
3. It calls the import hook of the application.
4. It installs a durable `CommittedCheckpoint` boundary in the WAL. The WAL is the write-ahead log.
5. It seeds the in-memory commit frontier and apply frontier from the snapshot boundary.
6. It permits normal backfill again after `SnapshotIndex`.

With this order, the snapshot import, the term changes, the WAL changes, and the application delivery are serial with the other partition operations.

Installing a snapshot does not make Kommander skip committed entries above the snapshot boundary. After the boundary is installed, the partition executor continues delivery from the first committed entry after `SnapshotIndex` in log order. If entries above the boundary were already present before the install, they remain part of the suffix unless the boundary term proves the suffix conflicts.

## Application Import Requirements

Your import method must be idempotent for the snapshot identity.

```text
(partitionId, SnapshotIndex, LastIncludedTerm)
```

The application import can succeed while the WAL boundary write fails. The sender then sees a failure and retries the snapshot. The second import must leave the same final state.

Prefer an atomic replace pattern for a snapshot file or an embedded store. The pattern has four steps.

1. Write the imported state to a temporary location.
2. Validate it.
3. Swap it into place atomically.
4. Record the snapshot index with the state.

## WAL Boundary Behavior

An install of a snapshot boundary writes a durable `CommittedCheckpoint` at `SnapshotIndex`.

The follower can already have a log entry at that index with the same term. In that case, the suffix above the boundary remains. If the term is different, Kommander truncates the suffix. Normal backfill then repairs the suffix from the leader.

Each built-in WAL backend implements the boundary write.

| WAL | Boundary behavior |
| --- | --- |
| `RocksDbWAL` | Deletes the conflicting suffix entries and writes the checkpoint in one RocksDB `WriteBatch`. |
| `SqliteWAL` | Probes the boundary term, deletes the conflicting suffix entries, and upserts the checkpoint. It uses one SQLite transaction under the shard lock. |
| `InMemoryWAL` | Applies the same retain-or-truncate rule under its in-memory partition guard. |

## Operational Notes

- Register the snapshot transfer hooks before `JoinCluster`.
- Keep `SnapshotMaxPendingBytes` well above the size of your largest snapshot plus one install in flight.
- Configure a node-private `SnapshotStagingDirectory` when the largest partition snapshot should not reside entirely in memory.
- Size `SnapshotStagingMemoryBytes` for the receive memory you can afford and monitor disk capacity for spill files.
- Enable `GrpcEnableSnapshotCompression` when the snapshots are large and the network bandwidth is tighter than the CPU.
- Keep `AllowLegacySnapshotSenders = false` for a normal cluster. It is a safety option.
- Keep `SnapshotTransferStepTimeout` comfortably above normal application export and network chunk latency. It is a progress timeout. A full snapshot can take longer than this value.
- Size `SnapshotExportRetryCacheMaxBytes` from available heap and normal snapshot size. Set it to `0` or lower to turn off retry caching.
- If `GetSnapshotStatuses` shows `RescueNotConverging`, inspect the follower's storage and application import path. The leader will probe again according to `SnapshotRescueProbeInterval`.
- A learner join can time out after heavy compaction. Register the relevant transfer hook on all nodes.

## Related Reading

- [System Partition State Snapshots](../guides/system-partition-state-snapshots.md)
- [Elastic Partitions](../guides/elastic-partitions.md)
- [Log Backfill And Catch-Up](../guides/log-backfill-and-catch-up.md)
- [Checkpoints And Compaction](./checkpoints-and-compaction.md)
- [Configuration](../reference/configuration.md)
