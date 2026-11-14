# Replicated Configuration

Use Kommander to replicate operational configuration changes across the nodes of a service.

In this recipe, each configuration change is a command that Kommander replicates. Every replica that hosts the configuration partition applies the same commands in the same order, so all replicas reach the same configuration.

Replicas apply a command at slightly different times, so two replicas can briefly differ. When a read must see every committed change, gate it on `ConfirmLeadershipAsync` on the leader or on `ConfirmLocalApplicationAsync` on a follower.

By default, every voter hosts every user partition. With `ReplicationFactor` set, only the partition's replicas receive the commands. A node outside that set must read the configuration from a replica, which `GetPartitionReplicas` lists.

## Problem

Service replicas often need a consistent view of runtime settings:

- feature flags
- routing weights
- throttling limits
- cluster-local service metadata
- maintenance-mode switches.

If every node updates independently, requests can see inconsistent behavior.

## When This Is a Good Fit

Use this pattern for small, important settings that affect how a service behaves while it is running. Good examples include feature flags, rollout percentages, routing weights, and maintenance switches.

Avoid storing large files, secrets, or high-churn metrics directly in the log. For large data, store the data somewhere else and replicate a reference, checksum, and version through Kommander.

## Kommander Pattern

Represent each configuration change as an append-only command. The leader commits the command, and every replica applies it in the same order.

```mermaid
flowchart LR
    Op(["Admin API or operator"]) -->|"SetConfigValue"| L["Config partition leader"]:::leader
    L --> Log[("Ordered config log")]
    Log --> A1["Node 1: OnReplicationReceived"]
    Log --> A2["Node 2: OnReplicationReceived"]
    Log -. "on startup" .-> A3["Restarted node: OnLogRestored"]
    A1 --> S1[("configurationStore")]
    A2 --> S2[("configurationStore")]
    A3 --> S3[("configurationStore")]
```

The command should describe the change, not just the final in-memory object. This makes startup recovery simpler because a node can replay the committed changes that follow the last checkpoint on top of its stored configuration.

```csharp
record SetConfigValue(string Key, string Value, long Version);

int partitionId = raft.GetPrefixPartitionKey("config");

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "SetConfigValue",
    JsonSerializer.SerializeToUtf8Bytes(new SetConfigValue(
        "routing.us-east.weight",
        "75",
        Version: 42
    )),
    cancellationToken: cancellationToken
);

// ProposalTimeout and ProposalOutcomeUnknown can still commit: read before you retry.
if (!result.Success)
    return;
```

## Applying State

The state machine stores the latest value after the command is committed.

This local store can be an in-memory dictionary, a database table, or another projection owned by your application. Kommander only delivers the ordered command.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    if (log.LogType == "SetConfigValue")
    {
        SetConfigValue command =
            JsonSerializer.Deserialize<SetConfigValue>(log.LogData!)!;

        configurationStore.Set(command.Key, command.Value, command.Version);
    }

    return Task.FromResult(true);
};
```

## What Your Application Owns

Your service owns validation, authorization, schema choices, and how configuration is exposed to callers. For example, Kommander can replicate `routing.us-east.weight = 75`, but your application decides whether that value is valid and how it affects request routing.

## Notes

- Include versions in your payload if clients need optimistic checks.
- Keep command payloads small. Large binary configuration should live in object storage, with Kommander replicating the reference and version.
- An in-memory configuration cache can rebuild from `OnLogRestored` only while the partition has no committed checkpoint. After the first checkpoint, keep the configuration in durable storage.
