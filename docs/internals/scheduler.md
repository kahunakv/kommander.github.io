# Scheduler Internals

Kommander separates state-machine execution from blocking storage work. Storage calls then do not block the Raft state machine of a partition, and one busy partition cannot starve the others.

Read this page when you tune WAL batching or investigate latency under load. It also shows how Kommander shares work between partitions. The schedulers run automatically. Their worker counts and batch sizes have defaults in [Configuration](../reference/configuration.md).

To change the WAL commit behavior, read [WAL Commit Durability](../operations/wal-commit-durability.md). To learn how overload reaches callers, read [Backpressure And Admission Control](backpressure-and-admission-control.md).

The partition executor owns Raft state. The read and WAL schedulers own synchronous storage calls.

## Partition Executor

`RaftPartitionExecutor` is a serial executor for one partition. It has separate queues for four classes of work.

| Kind | Weight | Examples |
| --- | ---: | --- |
| Control | `8` | heartbeats, vote requests, vote responses, leadership checks |
| Replication | `4` | append logs, append completions, WAL completions |
| Client | `2` | proposals, commits, rollbacks, ticket checks |
| Maintenance | `1` | restore, drain barriers, maintenance work |

The executor drains these queues in weighted-fair order. Control traffic gets more turns than client traffic so client proposals cannot starve heartbeats and elections.

```mermaid
flowchart LR
    subgraph E["RaftPartitionExecutor (one partition)"]
        direction TB
        QC["Control queue"] ~~~ QR["Replication queue"] ~~~ QK["Client queue"] ~~~ QM["Maintenance queue"]
    end
    D["Drain cycle"]
    SM["RaftPartitionStateMachine"]
    QC -->|"1st: up to 8"| D
    QR -->|"2nd: up to 4"| D
    QK -->|"3rd: up to 2"| D
    QM -->|"4th: up to 1"| D
    D -->|"serial, on the executor"| SM
    D -. "repeat while work remains" .-> D
```

The executor starts by restoring the WAL. If restore fails, the executor stops. It doesn't accept normal Raft operations against incomplete state.

## Fair WAL Scheduler

`FairWalScheduler` handles synchronous writes to `IWAL`. Compaction deletes are the exception: they run on the read scheduler so they do not contend with the write path.

The scheduler has seven goals.

- Preserve the FIFO write order in each partition.
- Allow different partitions to write concurrently.
- Prevent one hot partition from starving others.
- Batch compatible writes within a drain cycle.
- Coalesce ready partitions into cross-partition group commits.
- Apply per-partition backpressure, which puts a bound on the queues.
- Drain accepted work on shutdown.

Each partition has a separate pending queue. A global ready queue contains partition ids. It doesn't contain individual writes. A partition appears at most once in the ready queue. This means that workers rotate across the active partitions, and one partition can't monopolize them.

When several partitions are ready at the same time, one worker can drain up to `MaxWalGroupBatchPartitions` partition queues and issue one `IWAL.Write` call that spans all of them. Within each partition, it drains up to `MaxWalBatchSize` operations and preserves FIFO order.

```mermaid
flowchart LR
    subgraph PQ["Per-partition pending queues (FIFO)"]
        direction TB
        P1["Partition 1"] ~~~ P2["Partition 2"] ~~~ P3["Partition 3"]
    end
    RQ["Ready queue (partition ids, each at most once)"]
    W["Write worker"]
    G["Group batch: up to MaxWalGroupBatchPartitions partitions, up to MaxWalBatchSize ops each"]
    IW[("One IWAL.Write")]
    EX["Owning partition executors"]
    P1 --> RQ
    P2 --> RQ
    P3 --> RQ
    RQ --> W --> G --> IW
    IW -. "completions" .-> EX
```

This is a group-commit optimization. For RocksDB, the grouped call becomes one `WriteBatch` and one `db.Write` even when many partitions are included. With `syncWrites: true`, the default, that write includes one fsync, the flush that makes data durable on disk. `InMemoryWAL` does no fsync.

Application-facing batching such as `ReplicateEntries` happens before this layer. It can turn mixed typed records into fewer Raft proposals for one partition. The WAL scheduler then treats those proposal writes like ordinary partition-tagged WAL work and may coalesce them with other ready partitions.

SQLite benefits from the same scheduler behavior through shard-level batching. `SqliteWAL` maps partitions to a fixed pool of shard databases and then groups each scheduler batch by shard. If a scheduler group includes many partitions but they span only a few SQLite shards, the adapter commits one transaction per shard. This is fewer than one transaction per partition. With one SQLite shard, a full cross-partition scheduler group can commit in one SQLite transaction.

Per-partition ordering is preserved with an in-flight guard. A partition included in one worker's group batch cannot be drained by another worker until that batch completes.

## Fair Read Scheduler

`FairReadScheduler` handles synchronous WAL reads. It uses the same broad model, with five properties.

- Partition-tagged read queues.
- FIFO order within a partition.
- Fair dispatch across partitions.
- Bounded per-partition queue depth.
- Task completion when the synchronous read returns.

Reads that semantically depend on prior writes are submitted after the write completion callback fires. That preserves the expected write-then-read ordering for a partition.

The read scheduler also guards against reschedule stranding. If a partition receives more read work while a worker is between draining and clearing its in-flight marker, the scheduler requeues that partition so the new work cannot remain parked until unrelated activity wakes the scheduler. Concurrent drain races are handled the same way: at most one worker owns a partition at a time, and any work that arrives during that ownership is made visible for a later drain.

Read work can also be coalesced when callers submit compatible batchable reads for the same partition. The scheduler preserves per-partition ordering, but it can execute a group of ready reads through one batch executor call. Many independent backend calls are then not necessary. This is useful for paths that produce several nearby WAL reads under load, for example restore and backfill.

## Backpressure

The fair schedulers have per-partition queue limits. When the limit is reached, the enqueue throws a backpressure exception. This stops a silent and unbounded growth of the backlog.

If these limits didn't exist, client work could grow indefinitely and delay control-plane work, for example heartbeats and vote handling.

For more information about the full request path, see [Backpressure And Admission Control](backpressure-and-admission-control.md). That page covers the full path, for example client proposal admission and how overload surfaces to callers.
