# Merging Idle Partitions

Merge two partitions when the cluster has more user partitions than the workload needs.

A merge usually has one of these reasons.

- Two adjacent hash ranges both have a light load.
- An earlier split solved a traffic spike that no longer exists.
- You want fewer active leaders and less partition overhead.
- A drained source partition must go back into its neighbor.

A merge removes the fixed cost of a partition that you no longer need. For example, the leader of the partition and its heartbeat work go away.

Kommander doesn't merge partitions automatically. You decide when to merge, and you call `MergePartitionsAsync` on a node that leads both partitions and partition `0`. A merge does not move your application state. Move that state before you merge.

This guide gives the merge flow for the application. For the full lifecycle API, see [Elastic Partitions](./elastic-partitions.md).

## What A Merge Does

A merge combines two user partitions into one survivor partition.

For a `HashRange` partition, the two ranges must be adjacent. The survivor absorbs the source range. Kommander finishes the in-flight Raft work of the source partition and removes the partition. Then it deletes the source WAL. This moves no data to the survivor.

Kommander does not merge the system partition. Partition `0` is reserved. It can't take part in a user merge.

## Leadership Requirement

A create operation and a remove operation need the leader of partition `0`. A merge needs three leaderships on one node.

- The survivor partition.
- The source partition.
- Partition `0`. The map change replicates through this partition.

A node that does not lead the survivor and the source throws `RaftException`. A node that leads them but not partition `0` gets `Status = NodeIsNotLeader`.

Different nodes can hold these leaderships. Move them to one node first, unless one node already leads all three. Call this on the node that currently leads the partition.

```csharp
RaftOperationStatus status = await raft.TransferLeadershipAsync(
    partitionId: 3,
    targetEndpoint: "node-b:2070",
    cancellationToken: cancellationToken
);
```

`TransferLeadershipAsync` is hidden from IntelliSense, and [Leadership Control](../operations/leadership-control.md#leadership-transfer) describes it as a test hook. Kommander's own merge tests use it for this step. It can return `Pending` or `TargetNotCaughtUp`. Check the status and confirm the leaders before you merge. The [leader balancer](../operations/leader-balancing.md) can also move a leadership in the meantime.

## Basic Merge Example

```csharp
RaftPartitionLifecycleResult result = await raft.MergePartitionsAsync(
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

The example has three results.

- Partition `2` survives.
- Kommander removes partition `3` and deletes its WAL.
- The final active hash range belongs to partition `2`.

```mermaid
sequenceDiagram
  participant App as Application
  participant N as Node that leads 2, 3, and 0
  participant P0 as System partition 0
  App->>N: MergePartitionsAsync(survivor 2, source 3)
  N->>P0: replicate map, partition 3 Draining
  N->>P0: replicate map, 2 absorbs the range, 3 Removed
  Note over N: drain and stop partition 3, delete its WAL
  N--)App: OnPartitionMapChanged
  N-->>App: RaftPartitionLifecycleResult
```

## What Changes For The Callers

After a merge, callers have four tasks.

1. Refresh the partition map.
2. Stop the route of new work to the removed source partition.
3. Retry each stale write that returns `PartitionMoved`.
4. Rebalance the local workers or the caches that use the partition id as their key.

Your application can cache an assignment from a partition id to a worker. This is the moment to stop the source worker. Move that traffic to the survivor.

## State Transfer Considerations

:::warning A merge deletes the source log and moves no state
Kommander never calls `IRaftStateMachineTransfer` during a merge, even when one is registered. It only changes the partition map and deletes the WAL of the source. If the log of the source is your only copy of a value, that value is gone after the merge.
:::

Your state machine can have per-partition data, for example an index or a cache. The survivor then needs the state of the source partition, and your application must move it.

Do that before you call `MergePartitionsAsync`. Stop new writes to the source first. This means that no write lands after your copy. Then copy the state to the survivor, for example by replicating it as ordinary entries on the survivor partition.

Treat the merge as two events.

- a move of the application state, which your code does
- a change of the partition map, which Kommander does.

## A Safe Merge Workflow

For most applications, the practical sequence has seven steps.

1. Make sure that both partitions have a light load.
2. Stop new writes to the source, and move its application state to the survivor.
3. Make sure that the local node leads both partitions and partition `0`.
4. Call `MergePartitionsAsync`.
5. Refresh the partition routing on all the nodes.
6. Watch the `PartitionMoved` retries until they stop.
7. Make sure that only the survivor is active.

## Good Fit

A merge is a good fit in these conditions.

- Earlier splits left too many mostly idle partitions.
- The cluster has unnecessary leadership overhead.
- You can recombine the adjacent ranges cleanly.
- The application can update its routing and its state ownership after the change.

## Related Reading

- [Elastic Partitions](./elastic-partitions.md)
- [Leadership Control](../operations/leadership-control.md)
- [Partitions And Splitting Internals](../internals/partitions-and-splitting.md)
