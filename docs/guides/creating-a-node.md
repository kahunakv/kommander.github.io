# Creating A Node

A node is one member of a Kommander cluster. In code, a node is one `RaftManager` instance, and each process in a real cluster usually runs one node. This page shows how to build a node, start it, and stop it. At the end, your process can join a cluster and receive committed entries.

You choose each part of the node yourself: where it stores the log, how it sends messages, and how it finds its peers. You can therefore embed Kommander in the host and the infrastructure that your service already uses.

`RaftManager` is the primary implementation of `IRaft`:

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
| `RaftConfiguration` | The local node identity, the advertised endpoint, the timings, and the I/O settings. |
| `IDiscovery` | Gives the other visible nodes in the cluster. |
| `IWAL` | Persists the proposed, committed, rolled-back, and checkpoint log entries. |
| `ICommunication` | Sends the Raft protocol messages to the remote nodes. |
| `HybridLogicalClock` | Makes the timestamps for the proposal tickets. |
| Partition executors | Run the state machine of each partition serially. The Raft state then has one owner. |
| `ReadScheduler` / `WalScheduler` | Run the synchronous WAL reads and writes on fair worker queues. The queues are partition-aware. |

Kommander includes RocksDB and SQLite WAL (write-ahead log) adapters, and an in-memory adapter that is for tests only and keeps nothing across a restart. The external [Solarium WAL](../operations/solarium-wal.md) is another durable `IWAL` option and is passed to the same `RaftManager` constructor.

## Lifecycle

With a network transport, the node also needs a host that receives messages from its peers. Set that up first, as [Hosting Endpoints](hosting-endpoints.md) shows. [Getting Started](../getting-started.md) has a complete program.

Subscribe to the restore callback and the replication callback. Then call `JoinCluster`:

```csharp
raft.OnLogRestored += RestoreLog;
raft.OnReplicationReceived += ApplyCommittedLog;

using CancellationTokenSource joinTimeout = new(TimeSpan.FromSeconds(30));
await raft.JoinCluster(joinTimeout.Token);
```

`JoinCluster` returns after the system partition commits the partition map and starts the user partitions. It therefore needs a quorum of the system partition's voters, so one node of a three-node cluster cannot finish it alone. It does not wait for the user partitions to elect leaders. Call `WaitForLeader` before your first write.

`RaftConfiguration.JoinTimeout`, 60 seconds by default, always limits that wait and throws a `TimeoutException`. Your cancellation token can end the wait sooner, but it cannot extend it.

For a routine restart, stop the process. The node stays in the roster and comes back as the same member. If the node stays down longer than `DeadMemberEvictionGrace`, 10 minutes by default, the cluster can evict it.

Call `LeaveCluster` only when the node leaves for good. It first tries to commit the removal of the node from the roster, and then stops the node even if the removal did not commit:

```csharp
await raft.LeaveCluster(dispose: true);
```

See [Graceful Leave And Decommission](dynamic-cluster-membership.md#graceful-leave-and-decommission).

## Cluster Visibility

Use `GetNodes`, `GetLocalEndpoint`, `GetLocalNodeId`, and `GetLocalNodeName` to examine the local view:

```csharp
IList<RaftNode> visibleNodes = raft.GetNodes();
string endpoint = raft.GetLocalEndpoint();
int nodeId = raft.GetLocalNodeId();
```
