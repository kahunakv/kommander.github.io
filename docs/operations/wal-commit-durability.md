# WAL Commit Durability

Read this page when the write latency on durable storage is too high, or when you must know exactly when a write is safe after a crash. On RocksDB or SQLite, the disk sync can be the largest part of the write latency. Kommander has settings that reduce that cost. The Raft durability rule is the same with these settings.

For the common case, you do not need to act. `WalSingleFsyncCommit` and `FanOutBeforeLocalWrite` are on by default. `WalGroupCommitLingerMs` is off by default (`0`). Enable it only after you measure small WAL batches. If your application applies the committed entries to its storage asynchronously, configure `ApplicationDurabilityProvider`. See [Application Durability Floor](#application-durability-floor).

Kommander persists the Raft log entries through the configured write-ahead log (WAL).

For a durable backend such as RocksDB or SQLite, the Raft durability invariant is preserved. It also avoids an unnecessary sync that the client can see on the common auto-commit path. A sync is an fsync, which is a durable flush to disk.

If the single-fsync fast path is off, a normal auto-commit write does two durable syncs.

1. It writes the proposed entry and syncs it.
2. It writes the committed marker after the quorum acknowledgement, then syncs it.

That older two-sync path is safe and predictable. However, the storage sync latency can dominate the write latency. Three WAL settings reduce the cost in different ways.

- `WalGroupCommitLingerMs` improves the batch density and the throughput when concurrent writes arrive at staggered times.
- `WalSingleFsyncCommit` removes the second sync from the auto-commit path that the client can see.
- `FanOutBeforeLocalWrite` overlaps the leader's proposed-entry write with follower appends.

These settings apply to a durable WAL adapter. `InMemoryWAL` does no fsync. A durable adapter with `syncWrites: false` already trades crash durability for test speed or benchmark speed.

## What Makes An Entry Durable

Raft treats an entry as committed when a quorum stores it durably.

The default WAL representation of Kommander stores two records.

- a `Proposed` record, written before the replication
- a `Committed` marker, written after the entry reaches the quorum.

The second marker makes the restart recovery cheaper. With the marker, the WAL describes the committed prefix directly. The marker is not the reason that the entry is durable on a quorum. The quorum-durable proposed entry is the Raft commit point.

## Two-Sync Path

The diagram shows the path with `WalSingleFsyncCommit = false`.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Followers
    C->>L: auto-commit write
    Note over L: write Proposed entry, fsync
    L->>F: AppendLogs with the Proposed entry
    Note over F: write Proposed entry, fsync
    F-->>L: append acknowledgement
    Note over L: quorum reached
    Note over L: write Committed marker, fsync
    L-->>C: client acknowledged
    L-)F: Committed marker
    Note over F: write Committed marker, fsync
```

Each follower also receives a committed marker and syncs it.

Therefore, one auto-commit write can wait for two serial syncs on the leader path. Group commit can amortize the syncs across many writes. However, the write waits for both phases.

## Group Commit Linger

`FairWalScheduler` already batches the ready WAL work across partitions. A worker can drain a maximum of `MaxWalGroupBatchPartitions` ready partitions. It then makes one `IWAL.Write` call.

<ArchDiagram
  group="Up to MaxWalGroupBatchPartitions ready partitions"
  sources={[{label: 'Partition 1', icon: 'log'}, {label: 'Partition 2', icon: 'log'}, '…', {label: 'Partition N', icon: 'log'}]}
  hub={{label: 'FairWalScheduler worker', icon: 'layers'}}
  targets={[{label: 'One IWAL.Write', sub: '(one shared storage sync)', icon: 'database'}]}
  title="Ready WAL work from many partitions is drained by one FairWalScheduler worker into a single IWAL.Write call that shares one storage sync."
/>

`WalGroupCommitLingerMs` adds a short adaptive wait after the worker finds the first ready partition. That wait gives more partitions a chance to arrive and share the same storage sync.

Use the linger in these conditions.

- The writes spread across many partitions.
- The WAL batches stay small, even under a meaningful load.
- The follower append traffic arrives at staggered times and causes many near-solo syncs.
- The storage sync cost is visible in a latency profile or a throughput profile.

Start with a small value such as `2 ms`. Then measure the result. A value of `0` means the default opportunistic batches.

The linger window is adaptive. The worker waits only while another partition has enqueued work that has not reached a write batch, and an arrival ends the wait. If no work can arrive, the worker flushes immediately. A full group batch also syncs immediately.

`ReplicateEntries` can reduce the proposal overhead and the transport overhead before the work reaches the WAL scheduler. A heterogeneous batch with auto-commit entries only is one proposal. A batch with a trailing manual group is one auto group plus a manual suffix. The WAL scheduler controls the storage calls and the fsync coalescence through the same group commit settings.

## Single-Fsync Commit Fast Path

`WalSingleFsyncCommit` changes the auto-commit path.

The setting is enabled by default. An `autoCommit` write then acknowledges the client as soon as the proposed entry is durable on a quorum. The runtime writes the committed marker of each entry afterward. It writes the marker lazily. This means that the marker can ride a later sync.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Followers
    C->>L: auto-commit write
    Note over L: write Proposed entry, fsync
    L->>F: AppendLogs with the Proposed entry
    Note over F: write Proposed entry, fsync
    F-->>L: append acknowledgement
    Note over L: quorum reached
    L-->>C: client acknowledged
    Note over L: Committed marker written lazily, rides a later sync
    L-)F: Committed marker
    Note over F: marker written lazily, rides a later sync
```

This is a latency optimization. It removes one serial sync from the path that the client can see. It applies to the common single-round auto-commit write.

It does not apply to an explicit two-phase write. In that case, the caller uses `autoCommit: false`, then calls `CommitLogs` or `RollbackLogs`. The setting doesn't change the durable commit behavior of that path.

The lazy marker path applies only when the node already has the entry durably as a proposed row. If a follower receives a `Committed` row or `CommittedCheckpoint` as the first local write for that log id, Kommander treats it as first durability and syncs it. This preserves crash durability for followers that receive the committed form before they have written the proposed form locally.

:::warning Safety option
Kommander classifies `WalSingleFsyncCommit` as a safety option, the class where a wrong value can break a safety or durability guarantee. The setting controls two things. It controls when the client ticket releases, and whether a batch of markers alone skips its fsync. The library documents no loss of durability in either mode, and crash recovery is the same in both. However, treat a change to it as a safety change. Validate it with crash tests as well as with a latency benchmark.
:::

## Fan-Out Before Local Write

`FanOutBeforeLocalWrite` is enabled by default. The leader sends a new proposal to followers as soon as its local `Proposed` write is queued. It doesn't wait for that local write to become durable first. The leader's WAL write and the followers' WAL writes can then run at the same time.

```mermaid
sequenceDiagram
    participant L as Leader
    participant F as Follower
    Note over L,F: Serial round, FanOutBeforeLocalWrite = false
    Note over L: Proposed write, fsync
    L->>F: send AppendLogs
    Note over F: append, fsync
    F-->>L: ack
    Note over L: quorum
    Note over L,F: Overlapped round, FanOutBeforeLocalWrite = true
    par Leader local write
        Note over L: Proposed write, fsync
    and Follower append
        L->>F: send AppendLogs as soon as the write is queued
        Note over F: append, fsync
        F-->>L: ack
    end
    Note over L: quorum, only after the leader write is durable too
```

The meaning of an acknowledgement does not change. A proposal is not treated as quorum-complete until the leader's own write is durable too. Followers can answer first. However, `RaftProposalQuorum` doesn't count the proposal as quorum-complete until the leader's local durability is recorded.

The visible failure case changes slightly. If the leader's local write fails after the followers already received the proposal, a later leader might commit that entry anyway. The call returns `ProposalOutcomeUnknown`. Handle it like `ProposalTimeout`, and retry only with idempotency or after you read the replicated state.

Set `FanOutBeforeLocalWrite = false` when you want the older serial round shape for a controlled comparison. The promotion barrier and checkpoints always use the serial path.

## Follower Application Delivery

With `FollowerApplyInOwnTurn = true`, a follower acknowledges an append after its WAL work completes, then delivers the committed entries to `OnReplicationReceived` in maintenance turns. Replication traffic has a higher scheduler class. This means that the next append waits behind at most one application-delivery turn. It doesn't wait for all the callbacks from the previous commit.

This changes scheduling. Consistency doesn't change. Within one process lifetime, entries are delivered exactly once and in log order. After a restart, Kommander can deliver entries again through `OnLogRestored`. This means that your restore path must be idempotent. See [Application Durability Floor](#application-durability-floor). The follower's applied cursor advances only after delivery. For this reason, `ConfirmLocalApplicationAsync` and linearizable read waits wait for the application state. Partition `0` always applies inline.

`FollowerApplyTurnTime` bounds the normal wall-clock duration of one turn and `FollowerApplyTurnBudget` bounds its normal entry count. When the backlog grows beyond eight entry budgets, Kommander delivers more work in a turn. A consumer slower than the commit stream then slows the follower. This puts a bound on the memory use.

## Crash Recovery Behavior

With either `WalSingleFsyncCommit` mode, a crash can leave a proposed entry on disk while its committed marker is not durable yet. Followers learn committed markers asynchronously. This means that the on-disk log type is not the full source of truth for the latest committed tail after a crash.

Kommander handles that case conservatively, with four rules.

- It doesn't discard the durable proposed tail, and it does not reuse those log ids.
- It restores the committed frontier from the highest contiguous committed prefix and committed checkpoints.
- The leader can supply the committed entries to the followers again through normal catch-up and backfill.
- A node that restarts and becomes leader can recommit the durable proposed entries through the standard Raft rules.

A restarted node therefore serves a briefly truncated view of its committed state, between the restore and the re-supply from the leader. This happens in both `WalSingleFsyncCommit` modes.

One invariant for the operator does not change. On a durable adapter with `syncWrites: true`, a write that the system acknowledges to the client reached quorum durability.

`IRaft.GetCommitIndex(partitionId)` returns the local published commit frontier. This value is not an optimistic in-memory frontier. Kommander advances that published value only after the relevant WAL writes are durable on the local node. If a local write fails after an internal frontier moved forward, the protocol repair path can lower its private frontier so the leader re-ships the range, but external observers do not see that failed value as committed.

The durable progress that a follower sends follows the same rule. A follower claims a committed index as durable only when both the log row and its committed resolution are known to be on disk. A lazy committed marker that has not ridden a later sync yet does not let the follower claim that index as durable. This stops leaders from compacting through history that a follower would need after a crash.

Kommander also persists Raft hard state for each partition: the current term and the endpoint voted for in that term. Election code records that state before it solicits votes or sends a granted vote. If the WAL can't persist the hard state, the election attempt is abandoned and retried later. The node doesn't act on a vote that it might forget after a crash.

The RocksDB backend opens with `TolerateCorruptedTailRecords`. If a process or host dies with a torn RocksDB WAL tail, RocksDB discards a record cut short at the end of the file and reopens. With `syncWrites: true`, that record wasn't acknowledged. This means that no promised write is lost. Kommander then rebuilds the committed frontier conservatively and uses Raft catch-up to resupply anything needed from the current leader.

Only a truncated tail is tolerated. `RocksDbWAL` treats other damage as a storage failure.

| Damage | What the node does | Repair |
| --- | --- | --- |
| A checksum mismatch anywhere in a log file, or a closed log file that is missing or short | The open ends in a `Corruption` error, and the node does not start. `raft.wal.engine_fail_stops_total` increments. | Move the damaged directory aside and let the node rebuild from its peers. |
| `Corruption` found while running | The engine fail-stops, and all writes fail. Its partitions move to `EngineFailed`: a leader steps down, and they neither vote, campaign, nor acknowledge. This lasts for the life of the process. | The same as above. |
| The live log file was cut or lost after its fsync | The open succeeds, but the sync ledger beside the engine shows that synced writes are missing. `raft.wal.lost_synced_writes_total` increments, and all partitions on the engine move to `LostAcknowledgedEntries`. | Automatic with a replication factor above one, once a leader reconciles the log. A single-voter partition has no leader until you restore the data or set `AcceptAndLog`. |

In the `LostAcknowledgedEntries` state, a partition neither votes nor campaigns. However, it continues to acknowledge the entries that it really has. That behavior comes from the default `LostAcknowledgedEntriesPolicy.Quarantine`. This option is a safety option. With `AcceptAndLog`, the partition votes and leads from the shorter log. This means that a committed entry can be overwritten. See [Storage Integrity](../internals/metrics-and-diagnostics.md#storage-integrity) for the metrics and the readiness probe.

Durable WAL adapters also persist the partition's HLC floor. During restore, the node merges that floor into its hybrid logical clock before new proposal timestamps are created. Proposal tickets are then monotonic across restarts, even after compaction or a narrowed replay.

## Application Durability Floor

Raft durability and application durability are related, but they are not identical.

The checkpoints of Kommander describe the prefix of the Raft log that consensus made durable. Your application can apply the committed entries to its storage synchronously in `OnReplicationReceived`. It can also apply them to an in-memory projection first and flush that projection later.

:::warning Safety option
`ApplicationDurabilityProvider` is `null` by default, and Kommander classifies it as a safety option. If no provider is set, only the WAL checkpoint bounds compaction. An application that has not durably applied an entry below that checkpoint cannot replay it after a crash.
:::

Configure `ApplicationDurabilityProvider` if your application flushes asynchronously.

```csharp
public sealed class ProjectionDurability : IApplicationDurabilityProvider
{
    public long GetDurablyAppliedIndex(int partitionId)
    {
        return durableStore.ReadAppliedRaftIndex(partitionId);
    }
}

var config = new RaftConfiguration
{
    ApplicationDurabilityProvider = new ProjectionDurability(),
};
```

The provider returns the highest WAL log id with a committed prefix that is durable in the storage of the application. Kommander uses that floor in three ways.

- When the floor is below the last checkpoint, the restart replay widens down to the floor. The runtime then delivers the committed entries above the durable point of the application again through `OnLogRestored`.
- When the floor is above the last checkpoint, the replay narrows: it starts at the floor, and the entries at or below the floor are not delivered again.
- Compaction does not remove an entry above the floor, even when a Raft checkpoint is higher.

Return `-1` for "no opinion". That value leaves the checkpoint as the anchor. Return `0` when no entry is durably applied yet. The value must come from the durable storage of the application. It must be cheap to read. If one partition feeds several application stores, return the minimum across them.

The value must never be too high. A stale low value is safe only if your restore path is idempotent. The runtime delivers those entries again through `OnLogRestored`. A value that is too high loses data: compaction can remove entries before your application applied them, and a restore does not deliver entries at or below the floor.

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `WalSingleFsyncCommit` | `true` | **Safety option.** Enables the single-fsync fast path for auto-commit. The client acknowledgement occurs when the proposed entry is durable on a quorum. The runtime writes the committed marker lazily. |
| `FanOutBeforeLocalWrite` | `true` | Sends proposals to followers while the leader's local write is queued. The quorum waits for leader-local durability too. |
| `FollowerApplyInOwnTurn` | `true` | Acknowledges follower appends before application delivery and performs delivery in separate maintenance turns. |
| `FollowerApplyTurnTime` | `100 us` | Normal time budget for one follower application-delivery turn. |
| `FollowerApplyTurnBudget` | `1024` | Normal entry budget for one follower application-delivery turn. |
| `WalGroupCommitLingerMs` | `0` | The bounded adaptive wait, in milliseconds, that a WAL worker uses to gather more ready partitions into one group commit. `0` disables the linger, and the batches are opportunistic. |
| `MaxWalGroupBatchPartitions` | `64` | The maximum number of ready partitions that the scheduler coalesces into one group write. |
| `MaxWalBatchSize` | `256` | The maximum number of WAL operations that the scheduler drains from one partition into one batch. |
| `ApplicationDurabilityProvider` | `null` | **Safety option.** The optional application durability floor. It adjusts the restart replay and fences the compaction. |
| `WriteIOThreads` | `4` | The number of write workers in the WAL scheduler. |

The two WAL durability settings are complementary.

- Use `WalSingleFsyncCommit` when the second commit sync dominates the write latency.
- Use `WalGroupCommitLingerMs` when the throughput or the tail latency suffers. That case occurs when the writes arrive far enough apart to miss the batch opportunities.

## Observability

Seven signals help you observe the WAL path.

- `raft.wal.batches_total`
- `raft.wal.operations_total`
- `raft.wal.batch_size`
- `raft.wal.queue_depth`
- `raft.round.stage_ms`
- `IRaft.GetPartitionWalQueueDepth`
- `IRaft.GetPartitionCommitWaitMs`

`FairWalScheduler` also tracks three counters. [WAL Diagnostics](./wal-diagnostics.md#wal-batch-metrics) shows how to read them.

- `TotalBatchesWritten`
- `TotalSyncBatchesWritten`
- `TotalPartitionsBatched`

Those counters separate the storage write calls from the true sync batches. With `WalSingleFsyncCommit` enabled, the number of write calls can stay similar while the number of sync batches falls.

For the group commit linger, compare the average batch density before and after you enable it. The linger does useful work if `TotalPartitionsBatched / TotalBatchesWritten` rises while the latency remains acceptable.

`raft.round.stage_ms` is an opt-in histogram for round-stage timing. Enable it with `KOMMANDER_ROUND_STAGES=1` or by using `Kommander.Benchmark --stages`. It uses the `stage` tag to split the round into seven stages.

- Leader queueing.
- Proposing.
- WAL wait.
- Fan-out.
- Follower append.
- Transport dispatch.
- Caller resume time.

You can add the stage means to explain the average round. However, read the percentiles stage by stage. Don't add them.

## Practical Guidance

- Keep the defaults for your first deployment on durable storage.
- Keep `WalSingleFsyncCommit` enabled when the second commit sync dominates the write latency.
- Keep `FanOutBeforeLocalWrite` enabled unless you are comparing against the older serial round or isolating a storage failure path.
- Disable `WalSingleFsyncCommit` only when you want the commit fsync back on the client's path, for example for a comparison. The setting moves the client acknowledgement and the fsync batching of the markers. It does not change crash recovery, and in neither mode do the markers on disk identify the committed frontier after a crash.
- Configure `ApplicationDurabilityProvider` when the application applies the committed entries to its storage asynchronously.
- Use small values for `WalGroupCommitLingerMs` first. A large value can add avoidable latency.
- Do not use `syncWrites: false` in place of these settings in production. That setting changes the crash durability.
- Find the bottleneck first if the WAL queue depth grows steadily. The cause is the storage sync latency or too few `WriteIOThreads`, or the workload needs more partitions or more nodes.

## Related Reading

- [WAL Diagnostics](./wal-diagnostics.md)
- [Heterogeneous Write Coalescing](../guides/heterogeneous-write-coalescing.md)
- [WAL Internals](../internals/wal.md)
- [Backpressure And Admission Control](../internals/backpressure-and-admission-control.md)
- [Configuration](../reference/configuration.md)
