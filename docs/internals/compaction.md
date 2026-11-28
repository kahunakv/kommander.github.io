# Compaction Internals

Compaction removes old WAL entries that are older than a checkpoint. The WAL is the write-ahead log. Compaction puts a bound on the disk use of each node.

Read this page when the WAL continues to grow and you want to know why, or when you must know exactly what compaction can remove. After you read it, you can explain each compaction metric and each retention floor.

Compaction is automatic. However, it can't remove an entry until your application writes a checkpoint. To set up checkpoints and the compaction settings, read [Checkpoints And Compaction](../operations/checkpoints-and-compaction.md) and [Checkpointing And Recovery](../guides/checkpointing-and-recovery.md).

## Checkpoints

A checkpoint is a replicated log marker that says "the application has a stable point here." In Kommander, checkpoint entries use the same proposal and commit flow as other Raft log entries, with three log types.

- `ProposedCheckpoint`
- `CommittedCheckpoint`
- `RolledBackCheckpoint`

Checkpoints do not replace application snapshots by themselves. They are markers. When your application has enough durable state, it can recover from the checkpoint forward. The old WAL entries before the checkpoint can then be removed.

## Compaction Flow

One compaction pass has five steps.

1. It reads the last checkpoint for the partition through `FairReadScheduler`.
2. It returns immediately if no checkpoint exists.
3. It computes the effective floor, the lowest of the floors in [Retain Floor](#retain-floor).
4. It returns if that floor is not above `0`.
5. It makes one `IWAL.CompactLogsOlderThan` call on the read scheduler. The call passes the floor and the two caps, `CompactNumberEntries` and `MaxEntriesPerCompaction`.

The adapter removes only entries below the floor. It batches the work in that one call. This means that a durable backend commits one transaction or write per pass.

```mermaid
flowchart TD
    T(["CompactEveryOperations trigger"]) --> CP["Read last checkpoint via FairReadScheduler"]
    CP --> HAS{"Committed checkpoint exists?"}
    HAS -->|no| NC["outcome=no_checkpoint"]
    HAS -->|yes| FL["Effective floor = lowest of checkpoint, application durability floor, retention holds, SetMinRetainIndex, and live-replica floor"]
    FL --> POS{"Floor above 0?"}
    POS -->|no| NP["outcome=floor_not_positive"]
    POS -->|yes| EF["outcome=effective"]
    EF --> CL["One IWAL.CompactLogsOlderThan call, with both caps"]
    CL -. "exception" .-> FA["outcome=failed"]
```

Three configuration values control compaction.

| Setting | Meaning |
| --- | --- |
| `CompactEveryOperations` | Commit or follower-append WAL operations between automatic compaction triggers per partition. The counter drops once for each operation. An operation with several entries counts once. Set to `0` or lower to disable automatic compaction. |
| `CompactNumberEntries` | Delete batch size passed to the adapter. Values below `1` are clamped to `1`. |
| `MaxEntriesPerCompaction` | Removal cap for one pass, passed to the adapter. Values below `CompactNumberEntries` are clamped up to the effective batch size. |

The meaning of the two caps depends on the adapter.

| Adapter | Behavior in one pass |
| --- | --- |
| `SqliteWAL` | Deletes in batches of `CompactNumberEntries`, up to `MaxEntriesPerCompaction`, in one transaction. A larger backlog waits for the next pass. |
| `InMemoryWAL` | Removes up to `MaxEntriesPerCompaction` entries below the floor in one step. |
| `RocksDbWAL` | Removes everything below the floor. The cap bounds only the scan that counts the removed rows. It doesn't bound the deletion. See [the compaction floor](#checkpoint-lookup-and-the-rocksdb-compaction-floor). |

If you write a custom `IWAL` adapter, implement the caps in `CompactLogsOlderThan`. Kommander does not call it in a loop.

## Retain Floor

Each partition can also have two kinds of in-memory retention floors.

- A single floor set through `IRaft.SetMinRetainIndex`.
- A composable retention hold from `IRaft.AcquireRetentionHold`. A partition can have zero or more of them.

Compaction uses the lowest of five floors.

- The last committed checkpoint.
- The `SetMinRetainIndex` floor, when one is set.
- The lowest active retention hold, when at least one hold exists.
- The application durability floor, when `ApplicationDurabilityProvider` is configured. Compaction doesn't remove an entry that the application has not durably applied.
- The live-replica floor. While a live follower has not replicated entries below the checkpoint, compaction stops at the position of that follower.

The live-replica floor can't go further below the checkpoint than the lag budget. `CompactionLiveReplicaLagBudget` sets a minimum of 1,000,000 entries by default, and `CompactionLiveReplicaLagWindow` can raise it with the write rate. A follower further behind than that needs a snapshot. See [Live Replica Lag Hold](../operations/checkpoints-and-compaction.md#live-replica-lag-hold).

The retain floor and a retention hold both let an application retain the WAL tail that is newer than its durable local snapshot. Temporary consumers can each acquire an independent hold, and one hold doesn't overwrite another.

Values `0` or lower clear `SetMinRetainIndex` protection or create a hold that contributes no protection. These two floors are local in-memory state. They reset on process restart and must be reasserted by the application.

## Checkpoint Lookup And The RocksDB Compaction Floor

WAL backends maintain the last committed checkpoint as indexed metadata. Restore and compaction checks then don't need an unbounded log scan to find it.

`RocksDbWAL` does not delete rows one by one. A pass persists a per-partition compaction floor at the effective floor. Rows below it stop being visible. RocksDB drops the files that contain only such rows. If several partitions share a column family, the files also contain the live rows of other partitions. In that case, the pass writes a range tombstone. Each pass starts its scan at the previous floor.

## Diagnostics

Compaction emits metrics even when it doesn't remove an entry.

- `raft.wal.compaction_passes_total{outcome=no_checkpoint}` means no committed checkpoint exists yet.
- `raft.wal.compaction_passes_total{outcome=floor_not_positive}` means that the retention floors left no entry to remove.
- `raft.wal.compaction_passes_total{outcome=effective}` means the pass reached the WAL adapter.
- `raft.wal.compaction_passes_total{outcome=failed}` means the pass failed.
- `raft.wal.compaction_blocked_by_durability_floor_total` means the application durability floor prevented removal.
- `raft.wal.durability_floor_lag` is the gap between the application durability floor and the checkpoint.
- `raft.wal.compaction_live_replica_hold_entries` is the number of entries retained below the checkpoint for a live lagging follower, per pass.

These signals make a growing WAL easier to explain: either checkpoints are missing, retention floors are intentionally holding the tail, the application durability floor is behind, a live follower is lagging, or the adapter is failing compaction.

## Safety Boundary

Compaction only removes entries below the effective floor, which is never above the last committed checkpoint. Removing newer entries could break restore and follower catch-up.

Before relying heavily on compaction, make sure your application has a recovery strategy for state before the checkpoint. Kommander persists and replicates the Raft log. Your application owns its domain snapshots or projections.

For partition `0` application deltas, `IRaftSystemStateTransfer` provides the whole-state repair path when a follower falls below the compaction floor. See [System Partition State Snapshots](../guides/system-partition-state-snapshots.md).
