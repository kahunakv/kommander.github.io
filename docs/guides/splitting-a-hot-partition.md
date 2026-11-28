# Splitting A Hot Partition

Split a partition when one user partition does much more work than the other partitions in the cluster.

A split usually follows one of these signals.

- One tenant or key range dominates the request volume.
- The queue depth of one partition is high for a long time.
- The leader of one partition is much hotter than the other leaders.
- The latency of one key range grows while the other partitions stay healthy.

A split spreads the work of one hot range over two partitions. Each partition is a separate Raft group with a separate leader. This means that different nodes can lead the two halves.

Kommander doesn't split a partition automatically. You decide when to split, and you call `SplitPartitionAsync` on a node that leads both the source partition and partition `0`. If your application has state for each partition, plan how that state moves. A registered `IRaftStateMachineTransfer` imports it on one node only, and the split can succeed even when that transfer fails. See [State Transfer Is Important](#state-transfer-is-important).

This guide gives the operational flow of a split. For the full API, see [Elastic Partitions](./elastic-partitions.md).

Kommander gives three load signals. They help you separate a busy partition from a saturated partition.

- `GetPartitionLogOpsPerSecond`
- `GetPartitionWalQueueDepth`
- `GetPartitionCommitWaitMs`

Read [Partition Load Signals](./partition-load-signals.md) before you build an automatic split trigger.

## What A Split Does

For a `HashRange` partition, a split creates a second partition. It then divides the original hash range in two parts.

In simple terms, a split has three effects.

- The source partition owns one part of the keyspace.
- The target partition receives the other part.
- New writes must use the updated partition map.

```mermaid
flowchart LR
    subgraph before["Before the split"]
        S0["Partition 2<br/>[start, end]"]
    end
    subgraph after["After the split"]
        direction TB
        S1["Partition 2<br/>[start, boundary - 1]"]
        T1["New target partition<br/>[boundary, end]"]
        S1 ~~~ T1
    end
    S0 -->|"keeps the lower part"| S1
    S0 -->|"boundary = HashBoundary or midpoint"| T1
```

Kommander can assign the id of the target partition. Pass `0` for that behavior.

Partition `0` is reserved for the system metadata. It can't be the target of a user split.

## Before You Split

Check these conditions first.

- The source partition is a user partition. Its id is more than `0`.
- The local node leads the source partition and partition `0`, the system partition. The map change replicates through partition `0`. A node that leads only the source gets `Status = NodeIsNotLeader`. [Merging Idle Partitions](./merging-idle-partitions.md#leadership-requirement) shows how to move a leadership.
- Your application is ready to refresh its routing state.
- Your application registered a state-transfer behavior, if the data must move with the new partition.

The split request is easy. The difficult parts are usually the transfer of the application state and the clean reroute of the cached keys.

## Basic Split Example

```csharp
RaftPartitionLifecycleResult result = await raft.SplitPartitionAsync(
    sourcePartitionId: 2,
    targetPartitionId: 0,
    plan: new RaftSplitPlan
    {
        HashBoundary = null,
        TargetRoutingMode = RaftRoutingMode.HashRange
    },
    ct: cancellationToken
);
```

The example sets four parameters.

- `sourcePartitionId: 2` splits partition `2`.
- `targetPartitionId: 0` asks Kommander to assign a new user partition id.
- `HashBoundary = null` uses the midpoint of the current hash range.
- `TargetRoutingMode = HashRange` puts the new partition in the normal hash-based routing.

## After The Split Completes

After a successful split, callers have four tasks.

1. Refresh your partition map.
2. Update each routing cache.
3. Expect a `PartitionMoved` status for a caller with stale generation information.
4. Route those requests again with the latest map.

`GetPartitionMap` returns the current map.

```csharp
IReadOnlyList<RaftPartitionRange> map = raft.GetPartitionMap();
```

Pass `expectedGeneration` on your writes. A stale caller then gets `PartitionMoved`, and its write doesn't go to an old partition layout.

```mermaid
sequenceDiagram
    participant App as Application
    participant Old as Leader of the cached partition
    participant New as Leader of the owning partition
    App->>Old: ReplicateLogs with a stale expectedGeneration
    Old-->>App: PartitionMoved
    Note over App: GetPartitionMap, then update the routing cache
    App->>New: ReplicateLogs with the current generation
    New-->>App: Success
```

## State Transfer Is Important

Your state machine can keep local domain state for each partition. A split is then more than a routing event. Some data can need a move from the state of the old partition to the state of the new partition.

That is the reason for this method.

```csharp
raft.RegisterStateMachineTransfer(new MyStateMachineTransfer());
```

If you don't register a state transfer, a split changes only the routing, and the new partition can start with an empty application state.

A registered transfer does not guarantee the move either. `result.Success` means that the map change committed. It does not prove that state moved.

- `ImportRange` is called once, on the node that coordinates the split. Your application must get the data to the other replicas of the target.
- The split succeeds even if the export or the import fails. `result.StateTransfer` contains the outcome.

See [State Transfer During A Split](./elastic-partitions.md#state-transfer-during-a-split) for the details.

```mermaid
sequenceDiagram
    participant App as Application
    participant SL as Source partition leader
    participant Sys as System coordinator, partition 0
    participant X as IRaftStateMachineTransfer
    App->>SL: SplitPartitionAsync
    SL->>Sys: Split request
    Note over Sys: Phase 1 commits the map. Source and target are Splitting
    opt Transfer registered
        Sys->>X: ExportRange(plan, upToIndex)
        X-->>Sys: Snapshot stream
        Sys->>X: ImportRange(targetPartitionId, snapshot)
        Note over Sys,X: On this node only. A failure is only logged.
    end
    Note over Sys: Phase 2 commits the map. Both are Active with a new generation
    Sys-->>SL: Status and generation
    SL-->>App: RaftPartitionLifecycleResult
```

## A Simple Operating Pattern

Use this sequence for a first implementation.

1. Detect a constant high rate in the replicated log and WAL saturation. The WAL is the write-ahead log.
2. Split the partition on a node that leads the source and partition `0`.
3. Refresh the partition map on all the application nodes.
4. Retry each `PartitionMoved` write with the new map.
5. Make sure that different nodes lead the two partitions, if your goal is less fsync pressure. An fsync is a durable flush to disk.
6. Make sure that the load signals improve after the routing becomes stable, for example the queue depth and the latency.

The WAL group commit can combine writes from several partitions on one node. Therefore, a split in place does not always add fsync capacity. The new partition needs a leader on another node when the disk saturation is the problem.

## Good Fit

A split is a good fit in these conditions.

- The traffic is skewed toward one partition.
- You can divide the keys cleanly.
- The application can tolerate a reroute during the change of the topology.
- You want to spread the leadership and the write load across more partitions.

## Related Reading

- [Elastic Partitions](./elastic-partitions.md)
- [Partition Load Signals](./partition-load-signals.md)
- [Partitioning](../architecture/partitioning.md)
- [Partitions And Splitting Internals](../internals/partitions-and-splitting.md)
