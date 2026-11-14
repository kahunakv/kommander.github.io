# Compaction Internals

Compaction removes old WAL entries that are older than a checkpoint. The WAL is the write-ahead log. Compaction keeps the disk use of each node from growing without limit.

Read this page when the WAL keeps growing and you want to know why, or when you must know exactly what compaction can remove. After you read it, you can explain each compaction metric and each retention floor.

Compaction runs automatically, but it removes nothing until your application writes a checkpoint. To set up checkpoints and the compaction settings, read [Checkpoints And Compaction](../operations/checkpoints-and-compaction.md) and [Checkpointing And Recovery](../guides/checkpointing-and-recovery.md).

## Checkpoints

A checkpoint is a replicated log marker that says "the application has a stable point here." In Kommander, checkpoint entries use the same proposal and commit flow as other Raft log entries:

- `ProposedCheckpoint`
- `CommittedCheckpoint`
- `RolledBackCheckpoint`

Checkpoints do not replace application snapshots by themselves. They are markers that make it possible to remove old WAL entries once your application has enough durable state to recover without replaying everything before the checkpoint.

## Compaction Flow

One compaction pass:

1. reads the last checkpoint for the partition through `FairReadScheduler`
2. returns immediately if no checkpoint exists
3. computes the effective floor, the lowest of the floors in [Retain Floor](#retain-floor)
4. returns if that floor is not above `0`
5. makes one `IWAL.CompactLogsOlderThan` call on the read scheduler, passing the floor, `CompactNumberEntries`, and `MaxEntriesPerCompaction`.

The adapter removes only entries below the floor, and it does its own batching inside that one call, so durable backends commit one transaction or write per pass.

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

The relevant configuration values are:

| Setting | Meaning |
| --- | --- |
| `CompactEveryOperations` | Commit or follower-append WAL operations between automatic compaction triggers per partition. The counter drops once per operation, not once per entry. Set to `0` or lower to disable automatic compaction. |
| `CompactNumberEntries` | Delete batch size passed to the adapter. Values below `1` are clamped to `1`. |
| `MaxEntriesPerCompaction` | Removal cap for one pass, passed to the adapter. Values below `CompactNumberEntries` are clamped up to the effective batch size. |

What the two caps mean depends on the adapter:

| Adapter | Behavior in one pass |
| --- | --- |
| `SqliteWAL` | Deletes in batches of `CompactNumberEntries`, up to `MaxEntriesPerCompaction`, in one transaction. A larger backlog waits for the next pass. |
| `InMemoryWAL` | Removes up to `MaxEntriesPerCompaction` entries below the floor in one step. |
| `RocksDbWAL` | Removes everything below the floor. The cap bounds only the scan that counts the removed rows, not the deletion. See [the compaction floor](#checkpoint-lookup-and-the-rocksdb-compaction-floor). |

If you write a custom `IWAL` adapter, implement the caps inside `CompactLogsOlderThan`. Kommander does not call it in a loop.

## Retain Floor

Each partition can also have in-memory retention floors:

- a single floor set through `IRaft.SetMinRetainIndex`
- zero or more composable holds from `IRaft.AcquireRetentionHold`.

Compaction uses the lowest of:

- the last committed checkpoint
- the `SetMinRetainIndex` floor, when one is set
- the lowest active retention hold, when holds exist
- the application durability floor, when `ApplicationDurabilityProvider` is configured: compaction keeps every entry the application has not durably applied
- the live-replica floor: while a live follower has not replicated entries below the checkpoint, compaction holds at that follower's position.

The live-replica floor never reaches further below the checkpoint than the lag budget. `CompactionLiveReplicaLagBudget` sets a minimum of 1,000,000 entries by default, and `CompactionLiveReplicaLagWindow` can raise it with the write rate. A follower further behind than that needs a snapshot. See [Live Replica Lag Hold](../operations/checkpoints-and-compaction.md#live-replica-lag-hold).

The retain floor and holds let an application retain the WAL tail that is newer than its own durable local snapshot, while temporary consumers can acquire independent holds without overwriting each other.

Values `0` or lower clear `SetMinRetainIndex` protection or create a hold that contributes no protection. These two floors are local in-memory state. They reset on process restart and must be reasserted by the application.

## Checkpoint Lookup And The RocksDB Compaction Floor

WAL backends maintain the last committed checkpoint as indexed metadata rather than rediscovering it with an unbounded log scan during restore and compaction checks.

`RocksDbWAL` does not delete rows one by one. A pass persists a per-partition compaction floor at the effective floor. Rows below it stop being visible, and RocksDB drops whole files that hold only such rows. If several partitions share a column family, the files also hold other partitions' live rows, so the pass writes a range tombstone instead. Each pass starts its scan at the previous floor.

## Diagnostics

Compaction emits metrics even when it removes nothing:

- `raft.wal.compaction_passes_total{outcome=no_checkpoint}` means no committed checkpoint exists yet.
- `raft.wal.compaction_passes_total{outcome=floor_not_positive}` means retention floors left nothing removable.
- `raft.wal.compaction_passes_total{outcome=effective}` means the pass reached the WAL adapter.
- `raft.wal.compaction_passes_total{outcome=failed}` means the pass failed.
- `raft.wal.compaction_blocked_by_durability_floor_total` means the application durability floor prevented removal.
- `raft.wal.durability_floor_lag` reports the gap between the application durability floor and the checkpoint.
- `raft.wal.compaction_live_replica_hold_entries` reports the entries retained below the checkpoint for a live lagging follower, per pass.

These signals make a growing WAL easier to explain: either checkpoints are missing, retention floors are intentionally holding the tail, the application durability floor is behind, a live follower is lagging, or the adapter is failing compaction.

## Safety Boundary

Compaction only removes entries below the effective floor, which is never above the last committed checkpoint. Removing newer entries could break restore and follower catch-up.

Before relying heavily on compaction, make sure your application has a recovery strategy for state before the checkpoint. Kommander persists and replicates the Raft log; your application still owns its own domain snapshots or projections.

For partition `0` application deltas, `IRaftSystemStateTransfer` provides the whole-state repair path when a follower falls below the compaction floor. See [System Partition State Snapshots](../guides/system-partition-state-snapshots.md).
