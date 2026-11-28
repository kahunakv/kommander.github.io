# Creating A Node

A node is one member of a Kommander cluster. In code, a node is one `RaftManager` instance, and each process in a real cluster usually has one node. This page shows how to build a node and how to start and stop it. At the end, your process can join a cluster and receive committed entries.

You choose each part of the node yourself, for example where it stores the log and how it finds its peers. This means that you can embed Kommander in the host and the infrastructure that your service already uses.

`RaftManager` is the primary implementation of `IRaft`.

```csharp
IRaft raft = new RaftManager(
    configuration,
    discovery,
    walAdapter,
    communication,
    new HybridLogicalClock(),
    logger
);
```

Use a unique `NodeId` when you can. Kommander derives one from `NodeName` if `NodeId` is `0`.

## Core Components

| Component | Purpose |
| --- | --- |
| `RaftConfiguration` | The local node identity and the advertised endpoint. It also has the timings and the I/O settings. |
| `IDiscovery` | Gives the other visible nodes in the cluster. |
| `IWAL` | Persists the Raft log entries in all their states, and the checkpoint entries. |
| `ICommunication` | Sends the Raft protocol messages to the remote nodes. |
| `HybridLogicalClock` | Makes the timestamps for the proposal tickets. |
| Partition executors | Run the state machine of each partition serially. The Raft state then has one owner. |
| `ReadScheduler` / `WalScheduler` | Run the synchronous WAL reads and writes on fair worker queues. The queues are partition-aware. |

Kommander includes RocksDB and SQLite WAL (write-ahead log) adapters, and an in-memory adapter for tests. The in-memory adapter loses its data when the process restarts. The external [Solarium WAL](../operations/solarium-wal.md) is another durable `IWAL` option and is passed to the same `RaftManager` constructor.

## Lifecycle

With a network transport, the node also needs a host that receives messages from its peers. Set that up first, as [Hosting Endpoints](hosting-endpoints.md) shows. [Getting Started](../getting-started.md) has a complete program.

Subscribe to the restore callback and the replication callback. Then call `JoinCluster`.

```csharp
raft.OnLogRestored += RestoreLog;
raft.OnReplicationReceived += ApplyCommittedLog;

using CancellationTokenSource joinTimeout = new(TimeSpan.FromSeconds(30));
await raft.JoinCluster(joinTimeout.Token);
```

`JoinCluster` returns after the system partition commits the partition map and starts the user partitions. It therefore needs a quorum of the system partition's voters. This means that one node of a three-node cluster can't finish it alone. It does not wait for the user partitions to elect leaders. Call `WaitForLeader` before your first write.

`RaftConfiguration.JoinTimeout`, 60 seconds by default, always limits that wait and throws a `TimeoutException`. Your cancellation token can end the wait sooner, but it cannot extend it.

For a routine restart, stop the process. The node remains in the roster and comes back as the same member. If the node is down longer than `DeadMemberEvictionGrace`, 10 minutes by default, the cluster can evict it.

Call `LeaveCluster` only when the node leaves for good. It first tries to commit the removal of the node from the roster. Then it stops the node, even if the removal did not commit.

```csharp
await raft.LeaveCluster(dispose: true);
```

See [Graceful Leave And Decommission](dynamic-cluster-membership.md#graceful-leave-and-decommission).

## Cluster Visibility

These methods return the local view of the cluster.

| Method | Returns |
| --- | --- |
| `GetNodes` | The nodes that the local node can see. |
| `GetLocalEndpoint` | The endpoint of the local node. |
| `GetLocalNodeId` | The ID of the local node. |
| `GetLocalNodeName` | The name of the local node. |

```csharp
IList<RaftNode> visibleNodes = raft.GetNodes();
string endpoint = raft.GetLocalEndpoint();
int nodeId = raft.GetLocalNodeId();
```
