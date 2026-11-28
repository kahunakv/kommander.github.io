# WAL Internals

The write-ahead log, or WAL, is how Kommander remembers Raft log entries across restarts. After a restart, a node reads its WAL to rebuild the Raft state of each partition.

What survives depends on the adapter and its sync setting. `RocksDbWAL` and `SqliteWAL` sync writes to disk by default (`syncWrites: true`), and with `syncWrites: false` a crash can lose acknowledged writes. `InMemoryWAL` does no fsync, and its data is lost when the process restarts. Durability statements on this page assume a durable adapter with `syncWrites: true`.

Read this page when you debug a restore or investigate WAL latency. Read it also when you write or review a WAL adapter. It explains the log entry types and the recovery steps. It also explains the write paths for leaders and followers. You do not call these parts directly. Your application sees only the results, through `OnLogRestored` and `OnReplicationReceived`.

To tune durability and latency, read [WAL Commit Durability](../operations/wal-commit-durability.md) and [WAL Diagnostics](../operations/wal-diagnostics.md). To choose a WAL adapter, read [Adapters](../reference/adapters.md).

`RaftWriteAhead` is the internal facade between the partition state machine and the configured `IWAL` adapter.

## Log Types

Kommander stores Raft entries with six explicit lifecycle types.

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

Recovery has nine steps.

1. It reads logs for the partition through `FairReadScheduler`.
2. It reconstructs the contiguous present-log frontier and the committed frontier.
3. It moves the replay start to the `ApplicationDurabilityProvider` floor when the provider is configured.
4. It advances the local propose and commit indexes.
5. It checks for [lost acknowledged entries](#lost-acknowledged-entries). By default, it quarantines the partition if it finds any.
6. It ignores proposed and rolled-back entries for application restore.
7. It invokes `OnLogRestored` for committed application logs.
8. It invokes system restore callbacks for committed system logs.
9. It marks restore complete for the partition.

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

Restore derives the commit index from the logs that it read. The index is one more than the highest committed id below which no id is missing. Entries above the first gap are not treated as committed, and the leader re-supplies them after the restart. A durable checkpoint acts as a floor. This means that a fully compacted partition does not restart from zero. The propose index comes from the highest id read. A later proposal therefore can't reuse the id of a durable proposed entry.

## Leader Write Path

By default (`FanOutBeforeLocalWrite = true`), a leader proposal has five steps.

1. The state machine assigns log ids and the current term.
2. `RaftWriteAhead` queues a leader propose write.
3. The state machine creates a proposal quorum tracker and sends append-log messages to followers. It doesn't wait for the local write.
4. `FairWalScheduler` writes the proposed entries.
5. The completion returns to the partition executor.

The proposal reaches quorum only when the leader's own write is done and enough followers have acknowledged. Followers alone are not enough.

Promotion barriers and checkpoints always keep the serial order: the local write completes first, and only then do followers hear about the entry. The same applies to a leader that is the only voter. `FanOutBeforeLocalWrite = false` uses the serial order for all proposals.

If the local write fails after the fan-out, the overlap changes the result. Followers might already have the entry, and a later leader can commit it. The call returns `ProposalOutcomeUnknown` in place of a storage error. Do not assume that the write was lost.

For auto-commit proposals, the leader commits after quorum completion. For manual proposals, the caller uses the proposal ticket with `CommitLogs` or `RollbackLogs`.

`ReplicateEntries` uses the same proposal machinery, but it can build a heterogeneous list of `RaftLog` records where each entry has a separate application log type. An auto-commit-only batch becomes one proposal. A batch with a trailing manual group commits the auto prefix first. Then it proposes the manual suffix as a separate pending proposal.

## Cross-Partition Group Commit

`FairWalScheduler` can batch writes from multiple ready partitions into one `IWAL.Write` call. [Scheduler Internals](scheduler.md#fair-wal-scheduler) explains the batch limits and the per-partition ordering. It also explains how RocksDB and SQLite turn that call into storage writes.

If one SQLite shard write fails, all operations in that group get the errored group status. Retries are safe because WAL writes are idempotent.

`WalGroupCommitLingerMs` can make group commits denser. When it is greater than `0`, a write worker can wait briefly after it finds the first ready partition. More partitions can then join the same storage sync. This is adaptive and bounded by `MaxWalGroupBatchPartitions`.

## Single-Fsync Auto-Commit Path

With `WalSingleFsyncCommit` enabled, which is the default, Kommander can release an auto-commit proposal when the proposed entry is durable on a quorum. The committed marker is written too, but it can ride a later sync.

When `WalSingleFsyncCommit` is disabled, an auto-commit write waits for both the proposed entry and the committed marker to sync before the client-visible operation completes.

:::warning Safety option
`RaftSafetyOptionAudit` classifies `WalSingleFsyncCommit` as a safety option. The setting decides when a caller is told that a write is safe. "Acknowledged means durable on a quorum" is true only when the proposed write itself is synced. On `InMemoryWAL` or with `syncWrites: false`, an acknowledged write can be lost in a crash, whichever value you set.
:::

In both modes, a crash can leave acknowledged entries on disk while their committed markers are not durable yet. A restarted node then serves a briefly truncated view of its committed state until the leader re-supplies the tail. If a read must see all acknowledged writes, gate it with `ConfirmLeadershipAsync` on the leader.

The recovery path preserves the durable proposed tail and reconstructs the committed frontier conservatively. A follower that restarted with missing committed markers can be re-supplied by the leader through normal catch-up and backfill.

This does not affect explicit two-phase writes where the caller proposes with `autoCommit: false` and later calls `CommitLogs` or `RollbackLogs`.

See [WAL Commit Durability](../operations/wal-commit-durability.md) for operator-facing tuning guidance.

## Contiguous WAL Frontier

Kommander tracks two different high-water marks.

| Frontier | Meaning |
| --- | --- |
| Raw max log id | Highest log id physically present in the backend. |
| Contiguous present index | Highest log id durably present, such that no id below it is missing, across any WAL entry type. |

For example, a log can contain ids 1 to 5 and 7, but not 6.

```mermaid
flowchart LR
    I1["1"] --- I2["2"] --- I3["3"] --- I4["4"] --- I5["5: contiguous present index"]:::leader
    I5 -. "gap" .- I6["6 missing"]
    I6 -. "gap" .- I7["7: raw max log id"]
```

Raft election freshness uses the contiguous present index and its term. It doesn't use the raw max id. This matters after reordered appends and after crashes. It also matters with lazy committed markers or a partial catch-up. A node with a single high log entry above a gap must not advertise itself as fresher than a node with a complete prefix.

Leader promotion also checks for WAL holes before publishing leadership. If another voter might have the missing entries, the node doesn't complete its promotion, up to a bounded number of times. A complete peer can then win. Past that bound, the node can truncate the orphaned tail above the hole and serve. See [Promotion-Gate Self-Repair](leader-election.md#promotion-gate-self-repair). A sole voter does not refuse the promotion. No other voter can repair the missing range. Kommander logs the gap as an error and serves, and the entries in the gap are unrecoverable.

Committed apply drains don't skip over unresolved gaps above the snapshot floor, apart from that sole-voter case. They wait for the WAL write queue or leader backfill to fill the prefix, then deliver entries in order.

## Lost Acknowledged Entries

A hole is a gap that the node can repair. A lost acknowledged entry is worse. The log is shorter than what this node already told its leader that it has. This means that the leader might have counted the missing entries toward a commit. A synced file that was truncated or damaged after its fsync causes this. Voting from such a log could elect a candidate that lacks a committed entry.

`RocksDbWAL` detects this during restore, using a watermark persisted with its writes and a sync ledger. `SqliteWAL` and `InMemoryWAL` do not record that evidence. For these adapters, the check can't detect a loss.

`LostAcknowledgedEntriesPolicy` decides what happens next, with two policies.

| Policy | Behavior |
| --- | --- |
| `Quarantine` (default) | The partition neither votes nor campaigns until a leader has repaired its log. It continues to acknowledge the entries that it really has. This means that with a replication factor above one, the repair is automatic. A single-voter partition remains leaderless, with a Critical log, until you restore the data or switch the policy. |
| `AcceptAndLog` | Kommander logs the lost range at Critical. The loss is accepted, and the partition then operates normally. The entries are gone from this node. With a replication factor of one, they are gone for good. |

:::warning Safety option
`LostAcknowledgedEntriesPolicy` is a safety option, and the startup audit lists `AcceptAndLog` as a disabled safety fence. Use it only when you accept the loss of those entries.
:::

To observe this state, read `IRaft.GetPartitionStorageHealth` from your readiness probe, and watch `raft.storage.lost_acknowledged_entries_total`.

## Application Durability Floor

When `ApplicationDurabilityProvider` is configured, `RaftWriteAhead` asks the application for the highest committed index durably applied to the application's own storage.

During restore, replay starts just above that floor. A floor below the last checkpoint widens replay, which redelivers committed entries that the application might not have flushed before the crash. On a user partition, a floor above the checkpoint narrows replay. The entries at or below the floor are already applied. During compaction, the effective compaction boundary is clamped so Kommander does not remove entries above the application's durable floor.

This floor is independent from `SetMinRetainIndex` and from a retention hold. The durability provider protects restart replay for the application state machine. Retain floors protect WAL history that another local process needs.

:::warning Safety option
`ApplicationDurabilityProvider` is a safety option, and a wrong value breaks durability.

- **Too high loses data.** Never report an index your application has not durably stored. Compaction can remove those entries, and restore does not redeliver them.
- **Too low is safe.** Entries above the floor are redelivered through `OnLogRestored`. Make your restore handler idempotent.
- **Left unset, the floor is the checkpoint alone.** If your application applies entries asynchronously, a crash can lose entries below the checkpoint that it had not flushed yet. Configure the provider in that case.
:::

## RocksDB Shared Memory Resources

`RocksDbWAL` can borrow a `RocksDbSharedResources` bundle supplied by the host application.

The bundle contains two objects.

- one RocksDB block cache
- one native RocksDB write-buffer manager.

When the bundle is passed to the `RocksDbWAL` constructor, the WAL applies the write-buffer manager to its `DbOptions` and applies the block cache to all RocksDB column families before it opens the database. The host application can also give the same bundle to its RocksDB database. Both databases then draw from one memory budget.

This is memory sharing only. The WAL database path and the column families don't change. The Raft log format and the recovery behavior don't change either.

`RocksDbWAL` does not own or dispose the bundle. The host must first dispose all databases that borrowed the bundle. Then it disposes `RocksDbSharedResources`.

See [Shared RocksDB Memory](../operations/shared-rocksdb-memory.md) for the user-facing setup and sizing model.

## SQLite Shard Batching

`SqliteWAL` stores logs in files named like `raft_shard{shardId}_{revision}.db`. A partition maps to a shard with `partitionId mod shardCount`. The adapter commits one transaction per shard. This means that a scheduler batch of `P` partitions that spans `S` shards costs `S` transactions and fsyncs.

The shard count controls the main SQLite batching tradeoff.

| Choice | Effect |
| --- | --- |
| Lower `shardCount` | More partitions share a shard. Cross-partition scheduler batches then collapse into fewer SQLite transactions and fsyncs. |
| Higher `shardCount` | More shard files can operate independently, which can improve concurrency when many partitions are active at the same time. |

For a new data directory, `new SqliteWAL(path, revision, logger, syncWrites, shardCount)` seeds the shard count. A `shardCount` of `0` uses `Environment.ProcessorCount`. After the directory is initialized, the resolved shard count is persisted in metadata and reused on later opens. Passing a different non-zero value for an existing directory fails fast because it would route existing partitions to different shard files.

`SqliteWAL` caches prepared statements per shard for its hot paths, for example upsert and point lookup. The wire format and the database layout don't change. The cache reduces repeated SQL parsing and command allocation under restore, backfill, and compaction-heavy workloads.

## Checkpoint Metadata

WAL backends maintain the latest committed checkpoint per partition as indexed metadata.

This avoids an unbounded scan of a large partition log to find the checkpoint. Restore needs the checkpoint, and so do compaction checks and snapshot-boundary decisions.

| Backend | Checkpoint metadata |
| --- | --- |
| `RocksDbWAL` | Stores `raft_last_checkpoint_p{partitionId}` in the metadata column family and updates it atomically with checkpoint writes and snapshot boundary installs. |
| `SqliteWAL` | Stores last checkpoints in dedicated metadata tables per shard and updates them in the same transaction as checkpoint mutations. |
| `InMemoryWAL` | Tracks last checkpoints in memory and recomputes only after operations that can remove the recorded checkpoint. |

`RocksDbWAL` also persists a per-partition compaction floor, which each compaction pass advances. See [Compaction Internals](compaction.md#checkpoint-lookup-and-the-rocksdb-compaction-floor).

## Follower Append Path

Followers receive append-log messages from the leader. The state machine validates the leadership and term expectations. Then it asks `RaftWriteAhead` to propose, commit, or roll back entries as needed.

Committed follower entries are applied to the application callback after the WAL write succeeds.

## Snapshot Boundary Install

Snapshot install is routed through the partition executor. A transport thread doesn't mutate WAL state directly.

After the application import hook succeeds, `RaftWriteAhead.InstallSnapshotBoundaryAsync` asks the backend to install a durable `CommittedCheckpoint` at the snapshot index. The operation also applies the Raft suffix rule.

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

WAL completions are not trusted blindly. Completion messages are checked against pending operations and log ranges. A completion is discarded if it is unknown or stale. A superseded or malformed completion is discarded too.

This means that the partition doesn't act on a storage completion from an older term or an already-processed operation. It also doesn't act on a completion for an invalid log range.
