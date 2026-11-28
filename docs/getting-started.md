---
sidebar_position: 2
---

# Getting Started

This page takes you from an empty project to three local nodes that form a cluster and replicate one command. At the end, you know the parts that a Kommander node needs, and where your own code connects to them. Use it to check your setup. Then continue to the guides to design a real service.

:::tip Complete application tutorial
For a full service, read [Advanced Tutorial: Build A Replicated Key/Value Service](guides/advanced-replicated-simpledb.md). It adds the parts that a real service needs, for example partition routing and recovery after failures.
:::

Create an ASP.NET Core project and install Kommander from NuGet. Kommander targets .NET 8 and .NET 10.

```shell
dotnet new web -n KommanderDemo
cd KommanderDemo
dotnet add package Kommander
```

You can also install the package with the NuGet Package Manager Console.

```powershell
Install-Package Kommander
```

## Minimal Node

This example puts one node in each process. Peers call a node over the network. This means that each process also hosts a small ASP.NET Core server.

This sample does not build a database by itself. It shows the minimum pieces needed to join a Raft cluster and replicate one application command. The command is just bytes plus a string `type`; your service decides how to decode and apply it.

The code below uses these parts, and each one has a single role.

- `RaftConfiguration` names this node and tells other nodes how to reach it.
- `StaticDiscovery` lists the peer nodes in the cluster.
- `RocksDbWAL` stores Raft log entries durably.
- `GrpcCommunication` sends Raft messages to other nodes.
- `MapGrpcRaftRoutes` receives Raft messages from other nodes.
- `OnReplicationReceived` is where your application applies committed entries.
- `OnLogRestored` redelivers committed entries after a restart.

```mermaid
flowchart LR
    Config["RaftConfiguration"] --> RM["RaftManager"]:::leader
    Host["ASP.NET Core host"] -->|"receive Raft messages"| RM
    RM -->|"find peers"| Disc["StaticDiscovery"]
    RM -->|"store log entries"| WAL[("RocksDbWAL")]
    RM -->|"send Raft messages"| Comm["GrpcCommunication"]
    RM -->|"committed entries"| CB["OnReplicationReceived"]
    RM -->|"entries after a restart"| Restore["OnLogRestored"]
    CB --> State[("Your state machine")]
    Restore --> State
```

Replace the contents of `Program.cs` with this code.

```csharp
using System.Text;
using Kommander;
using Kommander.Communication.Grpc;
using Kommander.Data;
using Kommander.Discovery;
using Kommander.Time;
using Kommander.WAL;
using Microsoft.AspNetCore.Server.Kestrel.Core;

// Run as: dotnet run -- <node id> <port> <peer endpoint> <peer endpoint>
int nodeId = int.Parse(args[0]);
int port = int.Parse(args[1]);

ILoggerFactory loggerFactory = LoggerFactory.Create(builder =>
    builder.AddConsole().SetMinimumLevel(LogLevel.Warning));
ILogger<IRaft> logger = loggerFactory.CreateLogger<IRaft>();

// Every node needs a stable identity and an advertised endpoint.
// Partition 0 is reserved for Kommander internals. Application data uses
// partitions greater than 0, starting with partition 1.
RaftConfiguration configuration = new()
{
    NodeName = $"node-{nodeId}",
    NodeId = nodeId,
    Host = "localhost",
    Port = port,
    InitialPartitions = 8,
    // The default is https://. Cleartext suits this local demo only.
    GrpcScheme = "http://"
};

IRaft raft = new RaftManager(
    configuration,
    // StaticDiscovery is the simplest cluster membership option: list the peers
    // this node should contact. Do not include the local node in this list.
    new StaticDiscovery([.. args[2..].Select(endpoint => new RaftNode(endpoint))]),
    // The WAL stores Raft log entries before they are applied to your state
    // machine, so proposed and committed work can be restored after a restart.
    new RocksDbWAL(path: "./data", revision: $"node-{nodeId}", logger),
    // The communication adapter must match the endpoints exposed by your host.
    new GrpcCommunication(),
    // Proposal tickets use hybrid logical clock timestamps for causal ordering.
    new HybridLogicalClock(),
    logger
);

// This is where your application applies committed replicated entries.
// In a real service, decode log.LogData and update your own state machine.
raft.OnReplicationReceived += (partitionId, log) =>
{
    string payload = Encoding.UTF8.GetString(log.LogData ?? []);
    Console.WriteLine($"Applied {partitionId}: {log.Id} {log.LogType} {payload}");
    return Task.FromResult(true);
};

// After a restart, Kommander redelivers committed entries that follow the
// last checkpoint here. Rebuild state from them the same way.
raft.OnLogRestored += (partitionId, log) =>
{
    Console.WriteLine($"Restored {partitionId}: {log.Id} {log.LogType}");
    return Task.FromResult(true);
};

// Peers reach this node through these routes, so the host must be listening
// before the join starts. gRPC without TLS needs an HTTP/2-only endpoint.
WebApplicationBuilder builder = WebApplication.CreateBuilder();
builder.Logging.SetMinimumLevel(LogLevel.Warning);
builder.WebHost.ConfigureKestrel(kestrel =>
    kestrel.ListenLocalhost(port, listen => listen.Protocols = HttpProtocols.Http2));
builder.Services.Configure<HostOptions>(options =>
    options.ShutdownTimeout = TimeSpan.FromSeconds(5));
builder.Services.AddSingleton<IRaft>(raft);
builder.Services.AddKommanderGrpc();

WebApplication app = builder.Build();
app.MapGrpcRaftRoutes();
await app.StartAsync();

// Join starts discovery, restores WAL state, and waits until the system
// partition has committed the partition map and started the user partitions.
await raft.JoinCluster();

// Join does not wait for an election. Wait for partition 1 to have a leader.
using CancellationTokenSource timeout = new(TimeSpan.FromSeconds(30));
string leader = await raft.WaitForLeader(1, timeout.Token);

// Only the leader for a partition can accept new proposals for that partition.
if (await raft.AmILeader(1, timeout.Token))
{
    // ReplicateLogs writes the payload to the leader WAL, sends it to followers,
    // and auto-commits after quorum because autoCommit defaults to true.
    RaftReplicationResult result = await raft.ReplicateLogs(
        1,
        "Greeting",
        Encoding.UTF8.GetBytes("Hello from Kommander"),
        cancellationToken: timeout.Token
    );

    Console.WriteLine(result.Success
        ? $"Committed log #{result.LogIndex}"
        : $"Replication failed: {result.Status}");
}
else
{
    Console.WriteLine($"Partition 1 is led by {leader}");
}

// Keep serving peers until Ctrl+C. The process stops without calling
// LeaveCluster, so this node stays in the cluster roster.
await app.WaitForShutdownAsync();
```

:::warning Local demo only
This sample sends Raft traffic in cleartext and does not authenticate peers. For this reason, it binds to loopback only. Anything that can reach an unauthenticated node can forge log entries and votes. Before you leave one machine, follow [Security And Authentication](guides/security-and-authentication.md) and keep the default `GrpcScheme` of `https://`.
:::

## Run Three Nodes

A majority of the nodes must be up before the cluster can elect a leader. This means that one node alone can't finish `JoinCluster`. Start each node in a separate terminal within 60 seconds.

```shell
dotnet run -- 1 8001 localhost:8002 localhost:8003
```

```shell
dotnet run -- 2 8002 localhost:8001 localhost:8003
```

```shell
dotnet run -- 3 8003 localhost:8001 localhost:8002
```

Until the peers are up, each node logs `JoinCluster: waiting for initialization` and connection errors. Once the cluster forms, the node that leads partition `1` prints two lines.

```text
Committed log #1
Applied 1: 1 Greeting Hello from Kommander
```

The two other nodes print the leader that they found, and they apply the same entry.

```text
Partition 1 is led by localhost:8001
Applied 1: 1 Greeting Hello from Kommander
```

The diagram shows the calls on the node that leads partition `1`.

```mermaid
sequenceDiagram
    participant App as Your code
    participant R as RaftManager (leader)
    participant W as RocksDbWAL
    participant F as Followers
    App->>R: JoinCluster
    Note over R: Restore WAL, start partitions. No election is awaited
    App->>R: WaitForLeader(1)
    R-->>App: Leader endpoint
    App->>R: AmILeader(1)
    R-->>App: true
    App->>R: ReplicateLogs(1, "Greeting", data)
    R->>W: Write proposed entry
    R->>F: Replicate entry
    F-->>R: Stored (quorum reached)
    Note over R: autoCommit is true, so the entry commits
    par
        R-->>App: RaftReplicationResult
    and
        R-)App: OnReplicationReceived(1, log)
    and
        R-)F: Commit, followers apply the entry
    end
```

A node that does not lead partition `1` doesn't replicate the command. In a real service, route the client request to the endpoint that `WaitForLeader` returns, or let clients retry against another node. `AmILeader` returns what this node believes. This means that a former leader can answer `true` for a short time. However, it can't commit a write. A write needs a quorum. See [Leadership](guides/replicating-logs.md#leadership) for reads.

`JoinCluster` waits for the system partition to commit the partition map and to start the user partitions. `RaftConfiguration.JoinTimeout`, 60 seconds by default, always limits that wait and throws a `TimeoutException`. A cancellation token that you pass can end the wait sooner.

## Stop A Node

Press Ctrl+C. The sample stops, and the cluster roster doesn't change. This means that the node remains a member, and the cluster counts it toward the quorum. Start it again with the same command, and `OnLogRestored` redelivers the committed entries that follow the last checkpoint. If a node is down longer than `DeadMemberEvictionGrace`, 10 minutes by default, the cluster can evict it.

`LeaveCluster` tries to remove the node from the cluster roster. Don't use it for a routine restart.

```csharp
await raft.LeaveCluster(dispose: true);
```

It first tries to commit the removal of this node from the roster. Then it stops the background work of the node, for example its timers and partition executors. It stops the node even if the removal did not commit. Call it when the node leaves the cluster for good. See [Graceful Leave And Decommission](guides/dynamic-cluster-membership.md#graceful-leave-and-decommission).

## Next Steps

- Create and configure a node in [Creating A Node](guides/creating-a-node.md).
- Replicate proposals in [Replicating Logs](guides/replicating-logs.md).
- Expose transport routes in [Hosting Endpoints](guides/hosting-endpoints.md).
- Build a complete three-node service in [Advanced Tutorial: Replicated SimpleDB](guides/advanced-replicated-simpledb.md).
