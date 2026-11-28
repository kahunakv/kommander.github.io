# Shared RocksDB Memory

Some applications embed Kommander and also use RocksDB for their own local data. Kahuna is a typical example. One process can host a Kommander `RocksDbWAL` and an application RocksDB database. The WAL is the write-ahead log.

If the two databases aren't coordinated, they use separate RocksDB memory resources. One process can then hold two block caches. The memtable memory of each database also grows separately.

`RocksDbSharedResources` lets the host create one shared bundle of RocksDB memory. The host passes the bundle to the `RocksDbWAL` of Kommander and to the RocksDB database of the host. This reduces the duplicate memory overhead. It does not merge the databases. It does not change the WAL format.

<ArchDiagram
  group="One host process"
  sources={[{label: 'Kommander RocksDbWAL', icon: 'log'}, {label: 'Host RocksDB database', icon: 'database'}]}
  hub={{label: 'RocksDbSharedResources', icon: 'layers'}}
  targets={[{label: 'Block cache', sub: '(one LRU cache of totalBytes)', icon: 'chip'}, {label: 'Write-buffer manager', sub: '(memtableBudgetBytes)', icon: 'chip'}]}
  title="The Kommander RocksDbWAL and the host RocksDB database in one process both borrow RocksDbSharedResources. The bundle contains one LRU block cache and one write-buffer manager. Their on-disk files stay separate."
/>

The bundle also helps a node that uses only `RocksDbWAL`. If there is no bundle, no budget bounds the memory of the WAL's table readers, and that memory grows with live SST bytes. With a bundle, that memory moves under the block cache budget.

The feature is opt-in. `RocksDbWAL` behaves as before if you pass no shared resources. Use the feature when your process uses the `RocksDbWAL` of Kommander and the total memory usage matters. One of these two conditions must also be true.

- The same process also opens another RocksDB database, and you want one budget for the cache and the memtables of both databases.
- The WAL is the only database, and you want to bound its table-reader memory.

The budget is a target. The block cache is deliberately soft, and the write-buffer manager does not stall writes. This means that usage can go above the budget. Kommander chooses this because a hard limit would surface as write errors or stalls when a database that shares the budget flushes a memtable.

It does not apply to `SqliteWAL` or to `InMemoryWAL`. Do not use this feature to share data between the databases. It covers the in-process RocksDB memory objects only.

## What It Shares

| Resource | Shared | Notes |
| --- | --- | --- |
| Block cache | Yes | One RocksDB LRU block cache applies to the WAL column families of Kommander and to the host database. |
| Write-buffer manager | Yes | One native RocksDB write-buffer manager accounts for the memtable memory of the databases that share it. |
| WAL table-reader index/filter blocks | Yes, for Kommander's WAL | When shared resources are passed to `RocksDbWAL`, Kommander charges shard index/filter blocks to the shared block cache, and they no longer count as unbounded table-reader memory. |
| RocksDB background environment | Already shared | The default process environment of RocksDB is already common in the process. |
| On-disk data | No | The Kommander WAL files and the host database files stay separate. |
| Raft behavior | No | Raft behavior doesn't change, for example the replication or the recovery. |

## Basic Usage

Create the bundle one time in the composition root of the host application.

```csharp
using Kommander.WAL;

RocksDbSharedResources shared = RocksDbSharedResources.CreateWithUnifiedBudget(
    totalBytes: 512L * 1024 * 1024,
    memtableBudgetBytes: 128L * 1024 * 1024
);

IWAL wal = new RocksDbWAL(
    path: walPath,
    revision: nodeRevision,
    logger: logger,
    syncWrites: true,
    sharedResources: shared
);
```

Then put the same `shared.BlockCache` and `shared.WriteBufferManagerHandle` into the RocksDB options of the host application. Do this before that database opens. The handle is a raw native pointer. It needs a native call on the host's `DbOptions`.

```csharp
using RocksDbSharp;

BlockBasedTableOptions tableOptions = new BlockBasedTableOptions()
    .SetBlockCache(shared.BlockCache); // Apply to every column family.

Native.Instance.rocksdb_options_set_write_buffer_manager(
    dbOptions.Handle,
    shared.WriteBufferManagerHandle);
```

There is no `RaftConfiguration` property for this feature. The host already selects the WAL adapter. Therefore, you configure the sharing when you pass `sharedResources` to the `RocksDbWAL` constructor.

## Budget Size

`CreateWithUnifiedBudget(totalBytes, memtableBudgetBytes)` creates two objects.

- one LRU block cache with the size `totalBytes`
- one write-buffer manager with a memtable sub-budget of `memtableBudgetBytes`.

The memtable budget is part of the total cache budget. Therefore, `memtableBudgetBytes` must be less than `totalBytes` or equal to it.

The RocksDB memtable usage depends on the column families. The RocksDB WAL of Kommander uses several column families. A shared memtable budget that is too small can cause frequent flushes. It can also couple the write behavior of the host database to the WAL write path of Kommander.

If you see that coupling in the write path, share the block cache only in the host database, and do not attach the shared write-buffer manager there. The block cache is often the larger duplicate resource on the read side.

## Ownership And Lifetime

The host owns `RocksDbSharedResources`.

Obey these five rules.

1. Create the bundle before you open the databases that use it.
2. Pass the bundle to `RocksDbWAL` through the constructor.
3. Pass its cache and its write-buffer manager to each host RocksDB database before that database opens.
4. Dispose all databases that borrowed the bundle first.
5. Dispose `RocksDbSharedResources` last.

```mermaid
sequenceDiagram
    participant H as Host
    participant S as RocksDbSharedResources
    participant W as RocksDbWAL
    participant D as Host RocksDB database
    H->>S: CreateWithUnifiedBudget
    H->>W: construct with sharedResources
    H->>D: open with BlockCache and WriteBufferManagerHandle
    Note over W,D: both draw from the shared budget
    H->>W: Dispose
    H->>D: Dispose
    H->>S: Dispose last
```

`RocksDbWAL` borrows the bundle. It does not dispose it.

An early disposal of the bundle must not cause a crash. RocksDB has internal native shared references to the objects. However, an early disposal is a usage error. The memory accounting can become misleading while the databases are open.

## Observability

`RocksDbSharedResources` gives two members for observability.

| Property | Meaning |
| --- | --- |
| `MemtableMemoryUsage` | The current bytes that the shared write-buffer manager tracks. This value rises when a database that shares the manager writes data. |
| `BlockCache.GetUsage()` | The current occupancy of the block cache. This value is most useful after read traffic fills the cache. In a pure append workload, it can stay almost constant. |

To verify the sharing, watch `MemtableMemoryUsage` during a write through Kommander and a write through the host database. Both databases draw from the same budget if both writes move that shared counter.

Kommander also exports RocksDB WAL memory gauges through the `Kommander` meter. See [RocksDB WAL Health Gauges](./wal-diagnostics.md#rocksdb-wal-health-gauges) for the list.

Read these with process RSS and the host database's own metrics. `raft.wal.block_cache_usage` can look large because it includes the blocks of all databases that borrowed the cache. That is expected. After you enable shared resources, `raft.wal.table_readers_memory` should shrink for Kommander's WAL. The index/filter blocks move under the shared cache budget.

## What Does Not Change

Shared RocksDB memory does not change these seven items.

- the Raft commit semantics
- the WAL recovery behavior
- the on-disk format
- the database paths
- the partition layout
- the snapshot behavior and the checkpoint behavior
- the network compatibility.

It is an in-process memory optimization.

## Related Reading

- [Adapters](../reference/adapters.md)
- [WAL Internals](../internals/wal.md)
- [WAL Diagnostics](./wal-diagnostics.md)
