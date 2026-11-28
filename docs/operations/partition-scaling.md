# Partition Scaling

Read this page when one node hosts many partitions and most of them are idle at any moment. A node can host thousands of partitions. In a simple design, each partition costs a thread and frequent timer work, even when it is idle. Kommander removes most of that idle cost. The thread use then follows the active partitions. It doesn't grow with the total partition count. The fast timer work on a node follows its active partitions and, under the default `EnableCheckQuorum`, the partitions that it leads.

Kommander supports clusters with many partitions, where only a smaller set is active at one moment.

Two runtime features make that practical.

- A shared executor pool. A partition then doesn't need a dedicated operating-system thread.
- Hot-set leader checks. Quiesced follower replicas then don't receive frequent `CheckLeader` ticks.

The hot set is the group of partitions on a node that receive the fast ticks. It contains the active partitions. While `EnableCheckQuorum` is on, it also contains the quiesced partitions that the node leads.

Both features are on by default. `EnableSharedExecutorPool = true` enables the pool and the hot-set checks. A follower replica leaves the hot set when it quiesces, and `EnableQuiescence` is also `true` by default. For most clusters, you do not need to change anything. Tune `PartitionExecutorPoolSize` only when the operation latency rises while the CPU is not saturated. See [How To Size The Pool](#how-to-size-the-pool).

These features are separate from the elastic partition APIs. Elastic partitions change the partition map. Partition scaling controls the CPU cost and the thread cost of many resident partitions.

## Shared Executor Pool

Each user partition is a serial Raft state machine. The work for one partition must run one operation at a time and in order. The simple implementation gives one thread to each partition. A cluster with thousands of mostly idle partitions then needs thousands of parked threads, and thousands of timer wakeups every few hundred milliseconds.

With the shared executor pool, idle partitions keep their state, but they own no dedicated worker threads. An active partition signals that it has work. A bounded pool then drains a slice of that work. The worker then moves to another ready partition.

With the pool, `RaftPartitionExecutor` owns the queues and the serial execution for one partition. The difference is the way that the runtime drains the queued work.

With `EnableSharedExecutorPool = true`, all partition executors share a fixed pool of worker threads.

1. A producer posts work to a partition executor.
2. The executor marks itself runnable and enters the global ready queue.
3. One pool worker acquires the run-lock of that partition.
4. The worker drains a bounded quantum of control, replication, client, and maintenance work.
5. The runtime requeues the partition if more work remains.

```mermaid
sequenceDiagram
    participant P as Producer
    participant E as RaftPartitionExecutor
    participant Q as Global ready queue
    participant W as Pool worker
    P->>E: post work
    E->>Q: mark runnable, enqueue
    Q->>W: next ready partition
    W->>E: acquire the run-lock
    Note over W,E: drain a bounded quantum of control, replication, client, and maintenance work
    opt more work remains
        W->>Q: requeue the partition
    end
    Note over W: move to another ready partition
```

One guarantee does not change: two workers never drain the same partition at the same time. Because of that single-owner rule, the Raft state machine is serial. The rule also prevents concurrency surprises in one partition that the application can see.

## Hot-Set Leader Checks

Kommander calls `CheckLeader` at regular intervals. The check sends heartbeats and detects missing leaders. When a leader is missing, the check starts an election.

With the shared executor pool enabled, a tick posts the fast timer work only to some user partitions. Five rules decide which partitions get it.

- Kommander always checks partition `0`, the system partition.
- Kommander checks active user partitions at each `CheckLeaderInterval`.
- Kommander skips quiesced follower replicas in the fast cycle.
- A quiesced leader is in the fast cycle while `EnableCheckQuorum` is on, which is the default. Kommander skips that leader if `EnableCheckQuorum` is off.
- A full safety sweep checks all partitions at each `UpdateNodesInterval`.

With the defaults, `CheckLeaderInterval` is `250 ms` and `UpdateNodesInterval` is `5 s`. Therefore, the fast cycle happens four times each second, and the full sweep happens approximately once in five seconds.

A quiesced leader is in the fast cycle because the tick of that partition drives the [check-quorum probe](../guides/partition-quiescence.md#check-quorum-probes). The sweep alone is too slow. By default, the sweep interval is `5 s`, and the check-quorum window is `2 s`. The tick does little work while the partition is quiesced. It evaluates check quorum and looks for a lagging peer.

:::warning Safety option
Do not turn off `EnableCheckQuorum` to remove these ticks. With it off, a leader that lost contact with its voters does not step down by itself. It continues to accept writes that can never commit until it learns of a newer term.
:::

## Relationship To Quiescence

Partition scaling and partition quiescence solve different parts of the same problem with many partitions.

| Feature | Reduces | How |
| --- | --- | --- |
| Shared executor pool | Thread cost and scheduler cost | Many partitions share a bounded worker pool. A partition doesn't get a dedicated thread. |
| Hot-set leader checks | Timer wakeups and CPU overhead | Quiesced follower replicas skip the fast `CheckLeader` ticks. Active partitions and, under `EnableCheckQuorum`, quiesced leaders keep them. |
| Partition quiescence | Network heartbeat traffic | Idle leaders stop the periodic heartbeats of each partition, apart from check-quorum probes. Followers then use SWIM node liveness. |

SWIM is the failure detector of Kommander. It tracks the liveness of each node.

The hot-set membership follows the quiescence state and the role of the node. A follower replica leaves the hot set when it quiesces. A leader leaves only if `EnableCheckQuorum` is off. A partition returns to the hot set when an event wakes it, for example a write or a relevant failure signal.

```mermaid
stateDiagram-v2
    [*] --> Hot
    Hot --> Cool: quiesced follower, or quiesced leader with EnableCheckQuorum off
    Cool --> Hot: write, append, or vote
    Cool --> Hot: SWIM marks the leader Suspect or Dead
    Hot --> [*]: partition stopped or removed
    note right of Hot
        CheckLeader every CheckLeaderInterval
        includes quiesced leaders while EnableCheckQuorum is on
    end note
    note right of Cool
        checked only by the full sweep
        every UpdateNodesInterval
    end note
```

See [Partition Quiescence](../guides/partition-quiescence.md) for the network side.

## Failover For Quiet Partitions

Kommander skips the fast ticks for quiet follower replicas. It does not forget them.

Kommander has two wake paths.

- SWIM marks the leader node `Suspect` or `Dead`. Kommander then returns each partition that believed in that leader to the hot set.
- The periodic full safety sweep checks all partitions as a backstop.

In normal operation, the failover of a quiet partition depends on SWIM detection. It does not wait for the slower sweep only.

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `EnableSharedExecutorPool` | `true` | Enables the shared partition executor pool and the hot-set optimization for `CheckLeader`. Set it to `false` only to isolate scheduler behavior, or to return to one thread for each partition on purpose. |
| `PartitionExecutorPoolSize` | `0` | The worker count for the shared executor pool. `0` means `Environment.ProcessorCount`. The runtime clamps a value below `0` to `1`. |
| `CheckLeaderInterval` | `250 ms` | The fast leader-check cadence for the system partition and the hot user partitions. |
| `UpdateNodesInterval` | `5000 ms` | The membership refresh cadence. It is also the approximate cadence of the full safety sweep across all partitions. |
| `EnableQuiescence` | `true` | Permits an idle partition to suppress its periodic heartbeats, and permits a quiesced follower replica to leave the hot set. |
| `QuiesceAfter` | `1500 ms` | The idle time before a partition can quiesce. |
| `EnableCheckQuorum` | `true` | **Safety option.** Makes a leader step down when it loses contact with a majority. While it is on, a quiesced leader is part of the hot set. |

There is no separate setting for the hot-set interval. `CheckLeaderInterval` and `UpdateNodesInterval` give the fast cadence and the slow cadence.

## How To Size The Pool

Start with the default `PartitionExecutorPoolSize = 0`. That default uses the processor count of the machine.

The pool size must follow the number of partitions that do CPU-side Raft work at the same time. It must not follow the total partition count. Ten thousand idle partitions do not need ten thousand executor threads.

Use these signals when you tune the pool.

- Increase `PartitionExecutorPoolSize` only if the operation latency rises while the CPU is not saturated.
- Keep the value when the CPU is saturated. More threads then mainly add context switches.
- Tune `WriteIOThreads` when the WAL writes are the bottleneck. The WAL is the write-ahead log.
- Do not set the pool size to the partition count. That setting recreates the cost of one thread for each partition.

The WAL scheduler and its write I/O threads do the fsync work. An fsync is a durable flush to disk. The partition executor workers must spend most of their time on state-machine scheduling and callbacks. They must not wait on the disk.

## What This Does Not Change

Partition scaling does not change the Raft safety rules, the quorum math, the log format, the terms, or the commit behavior.

It also does not unload the partition metadata. It does not close the WAL handle of a partition. Resident partitions remain in memory. Each WAL adapter manages the storage with its shared or sharded structures. This optimization covers only the thread cost and the scheduling cost of idle partitions, for example their periodic checks.

## Operational Notes

- Keep `EnableSharedExecutorPool = true` for large partition counts.
- When you size the pool, watch the queue depths and the operation latency.
- In each drain cycle of the executor, control-plane work has priority over client work.
- The partition lifecycle removes a stopped or removed partition from the hot set.
- Disable quiescence if you disable SWIM. Quiet partitions must not depend on node-liveness signals that are not available.

## Related Reading

- [Partition Quiescence](../guides/partition-quiescence.md)
- [SWIM Failure Detection](../guides/swim-failure-detection.md)
- [Scheduler Internals](../internals/scheduler.md)
- [Metrics And Diagnostics](../internals/metrics-and-diagnostics.md)
- [Configuration](../reference/configuration.md)
