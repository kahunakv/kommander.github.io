# WAL Internals

The write-ahead log, or WAL, is how Kommander remembers Raft log entries across restarts. After a restart, a node reads its WAL to rebuild the Raft state of each partition.

What survives depends on the adapter and its sync setting. `RocksDbWAL` and `SqliteWAL` sync writes to disk by default (`syncWrites: true`), and with `syncWrites: false` a crash can lose acknowledged writes. `InMemoryWAL` does no fsync and keeps nothing across a process restart. Durability statements on this page assume a durable adapter with `syncWrites: true`.

Read this page when you debug a restore, investigate WAL latency, or write or review a WAL adapter. It explains the log entry types, the recovery steps, and the write paths for leaders and followers. You do not call these parts directly. Your application sees only the results, through `OnLogRestored` and `OnReplicationReceived`.

To tune durability and latency, read [WAL Commit Durability](../operations/wal-commit-durability.md) and [WAL Diagnostics](../operations/wal-diagnostics.md). To choose a WAL adapter, read [Adapters](../reference/adapters.md).

`RaftWriteAhead` is the internal facade between the partition state machine and the configured `IWAL` adapter.

## Log Types

Kommander stores Raft entries with explicit lifecycle types:

| Type | Meaning |
| --- | --- |
| `Proposed` | The leader has proposed an application entry. |
| `Committed` | The proposed entry is committed and can be applied. |
| `RolledBack` | The proposed entry was explicitly rolled back. |
| `ProposedCheckpoint` | A proposed checkpoint marker. |
| `CommittedCheckpoint` | A committed checkpoint marker. |
| `RolledBackCheckpoint` | A checkpoint proposal that was rolled back. |

The application normally sees committed entries through `OnReplicationReceived` and restored committed entries through `OnLogRestored`.

## Recovery

When a partition executor starts, it calls WAL recovery before normal operations are accepted.

Recovery:

1. reads logs for the partition through `FairReadScheduler`
2. reconstructs the contiguous present-log frontier and committed frontier
3. moves the replay start to the `ApplicationDurabilityProvider` floor when configured
4. advances local propose and commit indexes
5. checks for [lost acknowledged entries](#lost-acknowledged-entries), and quarantines the partition by default if it finds any
6. ignores proposed and rolled-back entries for application restore
7. invokes `OnLogRestored` for committed application logs
8. invokes system restore callbacks for committed system logs
9. marks restore complete for the partition.

```mermaid
sequenceDiagram
    participant E as RaftPartitionExecutor
    participant W as RaftWriteAhead
    participant DP as ApplicationDurabilityProvider
    participant RS as FairReadScheduler
    participant L as IWAL adapter
    participant App as Application
    participant SC as System coordinator

    E->>W: start restore
    opt provider configured
        W->>DP: GetDurablyAppliedIndex
        DP-->>W: durable floor
    end
    W->>RS: enqueue read
    RS->>L: read partition logs
    L-->>W: logs
    W-->>E: logs loaded (replayed on the executor)
    Note over W: rebuild contiguous and committed frontiers, advance propose and commit indexes, merge HLC floor, check for lost acknowledged entries
    W->>App: OnLogRestored (committed application logs)
    W->>SC: system restore callbacks (committed system logs)
    W-->>E: restore complete
```

Restore derives the commit index from the logs it read: the highest committed id with no gap below it, plus one. Entries above the first gap are not treated as committed, and the leader re-supplies them after the restart. A durable checkpoint acts as a floor, so a fully compacted partition does not restart from zero. The propose index comes from the highest id read, so a later proposal never reuses the id of a durable proposed entry.

## Leader Write Path

By default (`FanOutBeforeLocalWrite = true`), a leader proposal runs like this:

1. the state machine assigns log ids and the current term
2. `RaftWriteAhead` queues a leader propose write
3. the state machine creates a proposal quorum tracker and sends append-log messages to followers, without waiting for the local write
4. `FairWalScheduler` writes the proposed entries
5. completion returns to the partition executor.

The proposal reaches quorum only when the leader's own write is done and enough followers have acknowledged. Followers alone are not enough.

Promotion barriers and checkpoints always keep the serial order: the local write completes first, and only then do followers hear about the entry. The same applies to a leader with no voter peer. `FanOutBeforeLocalWrite = false` uses the serial order for every proposal.

The overlap changes one result. If the local write fails after the fan-out, followers may already hold the entry and a later leader can commit it. The caller gets `ProposalOutcomeUnknown` instead of a storage error, so do not assume the write was lost.

For auto-commit proposals, the leader commits after quorum completion. For manual proposals, the caller uses the proposal ticket with `CommitLogs` or `RollbackLogs`.

`ReplicateEntries` uses the same proposal machinery, but it can build a heterogeneous list of `RaftLog` records where each entry carries its own application log type. An auto-commit-only batch becomes one proposal. A batch with a trailing manual group commits the auto prefix first, then proposes the manual suffix as a separate pending proposal.

## Cross-Partition Group Commit

`FairWalScheduler` can batch writes from multiple ready partitions into one `IWAL.Write` call. [Scheduler Internals](scheduler.md#fair-wal-scheduler) explains the batch limits, the per-partition ordering, and how RocksDB and SQLite turn that call into storage writes.

If one SQLite shard write fails, the scheduler reports the group status as errored to all operations in that group. Retries are safe because WAL writes are idempotent.

`WalGroupCommitLingerMs` can make group commits denser. When it is greater than `0`, a write worker may wait briefly after finding the first ready partition so more partitions can join the same storage sync. This is adaptive and bounded by `MaxWalGroupBatchPartitions`.

## Single-Fsync Auto-Commit Path

With `WalSingleFsyncCommit` enabled, which is the default, Kommander can release an auto-commit proposal when the proposed entry is durable on a quorum. The committed marker is still written, but it can ride a later sync.

When `WalSingleFsyncCommit` is disabled, an auto-commit write waits for both the proposed entry and the committed marker to sync before the client-visible operation completes.

:::warning Safety option
`RaftSafetyOptionAudit` classifies `WalSingleFsyncCommit` as a safety option, because it decides when a caller is told a write is safe. "Acknowledged means durable on a quorum" holds only when the proposed write itself is synced. On `InMemoryWAL` or with `syncWrites: false`, an acknowledged write can be lost in a crash, whichever value you set.
:::

In both modes, a crash can leave acknowledged entries without a committed marker on disk. A restarted node then serves a briefly truncated view of its own committed state until the leader re-supplies the tail. If a read must see every acknowledged write, gate it with `ConfirmLeadershipAsync` on the leader.

The recovery path preserves the durable proposed tail and reconstructs the committed frontier conservatively. A follower that restarted with missing committed markers can be re-supplied by the leader through normal catch-up and backfill.

This does not affect explicit two-phase writes where the caller proposes with `autoCommit: false` and later calls `CommitLogs` or `RollbackLogs`.

See [WAL Commit Durability](../operations/wal-commit-durability.md) for operator-facing tuning guidance.

## Contiguous WAL Frontier

Kommander tracks two different high-water marks:

| Frontier | Meaning |
| --- | --- |
| Raw max log id | Highest log id physically present in the backend. |
| Contiguous present index | Highest log id durably present with no missing id below it, across any WAL entry type. |

For example, a log that holds ids 1 to 5 and 7, but not 6:

```mermaid
flowchart LR
    I1["1"] --- I2["2"] --- I3["3"] --- I4["4"] --- I5["5: contiguous present index"]:::leader
    I5 -. "gap" .- I6["6 missing"]
    I6 -. "gap" .- I7["7: raw max log id"]
```

Raft election freshness uses the contiguous present index and its term, not the raw max id. This matters after reordered appends, crashes, lazy committed markers, or partial catch-up. A node with a single high log entry above a gap must not advertise itself as fresher than a node with a complete prefix.

Leader promotion also checks for WAL holes before publishing leadership. If another voter may have the missing entries, the node refuses a bounded number of times so a complete peer can win. Past that bound, it can truncate the orphaned tail above the hole and serve. See [Promotion-Gate Self-Repair](leader-election.md#promotion-gate-self-repair). A sole voter does not refuse, because no other voter can repair the missing range: Kommander logs the gap as an error and serves, and the entries in the gap are unrecoverable.

Committed apply drains never skip over unresolved gaps above the snapshot floor, apart from that sole-voter case. They wait for the WAL write queue or leader backfill to fill the prefix, then deliver entries in order.

## Lost Acknowledged Entries

A hole is a gap the node can still repair. A lost acknowledged entry is worse: the log is shorter than what this node already told its leader it holds, so the leader may have counted the missing entries toward a commit. A synced file that was truncated or damaged after its fsync causes this. Voting from such a log could elect a candidate that lacks a committed entry.

`RocksDbWAL` detects this during restore, using a watermark persisted with its writes and a sync ledger. `SqliteWAL` and `InMemoryWAL` do not record that evidence, so the check is inert for them.

`LostAcknowledgedEntriesPolicy` decides what happens next:

| Policy | Behavior |
| --- | --- |
| `Quarantine` (default) | The partition neither votes nor campaigns until a leader has repaired its log. It keeps acknowledging what it really holds, so with a replication factor above one the repair is automatic. A single-voter partition stays leaderless, with a Critical log, until you restore the data or switch the policy. |
| `AcceptAndLog` | Kommander logs the lost range at Critical, accepts the loss, and the partition runs normally. The entries are gone from this node. With a replication factor of one, they are gone for good. |

:::warning Safety option
`LostAcknowledgedEntriesPolicy` is a safety option, and the startup audit reports `AcceptAndLog` as a disabled safety fence. Use it only when you accept the loss of those entries.
:::

To observe this state, read `IRaft.GetPartitionStorageHealth` from your readiness probe, and watch `raft.storage.lost_acknowledged_entries_total`.

## Application Durability Floor

When `ApplicationDurabilityProvider` is configured, `RaftWriteAhead` asks the application for the highest committed index durably applied to the application's own storage.

During restore, replay starts just above that floor. A floor below the last checkpoint widens replay, which redelivers committed entries the application may not have flushed before the crash. On a user partition, a floor above the checkpoint narrows replay, because the entries at or below it are already applied. During compaction, the effective compaction boundary is clamped so Kommander does not remove entries above the application's durable floor.

This floor is independent from `SetMinRetainIndex` and retention holds. The durability provider protects restart replay for the application state machine; retain floors protect WAL history that another local process still needs.

:::warning Safety option
`ApplicationDurabilityProvider` is a safety option, and a wrong value breaks durability:

- **Too high loses data.** Never report an index your application has not durably stored. Compaction can remove those entries, and restore does not redeliver them.
- **Too low is safe.** Entries above the floor are redelivered through `OnLogRestored`, so make your restore handler idempotent.
- **Left unset, the floor is the checkpoint alone.** If your application applies entries asynchronously, a crash can lose entries below the checkpoint that it had not flushed yet. Configure the provider in that case.
:::

## RocksDB Shared Memory Resources

`RocksDbWAL` can borrow a `RocksDbSharedResources` bundle supplied by the host application.

The bundle contains:

- one RocksDB block cache
- one native RocksDB write-buffer manager.

When the bundle is passed to the `RocksDbWAL` constructor, the WAL applies the write-buffer manager to its `DbOptions` and applies the block cache to every RocksDB column family before opening the database. The same bundle can be wired into a host application's own RocksDB database so both databases draw from one memory budget.

This is memory sharing only. The WAL database path, column families, Raft log format, and recovery behavior stay unchanged.

`RocksDbWAL` does not own or dispose the bundle. The host must dispose every database that borrowed the bundle first, then dispose `RocksDbSharedResources`.

See [Shared RocksDB Memory](../operations/shared-rocksdb-memory.md) for the user-facing setup and sizing model.

## SQLite Shard Batching

`SqliteWAL` stores logs in files named like `raft_shard{shardId}_{revision}.db`. A partition maps to a shard with `partitionId mod shardCount`. The adapter commits one transaction per shard, so a scheduler batch of `P` partitions spanning `S` shards costs `S` transactions and fsyncs.

The shard count controls the main SQLite batching tradeoff:

| Choice | Effect |
| --- | --- |
| Lower `shardCount` | More partitions share a shard, so cross-partition scheduler batches collapse into fewer SQLite transactions and fsyncs. |
| Higher `shardCount` | More shard files can operate independently, which can improve concurrency when many partitions are active at the same time. |

For a new data directory, `new SqliteWAL(path, revision, logger, syncWrites, shardCount)` seeds the shard count. A `shardCount` of `0` uses `Environment.ProcessorCount`. After the directory is initialized, the resolved shard count is persisted in metadata and reused on later opens. Passing a different non-zero value for an existing directory fails fast because it would route existing partitions to different shard files.

`SqliteWAL` keeps common statements prepared per shard for hot paths such as upsert, point lookup, range reads, checkpoint lookup, truncation, and counting. The wire format and database layout are unchanged; this reduces repeated SQL parsing and command allocation under restore, backfill, and compaction-heavy workloads.

## Checkpoint Metadata

WAL backends maintain the latest committed checkpoint per partition as indexed metadata.

That avoids discovering the checkpoint through an unbounded scan of a large partition log during restore, compaction checks, and snapshot-boundary decisions.

| Backend | Checkpoint metadata |
| --- | --- |
| `RocksDbWAL` | Stores `raft_last_checkpoint_p{partitionId}` in the metadata column family and updates it atomically with checkpoint writes and snapshot boundary installs. |
| `SqliteWAL` | Stores last checkpoints in dedicated metadata tables per shard and updates them in the same transaction as checkpoint mutations. |
| `InMemoryWAL` | Tracks last checkpoints in memory and recomputes only after operations that can remove the recorded checkpoint. |

`RocksDbWAL` also persists a per-partition compaction floor, which each compaction pass advances. See [Compaction Internals](compaction.md#checkpoint-lookup-and-the-rocksdb-compaction-floor).

## Follower Append Path

Followers receive append-log messages from the leader. The state machine validates leadership and term expectations, then asks `RaftWriteAhead` to propose, commit, or roll back entries as needed.

Committed follower entries are applied to the application callback after the WAL write succeeds.

## Snapshot Boundary Install

Snapshot install is routed through the partition executor rather than mutating WAL state directly from a transport thread.

After the application import hook succeeds, `RaftWriteAhead.InstallSnapshotBoundaryAsync` asks the backend to install a durable `CommittedCheckpoint` at the snapshot index. The operation also applies the Raft suffix rule:

| Case | WAL action |
| --- | --- |
| Boundary entry has the same term as the snapshot's `LastIncludedTerm`. | Keep entries above the snapshot index. |
| Boundary entry is missing or has a different term. | Truncate entries above the snapshot index. |

```mermaid
flowchart TD
    IMP(["Application import hook succeeds"]) --> INS["RaftWriteAhead.InstallSnapshotBoundaryAsync"]
    INS --> Q{"Entry at snapshot index has term LastIncludedTerm?"}
    Q -->|yes| KEEP["Keep entries above the snapshot index"]
    Q -->|"missing or different term"| TRUNC["Truncate entries above the snapshot index"]
    KEEP --> CK[("Durable CommittedCheckpoint at snapshot index")]
    TRUNC --> CK
    CK --> SEED["Seed commit and propose frontiers from the snapshot index"]
```

`RocksDbWAL` performs the suffix delete and checkpoint put in one `WriteBatch`. `SqliteWAL` performs the term probe, suffix delete, and checkpoint upsert in one transaction under the shard lock. `InMemoryWAL` applies the same rule under its partition guard.

Once the boundary is durable, the partition seeds its in-memory commit and propose frontiers from the snapshot index so callbacks and backfill resume after the compacted prefix.

## WAL Completion Fencing

WAL completions are not trusted blindly. Completion messages are checked against pending operations and log ranges. Unknown, stale, superseded, or malformed completions are discarded.

This protects the partition from acting on a storage completion that belongs to an older term, an already-processed operation, or an invalid log range.
