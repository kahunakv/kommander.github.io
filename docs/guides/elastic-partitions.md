# Elastic Partitions

Elastic partitions let you change the partition layout of a live cluster. You do not need to know the correct partition count in advance. When one key range gets too hot, you split it. When two ranges go quiet, you merge them.

An application can do four operations.

- Create a new partition, for example for a new workload segment.
- Split a hot partition into two partitions, when one tenant or key range becomes much hotter than the others.
- Merge two partitions that are mostly idle.
- Remove a partition that it no longer needs, such as an unrouted partition that the application manages.

Kommander doesn't change the layout automatically. Your application decides when to act and calls the APIs. [Partition Load Signals](./partition-load-signals.md) help you decide.

This page lists the APIs, and the application behavior that you must plan for, such as the routing changes and the transfer of state during a split.

Partition `0` is reserved for the system configuration of Kommander. The elastic partition APIs apply to user partition `1` and above.

For a step-by-step procedure, read these pages.

- [Splitting A Hot Partition](./splitting-a-hot-partition.md)
- [Merging Idle Partitions](./merging-idle-partitions.md)

## Routing Modes

Each partition in the map uses one of two routing modes.

- `HashRange`
- `Unrouted`

### HashRange

A `HashRange` partition takes part in the normal key-based routing.

The `GetPartitionKey` and `GetPrefixPartitionKey` methods return it.

Use this mode when the application wants Kommander to route the keys automatically.

`GetPartitionKey` and `GetPrefixPartitionKey` behave differently.

- `GetPartitionKey("tenant-42/order-1001")` hashes the prefix before the last `/`. Therefore, the effective routing key is `tenant-42`.
- `GetPrefixPartitionKey("tenant-42/order-1001")` hashes the full string exactly as you give it.

Therefore, `GetPartitionKey` is useful when related records must stay together under a shared prefix. `GetPrefixPartitionKey` is useful when the full key must decide the placement.

The two calls below use the same key.

```csharp
int tenantPartition = raft.GetPartitionKey("tenant-42/order-1001");
int exactKeyPartition = raft.GetPrefixPartitionKey("tenant-42/order-1001");
```

In the first call, all the keys with the `tenant-42` prefix before the last slash go to the same partition. In the second call, two different full keys can go to different partitions. This occurs even with the same prefix.

### Unrouted

An `Unrouted` partition is in the partition map. The hash-based routing helpers don't return it.

Use this mode when the application addresses a partition directly by its id. That application does not route through a hash key.

## Primary APIs

`IRaft` gives the elastic partition methods.

### Create A Partition

```csharp
RaftPartitionLifecycleResult created = await raft.CreatePartitionAsync(
    partitionId: 10,
    mode: RaftRoutingMode.Unrouted,
    ct: cancellationToken
);
```

For a `HashRange` partition, give the range explicitly.

```csharp
RaftPartitionLifecycleResult created = await raft.CreatePartitionAsync(
    partitionId: 10,
    mode: RaftRoutingMode.HashRange,
    hashRange: (start: 1000, end: 1999),
    ct: cancellationToken
);
```

The create call follows four rules.

- Only the leader of the system partition, partition `0`, can make this call. On any other node it throws `RaftException`.
- The call is idempotent when the partition exists in the `Active` state.
- A `HashRange` range that overlaps another range is not allowed.
- When the cluster is at `MaxPartitions`, a new partition returns `PartitionLimitReached`. The map doesn't change, and the requested id isn't consumed.

Use `GetNextAvailablePartitionId()` as the start point when your application allocates the partition ids dynamically.

```csharp
int partitionId = raft.GetNextAvailablePartitionId();

RaftPartitionLifecycleResult created = await raft.CreatePartitionAsync(
    partitionId,
    mode: RaftRoutingMode.Unrouted,
    ct: cancellationToken
);
```

The helper knows the tombstones. Kommander doesn't use the id of a removed partition again. The helper is advisory, and it doesn't reserve the id. Therefore, two concurrent allocators must handle a failure of `CreatePartitionAsync`. They can also retry with a new id.

### Remove A Partition

```csharp
RaftPartitionLifecycleResult removed = await raft.RemovePartitionAsync(
    partitionId: 10,
    ct: cancellationToken
);
```

The remove call follows four rules.

- Only the leader of partition `0` can make this call. On any other node it throws `RaftException`.
- The call is idempotent when the partition is already `Removed`.
- A repeated removal call tries the WAL reclamation again. The WAL is the write-ahead log.
- A removal during a split or a merge is not allowed.

### Split A Partition

```csharp
RaftPartitionLifecycleResult split = await raft.SplitPartitionAsync(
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

The split call follows five rules.

- The caller must lead the source partition and partition `0`. The map change replicates through partition `0`. A node that does not lead the source throws `RaftException`. A node that leads the source but not partition `0` gets `Status = NodeIsNotLeader`.
- `targetPartitionId = 0` means the assignment of the next available id.
- `HashBoundary = null` means a split at the midpoint.
- The new partition uses `TargetRoutingMode` from the plan, which defaults to `HashRange`. It does not inherit the mode of the source.
- A split adds a data partition. This means that it returns `PartitionLimitReached` when the cluster is at `MaxPartitions`.

For a `HashRange` partition, the source becomes the left half, and the target becomes the right half.

### Merge Partitions

```csharp
RaftPartitionLifecycleResult merged = await raft.MergePartitionsAsync(
    survivorPartitionId: 2,
    sourcePartitionId: 3,
    plan: new RaftMergePlan
    {
        SurvivorPartitionId = 2,
        SourcePartitionId = 3
    },
    ct: cancellationToken
);
```

The merge call follows five rules.

- The caller must lead both partitions and partition `0`. A node that does not lead both partitions throws `RaftException`. A node that leads them but not partition `0` gets `Status = NodeIsNotLeader`.
- Both partitions must be `Active`.
- For `HashRange`, the two partitions must be adjacent.
- Kommander finishes the in-flight Raft work of the source and removes the source. Then it deletes the source WAL.
- The survivor absorbs the range of the source, but not its application state. See [Merging Idle Partitions](./merging-idle-partitions.md#state-transfer-considerations).

## Return Type

The partition lifecycle APIs return a `RaftPartitionLifecycleResult`.

```csharp
public sealed class RaftPartitionLifecycleResult
{
    public bool Success { get; init; }
    public RaftOperationStatus Status { get; init; }
    public long Generation { get; init; }
    public RaftStateTransferOutcome StateTransfer { get; init; }
}
```

| Field | Meaning |
| --- | --- |
| `Success` | The map change committed. For a split, it does not prove that your application state moved. Read `StateTransfer`, and see [State Transfer During A Split](#state-transfer-during-a-split). |
| `Status` | The failure condition or the success condition. |
| `Generation` | The committed generation of the partition entry after the change. |
| `StateTransfer` | The outcome of the state transfer of a split. Other operations return `NotAttempted`. |

## Bound The Partition Count

A live partition has a resource cost on each replica that hosts it, for example its Raft state and its WAL data. Set `MaxPartitions` when application behavior or automatic splitting must not grow that cost past a limit.

```csharp
RaftConfiguration configuration = new()
{
    InitialPartitions = 16,
    MaxPartitions = 256
};
```

The default is `0`, which means no limit. The count excludes the system partition (`0`) and removed tombstones. Partitions in `Splitting` or `Draining` count too because they consume resources.

At the limit, `CreatePartitionAsync` and `SplitPartitionAsync` return `RaftOperationStatus.PartitionLimitReached`. The refusal happens before a proposal changes the partition map: the map version does not advance and the target id is not consumed. A create for an already active id remains idempotent, while a removal or merge frees one slot.

`InitialPartitions` cannot be greater than a nonzero `MaxPartitions`. Startup validation fails for that configuration. The system-partition leader enforces the limit. This means that all nodes must use the same value. Otherwise, a leader change can change the effective limit.

## Read The Partition Map

Three methods let an application examine the current partition layout.

```csharp
IReadOnlyList<RaftPartitionRange> map = raft.GetPartitionMap();
long generation = raft.GetPartitionGeneration(partitionId: 2);
int nextId = raft.GetNextAvailablePartitionId();
```

`GetPartitionMap()` returns a snapshot copy of the current map. A change to the returned list doesn't affect Kommander.

Each `RaftPartitionRange` includes eight fields.

- `PartitionId`
- `StartRange`
- `EndRange`
- `Generation`
- `State`
- `RoutingMode`
- `Replicas`
- `ReplicationFactor`

`Replicas` is the committed set of nodes that host the range. It applies with replica placement enabled. An empty replica list means full replication across all voters in the committed roster. `ReplicationFactor` is an override for one range. A value of `0` means that the range inherits `RaftConfiguration.ReplicationFactor`.

A partition has four lifecycle states.

- `Active`
- `Splitting`
- `Draining`
- `Removed`

```mermaid
stateDiagram-v2
  [*] --> Active : CreatePartitionAsync
  [*] --> Splitting : split target created
  Active --> Splitting : split phase 1
  Splitting --> Active : split phase 2
  Active --> Draining : merge phase 1, source only
  Draining --> Removed : merge phase 2
  Active --> Removed : RemovePartitionAsync
  Removed --> [*]
```

## Event For A Change Of The Partition Map

An application can subscribe to this event.

```csharp
raft.OnPartitionMapChanged += ranges =>
{
    return;
};
```

The event fires each time that Kommander applies a new partition map. That can happen for six reasons.

- a startup restore
- the replication of the system configuration
- a phase transition of a split
- a phase transition of a merge
- a create operation or a remove operation
- a change of the replica placement.

Use the event when your application must refresh a routing cache. Also use it to rebalance the local workers, or to update an operational view of the partition layout.

Keep the handlers fast. A handler must not block the coordinator path.

## Generation Fence And PartitionMoved

The generation fence is the primary safety feature of elastic partitions for a user. A generation fence protects a partition from a write with an old generation number.

`ReplicateLogs` has an optional `expectedGeneration` parameter.

```csharp
long generation = raft.GetPartitionGeneration(partitionId);

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    type: "OrderCreated",
    data: payload,
    cancellationToken: cancellationToken,
    expectedGeneration: generation
);
```

The partition can move to a newer generation before the write is admitted. The request then returns `RaftOperationStatus.PartitionMoved`.

That protects a caller that cached an old partition id before the end of a split or a merge.

The application must then do three steps.

1. Refresh the partition map or the generation.
2. Route the key again.
3. Retry against the current owner.

```mermaid
sequenceDiagram
  participant App as Application
  participant K as Kommander node
  App->>K: GetPartitionGeneration(partitionId)
  K-->>App: generation 4
  Note over K: a split or merge commits, generation 5
  App->>K: ReplicateLogs(expectedGeneration = 4)
  K-->>App: PartitionMoved
  App->>K: GetPartitionMap(), route the key again
  App->>K: ReplicateLogs on the current owner, current generation
  K-->>App: Success
```

## State Transfer During A Split

Elastic partitions change the routing map. They do not move your application state. A registered transfer can help during a split, within the limits below.

You can register one implementation.

```csharp
raft.RegisterStateMachineTransfer(new MyTransfer());
```

The implementation uses `IRaftStateMachineTransfer`.

With that implementation registered, the coordinator can do three steps.

1. It exports a snapshot of the source range.
2. It imports the snapshot on the local node, for the target partition.
3. It replicates a checkpoint into the target partition.

`ImportRange` is called once, on the coordinator node only. The checkpoint does not contain your state. This means that the other replicas of the target do not receive the imported data this way. Getting the data to those replicas is your application's job.

```mermaid
sequenceDiagram
  participant C as System coordinator
  participant T as IRaftStateMachineTransfer
  participant Tgt as Target partition
  Note over C: phase 1 committed, source and target Splitting
  C->>T: ExportRange(plan, snapshotIndex)
  T-->>C: snapshot stream
  C->>T: ImportRange(targetPartitionId, snapshot)
  C->>Tgt: ReplicateCheckpoint
  Note over C,T: a failure does not stop the split, and StateTransfer reports it
  Note over C: phase 2, source and target Active
```

A missing or failed transfer does not stop the split, and Kommander ships no entries in its place. The split continues to phase 2. `SplitPartitionAsync` starts that phase at once. This means that your code gets no pause to act in.

Therefore, `Success` does not prove that the state moved. Read `result.StateTransfer`.

| `StateTransfer` | Meaning |
| --- | --- |
| `NotAttempted` | No transfer is registered on the coordinator node. No state moved. |
| `ExportFailed` | `ExportRange` threw. No state moved. |
| `ImportFailed` | `ImportRange` threw. The import can be partial if your implementation is not atomic. |
| `CheckpointFailed` | The import finished on the coordinator node, but the checkpoint did not commit after one retry. For example, this node may not lead the new target partition yet. |
| `Completed` | All three steps finished. However, the other replicas of the target do not have the imported data. |

Your application must move the state itself unless the value is `Completed`, and it must always get the data to the other replicas.

## Interaction With Replica Placement

Elastic partitions and replica placement share the committed partition map.

When `ReplicationFactor > 0`, four rules apply.

- A new partition receives an initial replica set. Kommander selects it from the voter nodes with the lowest load.
- A split target inherits the replica set of the source partition. The source data is already on those nodes.
- A merge survivor receives the union of both replica sets. The placement rebalancer can reduce that set later.
- A change of the replica placement increments `Generation`. Therefore, a stale writer receives `PartitionMoved` in this case too.

Use `GetPartitionReplicas(partitionId)` when a client must route directly to the nodes that host a partition. This is important for a gRPC deployment and a REST deployment. A node that is not a replica cannot forward the request there.

## What Your Application Owns

Elastic partitions change the partition map of Kommander and the WAL ownership boundaries. Your application owns the rest.

- the move of the state during a split or a merge, including to the replicas that `ImportRange` does not reach
- the choice between a direct partition id and a routed key
- the refresh of the local caches
- the retry after a `PartitionMoved` status
- each external index or projection that must follow the new partition layout.

## Practical Rules

- Use `HashRange` when Kommander must route the keys automatically.
- Use `GetPartitionKey` when the prefix before the last `/` defines the shard.
- Use `GetPrefixPartitionKey` when the full key defines the shard.
- Use `Unrouted` when the application addresses a partition directly.
- Treat `Generation` as part of the write contract when the routing information can be stale.
- Subscribe to `OnPartitionMapChanged` if the application caches the partition layout.
- Use `GetPartitionReplicas` when replica placement is enabled and a client must select a host node.
- Do not expect a split or a merge to migrate your application state automatically.
- Avoid partition `0` for application data, unless you follow [System Partition State Snapshots](./system-partition-state-snapshots.md).
