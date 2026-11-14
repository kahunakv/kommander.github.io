# Partitioned Metadata

Use Kommander to build metadata services where each tenant, resource, or namespace key routes to a Raft partition.

In this recipe, "metadata" means small control-plane data your service uses to make decisions: where a resource lives, who owns it, how traffic is routed, or which node should serve it.

## Problem

Metadata services keep small records that every node must see in the same order:

- tenant placement
- resource ownership
- service discovery metadata
- shard maps
- routing tables.

Your application defines the data model. Kommander orders and replicates the updates.

## When This Is a Good Fit

Use this pattern when you have small, important records that are read often and updated through well-defined commands. It is a good fit for control-plane state, not large user documents or analytics data.

Partitioning lets independent groups of metadata make progress separately. One tenant's metadata changes do not need to share the same Raft partition as every other tenant.

## Kommander Pattern

Choose a stable key and route it to a partition. The partition leader accepts metadata commands for that key range.

The key should describe the thing whose ordering matters. In the example below, all commands for one tenant/resource pair use the same key, so they route consistently.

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

`GetPartitionKey` hashes the part of the key before the final `/`, so every resource of one tenant routes to the same partition:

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

Each node applies committed commands to its own metadata projection.

A projection is your application's local read model. It might be a dictionary, a database table, or a set of indexes optimized for reads. Keep it in durable storage if you write checkpoints, because a restart redelivers only the entries after the last checkpoint.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    if (log.LogType == "AssignResource")
        metadataProjection.ApplyAssignment(log.LogData!);

    return Task.FromResult(true);
};
```

## Reading State

A replica applies a command some time after it commits, and `AmILeader` reports only what the node believes. A plain read of the local projection is fast, but it can be stale. When a read must see every committed write, confirm first:

```csharp
// On the leader. A read after a true result is linearizable.
if (!await raft.ConfirmLeadershipAsync(partitionId, cancellationToken))
    return; // Retry, or redirect to the leader.

string? node = metadataProjection.Lookup(tenantId, resourceId);
```

On a follower, `ConfirmLocalApplicationAsync` returns `true` when the local projection covers everything committed before the call.

## What Your Application Owns

Kommander gives you ordered metadata updates. Your application owns the metadata schema, validation rules, lookup APIs, secondary indexes, and any persistence used for projections.

## Notes

- Use `GetPartitionKey` when related keys share a prefix before the final `/`.
- Use `GetPrefixPartitionKey` when the whole routing key should be hashed.
- Apply what `OnLogRestored` redelivers on top of your durable projection.
- If you need query indexes, build them in your application state machine.
