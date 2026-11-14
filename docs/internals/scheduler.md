# Scheduler Internals

Kommander separates state-machine execution from blocking storage work. Storage calls then do not block the Raft state machine of a partition, and one busy partition cannot starve the others.

Read this page when you tune WAL batching, investigate latency under load, or check how Kommander shares work between partitions. The schedulers run automatically. Their worker counts and batch sizes have defaults in [Configuration](../reference/configuration.md).

To change the WAL commit behavior, read [WAL Commit Durability](../operations/wal-commit-durability.md). To learn how overload reaches callers, read [Backpressure And Admission Control](backpressure-and-admission-control.md).

The partition executor owns Raft state. The read and WAL schedulers own synchronous storage calls.

## Partition Executor

`RaftPartitionExecutor` is a serial executor for one partition. It has separate queues for four classes of work:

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

The executor starts by restoring the WAL. If restore fails, it stops instead of accepting normal Raft operations against incomplete state.

## Fair WAL Scheduler

`FairWalScheduler` handles synchronous writes to `IWAL`. Compaction deletes are the exception: they run on the read scheduler so they do not contend with the write path.

Its goals are:

- preserve FIFO write order inside each partition
- allow different partitions to write concurrently
- prevent one hot partition from starving others
- batch compatible writes within a drain cycle
- coalesce ready partitions into cross-partition group commits
- apply per-partition backpressure instead of allowing unbounded queues
- drain accepted work on shutdown.

Each partition has its own pending queue. A global ready queue contains partition ids, not individual writes. A partition appears at most once in the ready queue, so workers rotate across active partitions instead of being monopolized by one partition.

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

SQLite benefits from the same scheduler behavior through shard-level batching. `SqliteWAL` maps partitions to a fixed pool of shard databases and then groups each scheduler batch by shard. If a scheduler group includes many partitions but they span only a few SQLite shards, the adapter commits one transaction per shard instead of one transaction per partition. With one SQLite shard, a full cross-partition scheduler group can commit in one SQLite transaction.

Per-partition ordering is preserved with an in-flight guard. A partition included in one worker's group batch cannot be drained by another worker until that batch completes.

## Fair Read Scheduler

`FairReadScheduler` handles synchronous WAL reads. It uses the same broad model:

- partition-tagged read queues
- FIFO order within a partition
- fair dispatch across partitions
- bounded per-partition queue depth
- task completion when the synchronous read returns.

Reads that semantically depend on prior writes are submitted after the write completion callback fires. That preserves the expected write-then-read ordering for a partition.

The read scheduler also guards against reschedule stranding. If a partition receives more read work while a worker is between draining and clearing its in-flight marker, the scheduler requeues that partition so the new work cannot remain parked until unrelated activity wakes the scheduler. Concurrent drain races are handled the same way: at most one worker owns a partition at a time, and any work that arrives during that ownership is made visible for a later drain.

Read work can also be coalesced when callers submit compatible batchable reads for the same partition. The scheduler preserves per-partition ordering, but it can execute a group of ready reads through one batch executor call instead of issuing many independent backend calls. This is useful for restore, backfill, and diagnostics paths that produce several nearby WAL reads under load.

## Backpressure

The fair schedulers have per-partition queue limits. When the limit is reached, the enqueue throws a backpressure exception instead of silently creating an unbounded backlog.

Without these limits, client work could grow without bound and delay control-plane work such as heartbeats and vote handling.

For the full request path, including client proposal admission, WAL write limits, drain quanta, and how overload surfaces to callers, see [Backpressure And Admission Control](backpressure-and-admission-control.md).
