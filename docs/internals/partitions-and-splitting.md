# Partitions And Splitting

Partitions divide the keyspace into independent Raft groups. This page explains how Kommander maps a key to a partition, and how all nodes get the same partition map.

Read this page when you want to know why a key goes to a given partition, or when you debug routing after a split. Routing is automatic: `GetPartitionKey` and `GetPrefixPartitionKey` find the partition for you.

To change the partition layout, for example with a split or a merge, read [Elastic Partitions](../guides/elastic-partitions.md) and [Splitting A Hot Partition](../guides/splitting-a-hot-partition.md). This page explains only what happens in a split.

Partition `0` is reserved for system configuration. User partitions start at `1`.

## Partition Ranges

The system coordinator stores partition ranges as replicated system configuration. A range maps a slice of the hash space to a partition id.

When user partitions are initialized, `RaftSystemCoordinator` divides the positive `int` hash space across `InitialPartitions` ranges. It starts with partition id `1`.

Application routing uses two helpers.

- `GetPartitionKey`, which hashes the prefix before the last `/`.
- `GetPrefixPartitionKey`, which hashes the complete provided string.

`RaftManager` then finds the partition whose range contains the hash value.

## Why Ranges Are Replicated

All nodes must agree on which partition owns which hash range. That map is replicated through the system partition so all nodes start and update user partitions from the same configuration.

## Splitting A Partition

`IRaft.SplitPartitionAsync` sends a split request to the system coordinator. The older `RaftManager.SplitPartition(partitionId)` method is only a wrapper on `RaftManager`. It calls `SplitPartitionAsync`.

The call throws a `RaftException` in three conditions.

- The node is not initialized.
- The source partition is `0`.
- The local node is not the leader of the source partition.

Other failures do not throw. The call returns a `RaftPartitionLifecycleResult` with `Success = false` and a `Status`. Always check the result. `PartitionLimitReached` means the partition count limit refused the split. `Errored` covers a source that is already splitting or not active, a target id that exists or was used before, and a boundary outside the source range.

A `RaftSplitPlan` can set three options.

- `TargetPartitionId`: the id of the new partition. If you leave it at `0`, the coordinator uses one past the highest id ever handed out. This means that the id of a removed partition is never reused. An explicit id that was already handed out is refused.
- `HashBoundary`: the first hash value of the new partition. If you leave it empty, the coordinator uses the midpoint of the source range.
- `TargetRoutingMode`: `HashRange` (the default) or `Unrouted`. An `Unrouted` partition takes no part in key-based routing. For this reason, it ignores `HashBoundary`.

A split has three steps.

1. **Phase 1.** The coordinator shrinks the source range so that it ends below the boundary. It also increments the generation of the source partition. This means that a write that carries the old generation is rejected. See [Generation Fence And PartitionMoved](../guides/elastic-partitions.md#generation-fence-and-partitionmoved). It creates the new partition for the hash values from the boundary to the end of the old source range. It marks both partitions as `Splitting`, and replicates the new map through the system partition.
2. **State transfer.** If an `IRaftStateMachineTransfer` is registered, the coordinator exports the moved range from the source partition and imports it into the new partition on this node. It then replicates a checkpoint into the new partition. The checkpoint carries no application state, and the other replicas of the new partition don't receive the imported data. This step is an optimization. If it fails, the split continues.
3. **Phase 2.** The coordinator marks both partitions as `Active`. `SplitPartitionAsync` always starts Phase 2 automatically after Phase 1.

```mermaid
sequenceDiagram
    participant C as Caller (source leader)
    participant SC as RaftSystemCoordinator
    participant P0 as Partition 0
    participant X as IRaftStateMachineTransfer
    participant N as New partition

    C->>SC: SplitPartitionAsync(source)
    Note over SC: Phase 1: shrink source range, raise its generation, add new range, both Splitting
    SC->>P0: replicate new map
    P0-->>SC: committed
    SC->>N: start partitions from the map
    opt transfer registered
        SC->>X: ExportRange (source)
        X-->>SC: range snapshot
        SC->>X: ImportRange (new partition)
        SC->>N: replicate checkpoint
    end
    Note over SC: Phase 2: both Active
    SC->>P0: replicate map
    P0-->>SC: committed
    SC-->>C: RaftPartitionLifecycleResult
```

```mermaid
flowchart LR
    subgraph before["Before the split"]
        S["Source: start to end"]
    end
    subgraph after["After Phase 1"]
        direction TB
        S1["Source: start to boundary - 1"] ~~~ T1["New partition: boundary to end"]
    end
    before --> after
```

Each node starts or updates its local partitions from the replicated map.

## Current Scope

A split changes the routing map and starts the new partition. A registered `IRaftStateMachineTransfer` exports and imports the moved range once, on the coordinator node. A failed transfer does not fail the split. `RaftPartitionLifecycleResult.StateTransfer` contains the outcome. The other replicas of the new partition do not receive that data. Your application must get the state of the moved range to those replicas. See [State Transfer During A Split](../guides/elastic-partitions.md#state-transfer-during-a-split).

If your state machine has derived indexes or external projections, design them so you can rebuild or move them when the range map changes.
