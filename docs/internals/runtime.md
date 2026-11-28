# Runtime

Kommander's runtime is process-level coordination plus per-partition ownership. One `RaftManager` object coordinates the process. Each partition owns its Raft state.

Read this page when you debug startup or shutdown, or when you want to know which object owns which resource. It shows what `JoinCluster` starts, and the order in which `LeaveCluster` stops it. You do not need to manage these parts yourself.

To build and start a node, read [Creating A Node](../guides/creating-a-node.md).

## `RaftManager`

`RaftManager` is the main runtime object. It owns the node's identity and endpoint, plus everything in this diagram. For what each component does, see [Main Components](../architecture/overview.md#main-components).

```mermaid
flowchart LR
    M["RaftManager"]
    subgraph shared["Shared by every partition"]
        direction TB
        D["Discovery adapter"] ~~~ CM["Communication adapter"] ~~~ WAL[("IWAL adapter")] ~~~ HLC["Hybrid logical clock"]
        RS["FairReadScheduler"] ~~~ WS["FairWalScheduler"] ~~~ T["RaftTimerService"] ~~~ TD["RaftTransportDispatcher"]
        SC["RaftSystemCoordinator"]
    end
    subgraph parts["Partitions"]
        direction TB
        P0["Partition 0 (system)"]
        P1["Partition 1"]
        PN["Partition N"]
    end
    M --> shared
    M --> parts
    P0 -. "replicated ranges" .-> P1
    P0 -. "replicated ranges" .-> PN
```

On the discovery path, `JoinCluster` has four steps.

1. It registers the node through discovery.
2. It starts the fair schedulers.
3. It creates the system partition.
4. It waits until the user partitions are initialized.

`JoinCluster(seeds)` skips the discovery registration and instead asks the seeds to admit the node as a learner. The diagram shows the discovery path.

```mermaid
sequenceDiagram
    participant App as Application
    participant M as RaftManager
    participant D as Discovery
    participant P0 as Partition 0
    participant SC as RaftSystemCoordinator
    participant U as User partitions

    App->>M: JoinCluster()
    M->>D: register node
    Note over M: start fair schedulers, create partition 0
    M->>D: refresh known nodes
    Note over P0: partition 0 elects a leader
    SC->>P0: replicate initial partition map
    P0-->>SC: map committed
    SC->>U: start user partitions from the map
    M-->>App: JoinCluster completes once initialized
```

`LeaveCluster` stops work in a deliberate order of twelve steps.

1. Try to commit this node's removal from the cluster roster, if the node is in a committed roster with at least one other voter.
2. Mark the node as no longer joined.
3. Stop timers so no new periodic work is injected.
4. Drain the partition queues.
5. Stop the read and WAL schedulers while the executors are active. This means that WAL completions can be posted back.
6. Drain the partition queues again to process those completions.
7. Stop user partition executors.
8. Stop the system partition executor.
9. Stop the shared executor pool.
10. Stop transport dispatch.
11. Stop the system coordinator.
12. Dispose owned resources when you pass `dispose: true`.

## System Partition

Partition `0` is the system partition. It stores cluster metadata used by Kommander itself, especially partition ranges.

Application workload data belongs on user partitions. On partition `0`, public replication APIs reject only the reserved `_RaftSystem` log type, with a `RaftException`. Other log types are accepted and delivered to your callbacks. See [System Partition](../architecture/overview.md#system-partition) for when that is appropriate.

## User Partitions

User partitions start at `1`. They are created from ranges replicated through the system partition. Each user partition has these five items, separate from the other partitions.

- A range of hash values.
- A Raft leader.
- An executor.
- A state machine.
- A WAL recovery and commit path.

Different partitions can have different leaders. This means that Kommander spreads coordination work across nodes, and the order in a single partition is strict.
