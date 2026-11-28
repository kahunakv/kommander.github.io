# Architecture Overview

Kommander is an embedded Raft runtime for .NET services.

At a high level, it stores the same ordered log on several nodes. Your application proposes changes, and Kommander replicates them through Raft. The nodes apply committed entries in the same order.

Kommander is also partitioned. Each user partition is a separate Raft group with a separate leader and log. A node can lead one partition and follow another, which spreads coordination work across the cluster.

```mermaid
flowchart TB
    subgraph N1[Node 1]
        direction TB
        N1S["Partition 0<br/>system"]:::leader
        N1A["Partition 1<br/>leader"]:::leader
        N1B["Partition 2<br/>follower"]
        N1C["Partition 3<br/>follower"]
        N1W[(WAL)]
        N1S ~~~ N1A ~~~ N1B ~~~ N1C ~~~ N1W
    end
    subgraph N2[Node 2]
        direction TB
        N2S["Partition 0<br/>system"]
        N2A["Partition 1<br/>follower"]
        N2B["Partition 2<br/>leader"]:::leader
        N2C["Partition 3<br/>follower"]
        N2W[(WAL)]
        N2S ~~~ N2A ~~~ N2B ~~~ N2C ~~~ N2W
    end
    subgraph N3[Node 3]
        direction TB
        N3S["Partition 0<br/>system"]
        N3A["Partition 1<br/>follower"]
        N3B["Partition 2<br/>follower"]
        N3C["Partition 3<br/>leader"]:::leader
        N3W[(WAL)]
        N3S ~~~ N3A ~~~ N3B ~~~ N3C ~~~ N3W
    end
    N1 <--> N2 <--> N3
```

Large partition counts use a shared executor pool and hot-set leader checks. This means that an idle partition doesn't need a dedicated thread or high-frequency timer work. See [Partition Scaling](../operations/partition-scaling.md).

By default, user partitions are replicated to all committed voters. When `ReplicationFactor` is set, each user partition can record a smaller replica set in the committed partition map. Quorum (the majority of voters that must store an entry before it commits), elections, and leadership are then scoped to that partition's voter replicas. See [Replica Placement](../guides/replica-placement.md).

## Main Components

| Component | Role |
| --- | --- |
| `RaftManager` | Main `IRaft` implementation. Owns the node-wide resources, such as the partitions and the adapters, and controls the lifecycle. |
| `RaftPartition` | Per-partition wrapper around the Raft state machine and executor. |
| `RaftPartitionExecutor` | Serial owner for one partition's operations. It processes each input one at a time, for example a client proposal or a WAL completion. |
| `RaftPartitionStateMachine` | The Raft protocol logic, for example elections and replication. |
| `RaftSystemCoordinator` | Owns system partition behavior, for example the partition map and dynamic membership. |
| `RaftWriteAhead` | Facade over `IWAL` for the WAL work of a partition, from recovery to compaction. |
| `IWAL` | Write-ahead log (WAL) adapter that stores the Raft log. Kommander ships implementations for RocksDB and SQLite, and an in-memory implementation for tests. The external `SolariumDb.Kommander` package supplies `SolariumWAL`. Durability depends on the adapter and its sync setting: `InMemoryWAL` does no fsync, and a durable adapter with `syncWrites: false` can lose acknowledged writes in a crash. |
| `ICommunication` | Node-to-node transport. Kommander ships gRPC and REST transports, and an in-memory transport for tests. |
| `IDiscovery` | Bootstrap/contact discovery. With dynamic membership, discovery is not the authority for who can vote. |
| `FairReadScheduler` / `FairWalScheduler` | Fair schedulers that move blocking WAL reads and writes away from the partition execution path. |
| `RaftTimerService` | Periodically injects timed work, for example heartbeats and leadership checks. |
| `RaftTransportDispatcher` | Sends outbound protocol messages. It doesn't mutate partition state directly. |

```mermaid
flowchart LR
    App([Application]) -->|"ReplicateLogs"| RM[RaftManager]
    RM --> P1[RaftPartition]
    P1 --> EX[RaftPartitionExecutor]
    EX --> SM[RaftPartitionStateMachine]
    RM --> SYS[RaftSystemCoordinator]
    SM --> SCH[FairReadScheduler / FairWalScheduler]
    SCH --> WAL[(IWAL)]
    SM <--> COM[ICommunication]
    COM <--> Peers([Peer nodes])
    RM --> DIS[IDiscovery]
    SM -.->|"OnReplicationReceived"| App
```

## Startup Flow

A node starts in five steps.

1. The application constructs a `RaftManager`. Its timers start, but they skip their work until the node joins.
2. `JoinCluster` registers the node through discovery or contacts seeds, and it starts the schedulers and the system partition. The user partitions start from the committed partition map.
3. Each partition restores its WAL.
4. Committed entries are replayed through `OnLogRestored`.
5. Leaders are elected per partition.

When dynamic membership is used, a new node joins as a learner first. A learner receives the log but does not vote. It catches up before it is promoted to voter. This means that the existing quorum is not weakened during catch-up.

If a node was evicted while it was restarting or partitioned, it can automatically rejoin when `EnableAutoRejoin` is enabled. The node goes through the same learner catch-up and promotion path as an ordinary join.

## Write Flow

A normal `ReplicateLogs` call takes six steps.

1. The application calls the leader for the target partition.
2. The leader assigns the next log index and the current term.
3. The leader writes the proposed entry to the local WAL. By default, it sends `AppendLogs` at the same time (`FanOutBeforeLocalWrite`).
4. Followers write the entry to their WALs and acknowledge it.
5. The leader commits once the local write is done and a quorum has acknowledged.
6. Committed entries are delivered to `OnReplicationReceived`.

For the same path through the runtime components, read [Request Flow](../internals.md#request-flow). For the storage steps, read [Leader Write Path](../internals/wal.md#leader-write-path).

```mermaid
sequenceDiagram
    participant App as Application
    participant L as Partition leader
    participant LW as Leader WAL
    participant F as Followers
    App->>L: ReplicateLogs
    Note over L: Assign next log index and current term
    par FanOutBeforeLocalWrite (default)
        L->>LW: Write proposed entry
    and
        L->>F: AppendLogs
        F->>F: Write entry to WAL
        F-->>L: Acknowledge
    end
    Note over L: Local write durable and quorum reached. Commit
    L-)F: Commit
    L-->>App: Committed result
    Note over L,F: Committed entries go to OnReplicationReceived
```

With `autoCommit: true`, the leader commits as soon as quorum is reached. With `autoCommit: false`, the caller uses the returned proposal ticket with `CommitLogs` or `RollbackLogs`.

When a newly elected leader inherits prior-term entries above its local commit frontier, the new leader doesn't publish its leadership until an internal promotion barrier (a no-op entry from the new term) commits and the inherited entries are drained into the application state machine. That prevents a node from advertising itself as leader while its local projection is behind.

## Restore Flow

The WAL is the source of truth after a restart, for whatever the adapter made durable. See the `IWAL` row in [Main Components](#main-components).

Restore takes seven steps.

1. Kommander reads the retained logs for the partition.
2. The contiguous WAL frontier and the committed frontier are reconstructed.
3. When `ApplicationDurabilityProvider` is configured, the replay start moves to the application durability floor. The floor is the highest index that your application confirms as stored in its durable storage.
4. Proposed and rolled-back entries are ignored for application restore.
5. Committed application entries are delivered through `OnLogRestored`.
6. System entries rebuild the partition map and the membership state.
7. The partition becomes available for normal Raft operation.

```mermaid
flowchart TD
    A[Read retained WAL logs] --> B[Rebuild WAL and commit frontiers]
    B --> C{ApplicationDurabilityProvider set?}
    C -->|Yes| D[Move the replay start to the application durability floor]
    C -->|No| E[Replay committed entries]
    D --> E
    E --> F{Entry type}
    F -->|Proposed or rolled back| G[Skip]
    F -->|Committed application entry| H["OnLogRestored"]
    F -->|System entry| I[Rebuild partition map and membership]
    H --> J[Partition available for Raft]
    I --> J
```

Your application should treat `OnLogRestored` as the path that rebuilds local state from committed history.

A partition whose log is shorter than what the node acknowledged does not simply resume. See [Lost Acknowledged Entries](../internals/wal.md#lost-acknowledged-entries).

## System Partition

Partition `0` is reserved for Kommander system state.

It stores cluster-wide metadata, for example the partition map and the replica placement of user partitions. It also stores the dynamic membership roster and the lifecycle records of splits and merges.

Applications may also store small cluster-wide control state on partition `0` under their own log type. The `_RaftSystem` log type is reserved for Kommander. If those application entries are deltas, register `IRaftSystemStateTransfer` so compacted followers can be repaired with a whole-state snapshot.

Application data that belongs to normal workload partitions must use user partitions `1` and above.

The common rule is: anything that affects safety is committed through Raft. Partition ownership and cluster membership are not decided by local discovery snapshots or gossip.

When a follower falls below a compaction floor, the point below which the leader has removed WAL entries, snapshot installation goes through the partition's single-writer executor and writes a durable checkpoint boundary before normal backfill resumes.

## Pluggable Layers

Kommander has three pluggable layers.

- storage through `IWAL`
- transport through `ICommunication`
- bootstrap discovery through `IDiscovery`.

This means that the same Raft runtime works in production with durable WALs and network transports, and in deterministic tests with in-memory adapters.

<ArchDiagram
  group="Kommander node"
  sources={[
    {label: 'Partition 1', icon: 'log'},
    {label: 'Partition 2', icon: 'log'},
    '…',
    {label: 'Partition N', icon: 'log'},
  ]}
  hub={{label: 'RaftManager', icon: 'layers'}}
  targets={[
    {label: 'IWAL', sub: 'RocksDB, SQLite, Solarium, in-memory', icon: 'database'},
    {label: 'ICommunication', sub: 'gRPC, REST, in-memory', icon: 'server'},
    {label: 'IDiscovery', sub: 'Bootstrap contacts', icon: 'chip'},
  ]}
  title="The partitions of a Kommander node go through the RaftManager. The RaftManager uses three pluggable adapters. IWAL is for storage. ICommunication is for transport. IDiscovery is for bootstrap discovery."
/>

## Related Reading

- [Raft In Kommander](./raft.md)
- [Runtime Internals](../internals/runtime.md)
- [Dynamic Cluster Membership](../guides/dynamic-cluster-membership.md)
- [System Partition State Snapshots](../guides/system-partition-state-snapshots.md)
- [Snapshot Installation](../operations/snapshot-installation.md)
- [Elastic Partitions](../guides/elastic-partitions.md)
- [Log Backfill And Catch-Up](../guides/log-backfill-and-catch-up.md)
- [Partition Quiescence](../guides/partition-quiescence.md)
- [Partition Scaling](../operations/partition-scaling.md)
