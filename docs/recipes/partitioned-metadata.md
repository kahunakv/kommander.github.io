# Partitioned Metadata

Use Kommander to build metadata services where each key, for example a tenant ID, routes to a Raft partition.

In this recipe, "metadata" means small control-plane data that your service uses to make decisions, for example where a resource lives or which node should serve it.

## Problem

Metadata services store small records that the nodes must see in the same order. Examples are tenant placement and shard maps.

Your application defines the data model. Kommander orders and replicates the updates.

## When This Is a Good Fit

Use this pattern when you have small, important records that are read often and updated through well-defined commands. It is a good fit for control-plane state. Large user documents and analytics data are a poor fit.

Partitioning lets independent groups of metadata make progress separately. One tenant's metadata changes do not need to share a Raft partition with the other tenants.

## Kommander Pattern

Choose a stable key and route it to a partition. Metadata commands for that key range go to the partition leader.

The key should describe the thing whose ordering matters. In the example below, all commands for one tenant/resource pair use the same key. This means that they always go to the same partition.

```csharp
record AssignResource(string TenantId, string ResourceId, string Node);

string key = $"tenants/{tenantId}/resources/{resourceId}";
int partitionId = raft.GetPartitionKey(key);

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "AssignResource",
    JsonSerializer.SerializeToUtf8Bytes(new AssignResource(
        tenantId,
        resourceId,
        "node-a"
    )),
    cancellationToken: cancellationToken
);

// ProposalTimeout and ProposalOutcomeUnknown can still commit: read before you retry.
if (!result.Success)
    return;
```

`GetPartitionKey` hashes the part of the key before the final `/`. This means that all resources of one tenant route to the same partition.

```mermaid
flowchart LR
    K1(["tenants/acme/resources/db-1"]) --> H1["Hash of tenants/acme/resources"]
    K2(["tenants/acme/resources/db-2"]) --> H1
    K3(["tenants/globex/resources/db-1"]) --> H2["Hash of tenants/globex/resources"]
    H1 --> PA["Partition A leader"]:::leader
    H2 --> PB["Partition B leader, may differ from A"]:::leader
    PA --> MA[("metadataProjection on each replica")]
    PB --> MB[("metadataProjection on each replica")]
```

## Applying State

Each node applies committed commands to a local metadata projection.

A projection is your application's local read model. It might be a dictionary or a database table. If you write checkpoints, keep it in durable storage. A restart redelivers only the entries after the last checkpoint.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    if (log.LogType == "AssignResource")
        metadataProjection.ApplyAssignment(log.LogData!);

    return Task.FromResult(true);
};
```

## Reading State

A replica applies a command some time after it commits, and `AmILeader` returns only what the node believes. A read of the local projection is fast, but it can be stale. When a read must be linearizable, confirm leadership first.

```csharp
// On the leader. A read after a true result is linearizable.
if (!await raft.ConfirmLeadershipAsync(partitionId, cancellationToken))
    return; // Retry, or redirect to the leader.

string? node = metadataProjection.Lookup(tenantId, resourceId);
```

On a follower, `ConfirmLocalApplicationAsync` returns `true` when the local projection covers everything committed before the call.

## What Your Application Owns

Kommander gives you ordered metadata updates. Your application owns the rest.

- The metadata schema and the validation rules.
- The lookup APIs and the secondary indexes.
- The persistence of the projections.

## Notes

- Use `GetPartitionKey` when related keys share a prefix before the final `/`.
- Use `GetPrefixPartitionKey` when the whole routing key should be hashed.
- Apply what `OnLogRestored` redelivers on top of your durable projection.
- If you need query indexes, build them in your application state machine.
