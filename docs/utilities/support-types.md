# Support Types

This page lists public helper types. You meet most of them as parameter types or return types of the [elastic partition APIs](../guides/elastic-partitions.md). This means that you read about them when you split or merge partitions, and when you place partition replicas. The other types are general helpers that Kommander uses internally. You can use them in your own code, but you do not need them to use Kommander.

## Parallelization Extensions

`Kommander.Support.Parallelization` contains `ForEachAsync` extensions for five collection types.

- `IEnumerable<T>`
- `IAsyncEnumerable<T>`
- `List<T>`
- arrays
- `HashSet<T>`

```csharp
using Kommander.Support.Parallelization;

await items.ForEachAsync(maxDegreeOfParallelism: 8, async item =>
{
    await Process(item);
});
```

## SmallDictionary

`SmallDictionary<TKey, TValue>`, in `Kommander.Support.Collections`, is a fixed-capacity, non-thread-safe dictionary optimized for very small maps.

Use it where the expected key count is small and predictable.

## Partition Types

Elastic partition APIs use a few public support types. They live in `Kommander.System`, except `RaftPartitionLifecycleResult`, which lives in `Kommander.Data`.

- `RaftPartitionRange`: one partition-map entry. It includes these values.
  - `PartitionId`
  - hash range
  - `Generation`
  - `State`
  - `RoutingMode`
  - `Replicas`
  - `ReplicationFactor`
- `RaftReplica`: one node that hosts a partition range when replica placement is enabled.
- `RaftReplicaRole`: `Voter`, `Learner`, or `Removing`.
- `RaftPartitionLifecycleResult`: result from a create or a remove operation. Split and merge operations return it too.
- `RaftSplitPlan`: optional split configuration, for example the target partition id and the routing mode. It can also set the hash boundary.
- `RaftMergePlan`: identifies the survivor and source partitions during merge.
- `RaftPartitionState`: `Active`, `Splitting`, `Draining`, `Removed`.
- `RaftRoutingMode`: `HashRange`, `Unrouted`.

See [Elastic Partitions](../guides/elastic-partitions.md) and [Replica Placement](../guides/replica-placement.md) for when applications should use these types.
