# Advanced Tutorial: Build A Replicated Key/Value Service

This tutorial examines [Kommander SimpleDB](https://github.com/kahunakv/kommander-simpledb). SimpleDB is a small but complete service with three nodes. It is built with ASP.NET Core and Kommander, with gRPC between the nodes and SQLite for storage.

The Getting Started example is minimal. SimpleDB adds the application concerns around consensus.

- the division of keys across independent Raft groups
- the route from an HTTP request to the correct partition leader
- the replication of typed application commands
- a local materialized view on all nodes
- the restore of that view after a restart
- separate public REST endpoints and internal gRPC endpoints
- a clean shutdown of the cluster.

SimpleDB is not a production database. It shows where Kommander stops and where your application design starts.

## What You Will Build

The service has three routes.

```text
PUT /keys/{key}   Store a string value
GET /keys/{key}   Read a string value
GET /health       Report whether the local Raft node is initialized
```

Three processes take part in eight user partitions. `raft.GetPartitionKey(key)` maps each key to a partition. Each partition elects a separate leader. Therefore, the node that is responsible for one key can be a follower for another key.

```mermaid
flowchart TB
    client(["Client"])
    subgraph node["SimpleDB node"]
        direction TB
        routing["Leader routing by key"]
        raft["Kommander RaftManager"]
        values[("values.db<br/>application materialized state")]
        wal[("raft/<br/>Kommander SQLite WAL")]
        routing --> raft
        routing --> values
        raft --> wal
    end
    peers(["Peer nodes"])
    client -->|"REST :7001 / :7002 / :7003"| routing
    raft <-->|"gRPC :7101 / :7102 / :7103"| peers
```

## Prerequisites

- .NET SDK 10
- `curl`
- a local clone of `kommander-simpledb`

```shell
git clone https://github.com/kahunakv/kommander-simpledb.git
cd kommander-simpledb
```

The project refers to Kommander and to the SQLite provider.

```xml
<ItemGroup>
  <PackageReference Include="Kommander" Version="1.6.5" />
  <PackageReference Include="Microsoft.Data.Sqlite" Version="10.0.12" />
</ItemGroup>
```

Use the versions that are correct for your application when you adapt this design.

## Understand The Two Durable Stores

SimpleDB has two different forms of durable state.

### Kommander WAL

Each node creates a `SqliteWAL` in its `raft` directory. The WAL is the write-ahead log. It stores the Raft proposals and the consensus state, for example the terms and the commit state. Kommander uses it to recover the replicated log after a restart. The sample uses the `SqliteWAL` default, `syncWrites: true`. This means that a write reaches the disk before Kommander counts it as durable.

### Application Database

`KeyValueStore` owns a separate `values.db` file, opened with `PRAGMA synchronous=FULL`. That file contains the latest value of all keys.

```sql
CREATE TABLE IF NOT EXISTS key_values (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
```

This file is a materialized view of the committed commands. It is not the Raft log. The separation of the two responsibilities is important.

- Kommander decides the commands that commit and their order.
- The application decides how those commands become domain state that you can query.

The example uses an idempotent SQLite upsert.

```sql
INSERT INTO key_values(key, value) VALUES ($key, $value)
ON CONFLICT(key) DO UPDATE SET value = excluded.value;
```

Idempotency makes a restore and a repeated application harmless. A production state machine must make each command safe for a replay. It can also detect the duplicates explicitly.

## Configure One Node

Each process has a public HTTP port and a separate Raft gRPC port. The gRPC endpoint is the address that Kommander advertises to its peers.

```csharp
RaftConfiguration configuration = new()
{
    NodeName = $"simpledb-{options.NodeId}",
    NodeId = options.NodeId,
    Host = options.Host,
    Port = options.GrpcPort,
    InitialPartitions = options.Partitions,

    // This sample runs cleartext HTTP/2 only on loopback.
    GrpcScheme = "http://",
    TransportSecurity = new() { RequireTls = false },

    // Short timings make local failover demonstrations quicker.
    HeartbeatInterval = TimeSpan.FromMilliseconds(100),
    VotingTimeout = TimeSpan.FromMilliseconds(500),
    StartElectionTimeout = 300,
    EndElectionTimeout = 700,
    EnableQuiescence = false
};
```

This excerpt omits `HttpScheme` and a few timer settings. See `src/SimpleDb/Program.cs` for the full list. The short election values and the disabled quiescence are development choices. They are not general production recommendations. Production timings must allow for real conditions, for example the network latency and the storage stalls. They must also match the SWIM timings. SWIM is the failure detector of Kommander.

Construct `RaftManager` with the adapters of the sample.

```csharp
IRaft raft = new RaftManager(
    configuration,
    new StaticDiscovery([
        .. options.Peers.Select(endpoint => new RaftNode(endpoint))
    ]),
    new SqliteWAL(walDirectory, "v1", logger),
    new GrpcCommunication(),
    new HybridLogicalClock(),
    logger
);
```

Static discovery gives the initial contact points. It does not replace the committed membership roster of dynamic membership.

## Host REST And gRPC Separately

Kestrel listens for HTTP/1 requests on the public API port. It listens for HTTP/2 requests on the Raft port.

```csharp
builder.WebHost.ConfigureKestrel(kestrel =>
{
    kestrel.Listen(IPAddress.Parse(options.Host), options.HttpPort,
        listen => listen.Protocols = HttpProtocols.Http1);

    kestrel.Listen(IPAddress.Parse(options.Host), options.GrpcPort,
        listen => listen.Protocols = HttpProtocols.Http2);
});
```

Register the gRPC endpoints of Kommander. Then map them.

```csharp
builder.Services.AddKommanderGrpc();

WebApplication app = builder.Build();
app.MapGrpcRaftRoutes();
```

The REST API belongs to SimpleDB. The gRPC routes belong to the node-to-node protocol of Kommander.

## Define A Replicated Command

The application models a write as a deterministic command.

```csharp
public sealed record PutCommand(string Key, string Value);
```

It assigns a stable log type for the application.

```csharp
public const string PutLogType = "simpledb.put";
```

The type lets one callback of the state machine identify the commands. This is useful when the application adds more operations later.

Do not put a nondeterministic decision in the apply callback. A command can need a value such as an identifier or a timestamp. Select that value before the replication. Then include it in the payload. All nodes must derive the same state from the same committed bytes.

## Register The State Machine Before The Join

`ClusterService` subscribes to the live follower commits and to the startup restore. It does this before the call to `JoinCluster`.

```csharp
public ClusterService(IRaft raft, KeyValueStore store)
{
    this.raft = raft;
    this.store = store;

    raft.OnReplicationReceived += Apply;
    raft.OnLogRestored += Apply;
}
```

Both paths use the same handler.

```csharp
private Task<bool> Apply(int partitionId, RaftLog log)
{
    if (log.LogType != PutLogType || log.LogData is null)
        return Task.FromResult(true);

    PutCommand? command = JsonSerializer.Deserialize<PutCommand>(log.LogData);
    if (command is null)
        return Task.FromResult(false);

    store.Put(command.Key, command.Value);
    return Task.FromResult(true);
}
```

This gives one state transition for a restored command and for a newly replicated command.

A return value of `false` does not pause the partition. Kommander raises `OnReplicationError` and moves past the entry. It doesn't retry the entry. This means that this node's view doesn't contain that command. SimpleDB does not handle this event. A production state machine must subscribe to `OnReplicationError` and repair the node, for example with [`RequestReseedAsync`](./log-backfill-and-catch-up.md#application-requested-reseed).

Keep the callbacks deterministic and sufficiently fast. Slow database work or network work delays the partition executor. Use a separate idempotent worker for an external side effect such as an email or a payment. That worker must run after the system records the committed decision.

## Join And Leave With The Host Lifecycle

The background service joins the cluster at the start of ASP.NET Core.

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    await raft.JoinCluster(stoppingToken);
    await Task.Delay(Timeout.InfiniteTimeSpan, stoppingToken);
}
```

At shutdown, it leaves cleanly.

```csharp
public override async Task StopAsync(CancellationToken cancellationToken)
{
    if (raft.Joined)
        await raft.LeaveCluster(cancellationToken: cancellationToken);

    await base.StopAsync(cancellationToken);
}
```

The API examines `raft.IsInitialized`. It returns `503` until the partitions restore and initialize.

## Route A Key To Its Partition

Each request calculates the partition from the same stable key.

```csharp
int partition = raft.GetPartitionKey(key);
```

Be careful when you change the key normalization. Two callers can hash different forms of the same logical key. The related commands then go to different partitions. They also lose their expected order.

Partition `0` is reserved for the system state of Kommander. `GetPartitionKey` returns a user partition from the replicated partition map.

## Redirect A Request To The Leader

A write must go to the partition leader. The example also sends the reads to that leader. A client then does not read the local view of an arbitrary follower.

```csharp
if (await raft.AmILeaderQuick(partition))
    return null;

string leader = await raft.WaitForLeader(partition, timeout.Token);

if (!options.RestEndpoints.TryGetValue(leader, out string? restBase))
    return Results.Json(
        new { error = $"No REST endpoint is configured for leader {leader}." },
        statusCode: StatusCodes.Status503ServiceUnavailable
    );

string location = $"{restBase.TrimEnd('/')}/keys/{Uri.EscapeDataString(key)}";
return Results.Redirect(location, permanent: false, preserveMethod: true);
```

Kommander identifies a leader by its advertised Raft endpoint, such as `127.0.0.1:7102`. Therefore, SimpleDB has an application map. The map gives the public REST base URL of each Raft endpoint.

The redirect is an HTTP `307 Temporary Redirect`. The preserved method is important. A normal `302` can change a redirected `PUT` into a `GET` in some clients.

The API returns `503` if no leader appears in three seconds. That behavior is correct during an election or a loss of quorum. The client must retry later. The service must not report a write as successful.

## Replicate A PUT

The request reaches the partition leader. Serialize the complete command. Then replicate it.

```csharp
byte[] payload = JsonSerializer.SerializeToUtf8Bytes(
    new PutCommand(key, body.Value)
);

RaftReplicationResult result = await raft.ReplicateLogs(
    partition,
    ClusterService.PutLogType,
    payload,
    cancellationToken: cancellationToken
);

if (!result.Success)
{
    return Results.Json(
        new { error = $"Replication failed: {result.Status}" },
        statusCode: StatusCodes.Status503ServiceUnavailable
    );
}

store.Put(key, body.Value);
```

`ReplicateLogs` returns success after the proposal reaches quorum and commits. Each follower receives the committed entry through `OnReplicationReceived`. The leader that proposes the command applies it explicitly after the success. That is the reason for the final `store.Put` in this example.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Any SimpleDB node
    participant L as Partition leader
    participant F as Followers
    C->>N: PUT /keys/name
    Note over N: GetPartitionKey, then AmILeaderQuick
    N-->>C: 307 to the leader REST endpoint
    C->>L: PUT /keys/name
    Note over L: ReplicateLogs with "simpledb.put"
    L->>F: Append entry
    F-->>L: Acknowledge
    Note over L: Quorum commit
    L-)F: Commit
    Note over F: OnReplicationReceived, then store.Put
    Note over L: store.Put after Success
    L-->>C: 200 OK
    Note over N,L: No leader within three seconds returns 503
```

Do not update the application database before `ReplicateLogs` is successful. That update shows state that the cluster did not commit. The cluster can also reject that state later.

## Serve A GET

The request goes to the partition leader first. The read then uses the local materialized view.

```csharp
string? value = store.Get(key);

return value is null
    ? Results.NotFound()
    : Results.Ok(new { key, value, partition });
```

This is a practical read through the leader, but it is not linearizable. A linearizable read returns the latest committed value, as if the cluster held one copy of the data. SimpleDB has two gaps.

- `AmILeaderQuick` returns what the node believes. A leader cut off from the other nodes can believe that it leads, and it serves an old value until it steps down.
- There is a small interval between the quorum commit and the explicit `store.Put` of the leader. A concurrent read in that interval can see the previous value.

Kommander closes the first gap. Call `ConfirmLeadershipAsync` before the read. It confirms leadership with a quorum of replicas and waits for the local node to apply what is committed.

```csharp
if (!await raft.ConfirmLeadershipAsync(partition, cancellationToken))
    return Results.Json(new { error = "Leadership is not confirmed." }, statusCode: 503);
```

The second gap belongs to the application. Kommander does not see the leader's `store.Put`. That call is in your code, after `ReplicateLogs` returns. The sample does not close either gap.

## Consistent Results From Any Entry Point

A client can start a request at any SimpleDB REST endpoint. The contacted node calculates the partition of the key. It then serves the request as the leader of that partition, or it redirects the client to the current leader.

The client must follow the `307` redirect. It then doesn't read from an arbitrary follower on purpose. Therefore, all entry points converge on the node that believes it leads that key. A node that finds no leader within three seconds returns `503`. A node that believes it leads answers from its local view. This means that an isolated old leader can return `200` with a stale value until it steps down. See [Serve A GET](#serve-a-get).

<ArchDiagram
  group="Partition that owns the key"
  sources={[
    {label: 'GET node 1', icon: 'user'},
    {label: 'GET node 2', icon: 'user'},
    {label: 'GET node 3', icon: 'user'},
  ]}
  hub={{label: 'Current leader', icon: 'server'}}
  targets={[
    {label: 'Committed local view', sub: 'values.db on the leader', icon: 'database'},
  ]}
  title="A GET sent to any of the three nodes reaches the current leader of the key's partition. The leader serves the committed local view from its values.db."
/>

This choice about consistency is important. A simple eventual replicator can accept writes on several nodes independently. It then reconciles them later. During that interval, two endpoints can return different answers. The application must then define the conflict resolution. Kommander makes the opposite tradeoff. In a partition, the writes go through one leader in order. The leader commits through a quorum before it returns success. If there is no quorum, the write fails, and the history doesn't diverge. Reads get the same protection only through `ConfirmLeadershipAsync`.

## Run The Three-Node Cluster

The repository includes a script. The script publishes one time and starts three processes.

```shell
./scripts/run-cluster.sh
```

| Node | REST API | Raft gRPC |
| --- | --- | --- |
| 1 | `http://127.0.0.1:7001` | `127.0.0.1:7101` |
| 2 | `http://127.0.0.1:7002` | `127.0.0.1:7102` |
| 3 | `http://127.0.0.1:7003` | `127.0.0.1:7103` |

Write through any node. Let `curl` follow the leader redirect.

```shell
curl -L -X PUT http://127.0.0.1:7001/keys/name \
  -H 'Content-Type: application/json' \
  -d '{"value":"Ada"}'
```

Read through another node.

```shell
curl -L http://127.0.0.1:7002/keys/name
```

Try several keys. Examine the `partition` field in the result. Different keys can go to different partitions and different leaders.

The data persists in `/tmp/simpledb-cluster` by default. Set `SIMPLEDB_DATA_DIR` for another location. Remove that directory only when you want a clean cluster.

## Grow It Into A Small Distributed Store

This pattern is a useful base for a small dataset that is sensitive to correctness. Examples are application configuration and scheduler assignments.

SQLite gives the local view that you can query. Kommander gives the ordered replication and the failover. Together they make a simple distributed state service. The application controls the schema and the API.

Kommander can add a node through dynamic membership. A new node joins as a non-voting learner. It catches up. The cluster promotes it to a voter only after its lag is within the configured threshold for a stable window. This prevents an empty node in the quorum count before it has the replicated history.

The SimpleDB sample is fixed at three nodes. `NodeOptions.Validate` expects three REST maps. `run-cluster.sh` starts exactly three processes. Do these steps to expand it.

1. Replace the fixed validation and the endpoint map with the configuration of the full deployed roster.
2. Give the nodes unique IDs and separate data directories. The gRPC endpoints and the REST endpoints must also be unique.
3. Use the dynamic membership join flow of Kommander. Do not treat static discovery as the authoritative membership.
4. Make sure that the new node can rebuild `values.db` from the retained logs or from an application snapshot.
5. Update the clients or the service discovery. Any healthy REST endpoint can then be the entry point.

More voters improve the failure tolerance only while the quorum is available. More voters also increase the replication work. They can increase the commit latency. Prefer an odd number of voters. Select that number from your failure budget. Plan the quorum before you add a replica.

This example uses the default behavior of full replication. Therefore, the materialized key/value state is on all nodes. With the replica placement of Kommander enabled, a user partition can use a fixed replication factor, such as RF 3. The partition is then on three voters, and the other voters don't host it. A client can then route to the replicas from `GetPartitionReplicas`. Your application owns the SQLite schema and the query API. It also owns the snapshots and the transfer of state after a change of the partition layout.

## Test Failure And Recovery

Use these exercises to understand the behavior after the normal path.

### Stop A Node That Is Not The Leader

Find the node that serves a key. Then stop a different node. Two voters of three stay available. The leader must continue to commit writes.

### Stop The Leader

Stop the process that serves a key. The requests can return `503` for a short time. That partition elects another leader. A retry through a node that survives must redirect to the new leader and continue.

Each partition elects a leader independently. The loss of one process can cause a change of leader for several partitions. Other partitions already had a leader in another place.

### Restart A Node

Restart a stopped node with the same ID and ports. It must also use the same data directory. Kommander restores its WAL. It then calls `OnLogRestored` for the retained committed application entries. The idempotent upsert reconciles those entries with `values.db`. Normal replication or backfill then catches up on the later commits. Backfill is the transfer of missing committed log entries from the leader.

### Lose The Quorum

Stop two nodes. The remaining process cannot commit a new write safely. This means that a `PUT` returns a replication failure or a leader-unavailable response. A `GET` depends on what the node believes. While it believes that it leads the partition, it answers `200` from its local SQLite file, and that value can be old. After it steps down, leader routing returns `503` while no leader exists. `ConfirmLeadershipAsync` makes the `GET` fail during the first window too.

## Recovery Boundaries

The example persists `values.db`. Therefore, a replay of the retained commands is an idempotent reconciliation path. The example does not implement application snapshots or state transfer.

That limit is important for compaction and for elastic partitions.

- Compaction removes old Raft entries. A deletion of `values.db` after that can leave too little retained history for a rebuild from the start.
- A split changes the routes. The application rows can also need a move to the state of the new partition.
- A new learner that cannot catch up from the retained logs needs support for snapshot installation.

Define a durable snapshot format before you enable aggressive compaction or partition splits. Also implement the relevant checkpoint behavior and state-transfer behavior.

## Production Hardening

Treat SimpleDB as an architectural example. A production service needs more work in these areas.

- TLS and node authentication in place of cleartext loopback gRPC
- advertised endpoints that are reachable from outside, and a durable map from a REST endpoint to a Raft endpoint
- production values for the timeouts, for example for elections and heartbeats
- request authentication and authorization at the application API
- limits on the payload size, and input validation
- idempotency keys and retry behavior for an ambiguous client timeout
- explicit requirements for the read consistency
- checkpoints and snapshots
- compaction and disaster recovery
- state transfer before an elastic split or merge
- admission-control responses such as `ProposalQueueFull`
- metrics and logs
- health checks and alerts
- behavior for a rolling upgrade and a schema migration.

## Next Extensions

After the basic cluster works, these exercises are useful.

1. Add a `simpledb.delete` command. Keep the apply handler deterministic.
2. Return `ProposalQueueFull` as the HTTP status `429` with retry guidance.
3. Enable the transport authentication and TLS.
4. Emit checkpoints. Measure the replay time at restart.
5. Add a snapshot format for a rebuild of `values.db`.
6. Implement state transfer. Split a hot key range.
7. Publish the partition load signals. Enable automatic leader balancing.
8. Add integration tests that stop a leader. Verify that the committed values survive.

## Related Documentation

- [Getting Started](../getting-started.md)
- [Replicating Logs](./replicating-logs.md)
- [Hosting Endpoints](./hosting-endpoints.md)
- [Security And Authentication](./security-and-authentication.md)
- [Checkpointing And Recovery](./checkpointing-and-recovery.md)
- [Elastic Partitions](./elastic-partitions.md)
- [Backpressure And Admission Control](../internals/backpressure-and-admission-control.md)
- [Metrics And Diagnostics](../internals/metrics-and-diagnostics.md)
