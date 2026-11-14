# Splitting Hot Tenant Ranges

Use partition splits when one key range becomes much hotter than the rest of the cluster, and the hot keys spread across that range.

A split divides a hash range. A tenant that routes by one key hashes to one point in the range, so a split can separate that tenant from its neighbors but cannot spread its own load. To spread one hot tenant, route its work by finer keys first, such as `tenant-42/order-1` with `GetPrefixPartitionKey`.

## Problem

A partitioned system usually scales well until one partition becomes disproportionately busy.

Typical signs:

- a group of tenants on one partition receives far more traffic than the others
- one partition leader has much higher latency
- queue depth grows mainly on one partition
- one key range causes repeated backpressure while other partitions stay idle.

More nodes do not help while the hot range still routes to one partition.

## When This Is a Good Fit

Use this pattern when:

- workload is skewed, not uniform
- the hot data can be divided into smaller key ranges
- your application already routes by stable keys
- callers can refresh routing when the partition map changes.

## Kommander Pattern

Split the overloaded user partition into two hash ranges and let the updated partition map spread future work across both.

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

if (!split.Success)
{
    // For example NodeIsNotLeader, when this node does not lead partition 0.
    logger.LogWarning("Split failed: {Status}", split.Status);
    return;
}
```

Passing `targetPartitionId: 0` tells Kommander to assign a new user partition id automatically. Partition `0` itself remains reserved for the system partition.

```mermaid
flowchart LR
    subgraph Before["Before split"]
        P2["Partition 2: full hash range"]
    end
    subgraph After["After split"]
        direction TB
        L2["Partition 2: left half"]
        RN["Partition N: right half"]
    end
    P2 -->|"SplitPartitionAsync"| L2
    P2 -->|"new id assigned"| RN
```

## Applying State

Once the split finishes, your application should:

1. refresh the partition map
2. update any cached routing decisions
3. route again any write that fails with `PartitionMoved`
4. move or rebuild local state for the new partition if needed.

Kommander returns `PartitionMoved` only for a write with a non-zero `expectedGeneration`. Without that fence, a write with an out-of-date route still commits to the old partition, even if its key now belongs to the new one. Fence each write with the generation that you routed by:

```csharp
long generation = raft.GetPartitionGeneration(partitionId);

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "OrderCreated",
    payload,
    expectedGeneration: generation,
    cancellationToken: cancellationToken
);

if (result.Status == RaftOperationStatus.PartitionMoved)
{
    // Refresh the partition map, route the key again, and retry.
}
```

```mermaid
sequenceDiagram
    participant App as Application
    participant K as Kommander
    App->>K: ReplicateLogs(2, ..., expectedGeneration: old)
    K-->>App: PartitionMoved
    App->>K: GetPartitionMap
    K-->>App: Current ranges and generations
    Note over App: Route the key again
    App->>K: ReplicateLogs(current partition, ..., expectedGeneration: current)
    K-->>App: Success
```

```csharp
raft.OnPartitionMapChanged += ranges =>
{
    routingCache.Replace(ranges);
};
```

If your state machine keeps partition-local data, implement `IRaftStateMachineTransfer` and register it with `raft.RegisterStateMachineTransfer` on every node, so the new partition receives the right application state. Without one, your code must move the data with `ReplicateLogs`. See [State Transfer During A Split](../guides/elastic-partitions.md#state-transfer-during-a-split).

## What Your Application Owns

Kommander changes the replicated partition map. Your application still owns:

- the decision that a partition is hot enough to split
- the routing cache refresh
- any state transfer needed for the new partition
- client retry behavior when stale generation information is rejected.

## Notes

- Split only user partitions with ids greater than `0`.
- The caller must lead the source partition and the system partition (`0`). The split commits through partition `0`. A node that does not lead the source gets a `RaftException`. A node that does not lead partition `0` gets a result with `Success` false and `NodeIsNotLeader`. See [Leadership Transfer](../operations/leadership-control.md#leadership-transfer).
- Treat `PartitionMoved` as a normal reroute signal, not an exceptional failure.
- Watch metrics after the split to verify load actually spreads across partitions.
