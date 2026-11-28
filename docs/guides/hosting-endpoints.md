# Hosting Endpoints

Raft nodes send messages to each other all the time, for example heartbeats and log entries. With a network transport, each node receives these messages through endpoints in the ASP.NET Core host of its process. Kommander supplies the route map. Your host must expose it.

If a node does not map the routes, the other nodes cannot reach it. The node then receives no Raft messages at all.

```mermaid
flowchart LR
    subgraph A["Node A process"]
        direction TB
        RA["RaftManager"] --> CA["GrpcCommunication or RestCommunication"]
    end
    subgraph B["Node B ASP.NET Core host"]
        direction TB
        RB["MapGrpcRaftRoutes or MapRestRaftRoutes"] --> MB["RaftManager"]
    end
    CA -->|"Votes, heartbeats, log entries"| RB
```

Choose one transport and use it on all nodes. Map its routes in each process, as this page shows. For tests that run all the nodes in one process, use the in-memory transport. It needs no routes.

The routes find the node through dependency injection. Register the node as `IRaft`, and start `JoinCluster` from the host.

```csharp
builder.Services.AddSingleton<IRaft>(services =>
{
    ILogger<IRaft> logger = services.GetRequiredService<ILogger<IRaft>>();

    return new RaftManager(
        configuration,
        new StaticDiscovery(peers),
        new RocksDbWAL(path: "./data", revision: "node-1", logger),
        new GrpcCommunication(),
        new HybridLogicalClock(),
        logger
    );
});
builder.Services.AddHostedService<RaftNodeService>();
```

```csharp
public sealed class RaftNodeService(IRaft raft) : BackgroundService
{
    protected override Task ExecuteAsync(CancellationToken stoppingToken) =>
        raft.JoinCluster(stoppingToken);
}
```

:::warning Authenticate your nodes
`NodeAuthenticationMode` defaults to `Disabled`. Anything that can reach these routes can then send Raft messages, for example log entries or membership changes. Outside a loopback demo, configure `SharedSecret` or `MutualTls`. See [Security And Authentication](security-and-authentication.md).
:::

## gRPC

```csharp
using Kommander.Communication.Grpc;

builder.Services.AddKommanderGrpc();

WebApplication app = builder.Build();
app.MapGrpcRaftRoutes();
app.Run();
```

Use both helpers. `AddKommanderGrpc()` configures the server and applies `GrpcMaxMessageBytes` when the registered `IRaft` is available. `MapGrpcRaftRoutes()` maps the service and verifies its receive limit before the endpoint is built. If a host uses only `AddGrpc()`, route mapping raises the Raft service limit when possible and logs a warning. If custom service wiring leaves the effective limit below `GrpcMaxMessageBytes`, Kommander logs an error; full batch frames can otherwise fail with gRPC `ResourceExhausted` and force replication streams to reconnect.

Use `GrpcCommunication` on the `RaftManager`.

```csharp
ICommunication communication = new GrpcCommunication();
```

`GrpcScheme` defaults to `https://`. This means that each node must serve TLS on the port that it advertises. Give Kestrel a certificate on that port.

For a local demo with cleartext gRPC, set `GrpcScheme = "http://"` and give the port an HTTP/2-only endpoint. If there is no TLS, Kestrel's default endpoint speaks only HTTP/1.1, and gRPC then fails to connect.

```csharp
builder.WebHost.ConfigureKestrel(kestrel =>
    kestrel.ListenLocalhost(port, listen => listen.Protocols = HttpProtocols.Http2));
```

## REST/JSON

```csharp
using Kommander.Communication.Rest;

WebApplication app = builder.Build();
app.MapRestRaftRoutes();
app.Run();
```

Use `RestCommunication` on the `RaftManager`.

```csharp
ICommunication communication = new RestCommunication();
```

For REST, set `HttpScheme` and `HttpTimeout` on `RaftConfiguration`. `HttpVersion` is also available. `HttpScheme` defaults to `https://`. While `TransportSecurity.RequireTls` is `true`, its default, the `RaftManager` constructor throws a `RaftException` for an `http://` scheme. `RequireTls` is a safety option. Turn it off only for a local demo. With it off, Raft traffic can travel in cleartext. For the transport authentication and the TLS settings, see [Security And Authentication](security-and-authentication.md).

`MapRestRaftRoutes` maps these protocol endpoints. A proxy or an allowlist in front of a node must pass all of them.

| Method | Route |
| --- | --- |
| `POST` | `/v1/raft/handshake` |
| `POST` | `/v1/raft/request-vote` |
| `POST` | `/v1/raft/vote` |
| `POST` | `/v1/raft/append-logs` |
| `POST` | `/v1/raft/append-logs-batch` |
| `POST` | `/v1/raft/complete-append-logs` |
| `POST` | `/v1/raft/complete-append-logs-batch` |
| `POST` | `/v1/raft/batch-requests` |
| `GET` | `/v1/raft/get-leader/{partitionId}` |
| `POST` | `/v1/raft/leave` |
| `POST` | `/v1/raft/set-member-role` |
| `POST` | `/v1/raft/get-follower-lag` |
| `POST` | `/v1/raft/install-snapshot` |
| `POST` | `/v1/raft/gossip` |
| `POST` | `/v1/raft/ping` |
| `POST` | `/v1/raft/ping-req` |

## In-Memory

`InMemoryCommunication` is for tests and in-process simulations. It does not need a route map from ASP.NET Core.
