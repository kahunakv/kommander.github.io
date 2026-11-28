# WAL Diagnostics

Use the tools on this page when you suspect that storage limits your cluster, or when you must prove that a WAL change helps. The WAL is the write-ahead log. A write commits only after a quorum of replicas stores it in their WAL. This means that slow disks make slow writes.

The metrics and methods on this page answer five questions.

- whether the WAL scheduler combines many writes into few storage calls
- whether the disk on one node is slow or stalled
- whether a leader gives up leadership because its local disk does not answer
- how many log entries a partition stores, and how many compaction can remove
- whether the RocksDB WAL shares its memory budget correctly with your own RocksDB database.

The page also describes `syncWrites: false`, a switch that makes writes faster in tests and benchmarks. It is not safe for production.

## WAL Batch Metrics

Six metrics describe the batches of the WAL scheduler.

- `raft.wal.batches_total`
- `raft.wal.operations_total`
- `raft.wal.batch_size`
- `raft.wal.write_duration_ms`
- `raft.wal.oldest_pending_write_age_ms`
- `raft.leader.wal_stall_step_downs_total`

`raft.wal.batches_total` counts the group writes from the scheduler to the storage adapter. One group write can include work from more than one partition.

`raft.wal.batch_size` records the number of operations that the scheduler drains for each partition in a group write. It does not report the number of partitions in the group.

Under load, a healthy batch pattern usually shows a rise in `raft.wal.operations_total` that is faster than the rise in `raft.wal.batches_total`. That pattern means that the scheduler amortizes several WAL operations into fewer storage calls.

The scheduler also has counters that are useful when you validate the WAL durability tuning. They are not meter instruments, and `IRaftWalScheduler` does not expose them. To read them, cast to `FairWalScheduler`.

```csharp
using Kommander.WAL.IO;

if (raft.WalScheduler is FairWalScheduler scheduler)
{
    long writes = scheduler.TotalBatchesWritten;
    long syncedWrites = scheduler.TotalSyncBatchesWritten;
    long partitions = scheduler.TotalPartitionsBatched;
}
```

`TotalSyncBatchesWritten` is the most direct signal for the single-fsync fast path. An fsync is a durable flush to disk. With `WalSingleFsyncCommit` disabled, a committed write usually causes sync work for the proposal and sync work for the commit. With the setting enabled, the scheduler can write a batch with committed markers only. That batch doesn't need a separate sync.

`TotalPartitionsBatched / TotalBatchesWritten` is useful when you tune `WalGroupCommitLingerMs`. The ratio must rise when the linger gathers more partitions into each group write.

## Durable-Write Stall Signals

`raft.wal.write_duration_ms` records how long each group WAL write spent in the storage engine. `raft.wal.oldest_pending_write_age_ms` shows the age of the oldest accepted WAL operation per partition that has not completed yet. When the age continues to rise, the disk or storage engine is not answering, even if the node sends heartbeats.

On a leader, `WalStallStepDownTimeout` (default `3 s`, `0` disables it) turns that local durable-write stall into a leadership decision. When the oldest pending local WAL write exceeds the timeout, the leader steps down and fails the waiting proposals. This means that callers can re-route. The node also doesn't campaign again until its local write completes. `raft.leader.wal_stall_step_downs_total` counts those demotions.

`WalStallWarnThreshold` (default `500 ms`) controls warning logs and peer protection. Followers include their oldest pending WAL write age in append acknowledgements. While the acknowledgements of a peer show a stall at or above that threshold, the leader pauses entry-carrying backfill to that peer. It also doesn't start a snapshot transfer to that peer. Neither one can complete on a stalled disk. Within `CompactionLiveReplicaLagBudget`, compaction on the leader doesn't go past the peer's reported durable frontier. This means that the follower can catch up from the log when its disk answers.

```mermaid
flowchart TD
    A["Oldest pending WAL write age"] --> B{"Where is the stall?"}
    B -- "leader, age over WalStallStepDownTimeout" --> C["Step down, fail waiting proposals"]
    C --> D["No campaign until its own write completes"]
    C --> CM["raft.leader.wal_stall_step_downs_total"]
    B -- "follower, age at or above WalStallWarnThreshold" --> E["Age reported in append acknowledgements"]
    E --> F["Leader pauses entry-carrying backfill and snapshot transfer"]
    E --> G["Leader holds retention at the reported durable frontier"]
```

## Count The Persisted Logs And The Removable Logs

`IWAL` gives two helpful count methods.

- `CountPersistedLogs(partitionId)`
- `CountRemovableLogs(partitionId)`

`CountPersistedLogs` returns the total number of persisted log rows for the partition.

`CountRemovableLogs` returns the number of persisted rows strictly below the last committed checkpoint.

These methods are useful in three cases.

- compaction diagnostics
- tests with a focus on the WAL
- an operational check that estimates the quantity of history that compaction can remove.

## Optional Non-Synchronous Writes

Both durable adapters support `syncWrites: false`.

```csharp
IWAL rocks = new RocksDbWAL("./data", "node-1", logger, syncWrites: false);
IWAL sqlite = new SqliteWAL("./data", "node-1", logger, syncWrites: false);
```

This setting can improve the throughput in CI and in benchmarks. Some local tests can also benefit.

## Durability Tradeoff

With `syncWrites: false`, an operating-system crash or a power loss can lose an acknowledged write. A process crash alone leaves the write with the operating system. This means that a process crash is not the risk that this setting adds. Do not use it in production. Use it only when machine-crash durability is not part of your validation.

For a production latency change that doesn't weaken quorum durability, prefer [WAL Commit Durability](./wal-commit-durability.md). Use the `WalSingleFsyncCommit` setting and the `WalGroupCommitLingerMs` setting. Do not disable the synchronous writes.

## Shared RocksDB Memory Checks

A host can pass `RocksDbSharedResources` to `RocksDbWAL`. [Shared RocksDB Memory](./shared-rocksdb-memory.md#observability) describes the two counters that confirm the setup, along with ownership guidance and size guidance.

## RocksDB WAL Health Gauges

`RocksDbWAL` publishes observable gauges that show whether the storage engine is healthy under write load.

- `raft.wal.delayed_write_rate`
- `raft.wal.write_stalled`
- `raft.wal.shard_live_sst_bytes`
- `raft.wal.shard_l0_files`
- `raft.wal.shard_l6_files`
- `raft.wal.alive_log_bytes`
- `raft.wal.table_readers_memory`
- `raft.wal.memtable_memory`
- `raft.wal.block_cache_usage`
- `raft.wal.block_cache_pinned_usage`

`raft.wal.delayed_write_rate` is nonzero when RocksDB is throttling WAL writers. `raft.wal.write_stalled` is `1` when RocksDB has stopped writes entirely. Either signal means that the storage engine is directly slowing Raft writes. Before you change Raft timeouts, look at the storage side, for example the disk bandwidth and the L0 file pressure. Shared write-buffer budgets and compaction settings can also cause it.

`raft.wal.shard_live_sst_bytes` tracks live SST bytes across the Raft-log shard column families. It should roughly follow the retained log window. Checkpoints, retention holds, application durability floors, and live-replica holds decide that window. If the bytes grow far beyond that window, compaction or whole-file reclamation is not keeping up.

`raft.wal.shard_l0_files` shows files waiting in L0. A climb toward the slowdown or stop trigger means RocksDB may start throttling writes. `raft.wal.shard_l6_files` helps identify old shard files that reached the bottom level and are not obsolete yet.

`raft.wal.alive_log_bytes` tracks live RocksDB `.log` files for the Raft WAL engine. Linear growth under one hot shard and otherwise idle partitions usually means a trickle-write column family is pinning old RocksDB log files. Tune `RocksDbWalTuning.MaxTotalWalSizeFlushUnits` to bound that replay tail.

The native-memory gauges help explain process RSS that is not visible in the managed heap.

| Gauge | What It Means |
| --- | --- |
| `raft.wal.table_readers_memory` | Open table-reader memory across the WAL engine, including SST index/filter blocks. If you don't pass shared resources, this can grow outside the cache budget. |
| `raft.wal.memtable_memory` | Memtable bytes across the WAL engine's column families, including immutable memtables waiting for flush. |
| `raft.wal.block_cache_usage` | Bytes resident in the block cache. With shared resources, this is the occupancy of the shared cache. |
| `raft.wal.block_cache_pinned_usage` | Bytes in the block cache that cannot currently be evicted. A value near the cache budget means that reads can hit disk, even with a large cache. |

When you use `RocksDbSharedResources`, Kommander charges index and filter blocks to the shared block cache. That should keep `raft.wal.table_readers_memory` small and move that memory into `raft.wal.block_cache_usage`, where the shared budget can account for it.

If a shared `WriteBufferManager` is too small for the configured `RocksDbWalTuning` flush unit, the WAL can flush before short-lived entries and tombstones meet in memory. That raises write amplification. Increase the shared memtable budget, lower the shard flush unit, or accept the extra flush cost after measuring it.
