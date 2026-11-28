# Merging Cooled Partitions

Use partition merges when traffic has cooled down and the cluster is carrying more user partitions than it needs.

A merge reverses a split from [Splitting Hot Tenant Ranges](splitting-hot-tenant-ranges.md) after the load goes away.

## Problem

After a temporary traffic spike or a migration, a cluster can be left with many lightly used partitions.

Each extra partition adds overhead.

- extra leaders to monitor
- more partition-local workers or caches
- more routing entries than the workload justifies
- more operational noise than necessary.

## When This Is a Good Fit

Use this pattern in these cases.

- adjacent hash-range partitions are both quiet
- a previous split is no longer justified
- fewer active leaders would simplify operations
- the application can consolidate work under one survivor partition.

## Kommander Pattern

Merge the quiet source partition into a survivor partition that will continue serving the combined range.

```csharp
RaftPartitionLifecycleResult merged = await raft.MergePartitionsAsync(
    survivorPartitionId: 2,
    sourcePartitionId: 3,
    ct: cancellationToken
);

if (!merged.Success)
{
    // For example NodeIsNotLeader, when this node does not lead partition 0.
    logger.LogWarning("Merge failed: {Status}", merged.Status);
    return;
}
```

The source partition enters `Draining` and is then removed, and Kommander deletes its WAL. The survivor remains the active partition for the combined hash range. `Draining` is a state in the partition map. It does not mean that data moved, and the second phase starts right after the first commits.

:::warning Move your state before you merge
No log entries move to the survivor, and the merge calls no state-transfer hook. After the merge, the source partition's log can't be replayed. Before you merge, make the source partition's state durable where the survivor can use it, or propose it again into the survivor.
:::

```mermaid
flowchart LR
    subgraph Before["Before merge"]
        direction TB
        S2["Partition 2: survivor"]
        S3["Partition 3: adjacent range"]
    end
    subgraph After["After merge"]
        direction TB
        M2["Partition 2: combined range"]
        R3["Partition 3: Removed"]
    end
    S2 -->|"MergePartitionsAsync"| M2
    S3 -.->|"range absorbed"| M2
    S3 -->|"Draining, then removed"| R3
```

## Applying State

After the merge, your application has four tasks.

1. Refresh the partition map.
2. Stop routing new requests to the removed source partition.
3. Route again any request that fails. A write to the survivor with an old `expectedGeneration` returns `PartitionMoved`, and a write to the removed source throws a `RaftException`.
4. Start serving the source range from the state that you moved before the merge.

```csharp
raft.OnPartitionMapChanged += ranges =>
{
    routingCache.Replace(ranges);
    workerAssignments.Rebalance(ranges);
};
```

If the application has per-partition projections or workers, this is the point to stop the source partition's workers and to start using the state that you moved.

## What Your Application Owns

Kommander coordinates the replicated merge. Your application owns the rest.

- deciding that the partitions are quiet enough to merge
- ensuring the right node initiates the merge
- tearing down source-partition local workers
- moving application state and read models before the merge.

## Notes

- Partition `0` is reserved and cannot be merged.
- The local node must lead the survivor, the source, and the system partition (`0`). The merge commits through partition `0`. A node that does not lead the survivor or the source gets a `RaftException`. A node that does not lead partition `0` gets a result with `Success` false and `NodeIsNotLeader`. See [Leadership Transfer](../operations/leadership-control.md#leadership-transfer).
- For hash-range partitions, the ranges must be adjacent.
- Merging is often easiest after leadership has been intentionally concentrated on one node.
