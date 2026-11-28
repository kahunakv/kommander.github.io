# Recipes

Kommander gives applications a replicated log with a leader for each partition. Callbacks deliver the committed entries to your code. These recipes show practical ways to use those building blocks in real systems.

Kommander is not a finished database or workflow engine. In each pattern, your service owns the domain model and the side effects. Kommander owns the ordered stream of replicated decisions.

## How to Read These Recipes

A command is an application-level decision you want the cluster to remember, such as "this job started" or "this resource now belongs to node-a". Kommander replicates that command to the partition's Raft group. Once the command is committed, the replicas of that partition receive it through callbacks and can update their local views.

Most recipes have the same four parts.

- The problem: why this is hard in a distributed service.
- The pattern: where Kommander fits.
- Applying state: what your callbacks should do after a command commits.
- Notes: practical details that prevent common mistakes.

Keep callbacks quick and deterministic. Use them to update local state, for example an index or a projection. Avoid external side effects in the callback, such as a payment request or an email. Record the decision in the log. After that, your application workers can perform the side effects with idempotency keys.

Make durable updates idempotent too. A restart redelivers entries that your store may already contain. Note that a `false` return value from a callback only raises `OnReplicationError`. The node moves on to the next entry, and Kommander doesn't retry the failed apply.

## Recipes

- [Leader-Owned Workers](recipes/leader-owned-workers.md): run one active coordinator per partition.
- [Replicated Configuration](recipes/replicated-configuration.md): keep runtime configuration consistent across service replicas.
- [Idempotent Job Processing](recipes/idempotent-job-processing.md): record job state transitions before workers perform side effects.
- [Partitioned Metadata](recipes/partitioned-metadata.md): build tenant-aware metadata services with independent Raft partitions.
- [Durable Workflow State](recipes/durable-workflow-state.md): replicate workflow decisions so processes can recover after crashes.
- [Checkpointed Projections](recipes/checkpointed-projections.md): reduce replay cost by writing checkpoints at stable milestones.
- [Splitting Hot Tenant Ranges](recipes/splitting-hot-tenant-ranges.md): scale a busy key range by dividing one hot partition into two.
- [Merging Cooled Partitions](recipes/merging-cooled-partitions.md): collapse lightly loaded ranges after a traffic spike passes.

## Common Shape

Most Kommander-backed recipes follow the same five-step flow.

1. Route an application key to a partition. `GetPrefixPartitionKey` hashes the whole key. `GetPartitionKey` hashes only the text before the last `/`. This means that keys with the same prefix go to one partition.
2. Check whether the local node believes it leads that partition. However, the quorum decides whether a write commits.
3. Replicate an application command with `ReplicateLogs`.
4. Apply the committed command in `OnReplicationReceived`.
5. After a restart, apply the committed entries that `OnLogRestored` redelivers.

```mermaid
flowchart LR
    Key(["Application key"]) --> Route["GetPartitionKey or GetPrefixPartitionKey"]
    Route --> IsLeader{"AmILeader?"}
    IsLeader -- yes --> Rep["ReplicateLogs"]
    IsLeader -- no --> Fwd["Route to the leader"]
    Rep --> Log[("Committed log")]
    Log --> Apply["OnReplicationReceived"]
    Log -. "on restart, after the last checkpoint" .-> Restore["OnLogRestored"]
    Apply --> State[("Application state")]
    Restore --> State
```

Most services use one handler for both callbacks. Subscribe it before `JoinCluster`.

```csharp
Task<bool> Apply(int partitionId, RaftLog log)
{
    // A restart can redeliver an entry, so skip an id that the store already holds.
    if (log.Id > store.LastAppliedId(partitionId))
        store.Apply(partitionId, log.Id, log.LogType, log.LogData);

    return Task.FromResult(true);
}

raft.OnReplicationReceived += Apply;
raft.OnLogRestored += Apply;
```

A restart redelivers only the entries after the last committed checkpoint. A checkpoint contains no application data. This means that state kept only in memory can't come back from the log after you checkpoint. Keep that state in durable storage. See [Checkpointing And Recovery](guides/checkpointing-and-recovery.md).

Partition `0` is reserved for Kommander system configuration. Recipes and application code should use partitions `1` and above.
