# Checkpointed Projections

Use Kommander checkpoints when replay time and WAL growth start to become a real operational cost, and your projection already keeps its state in durable storage.

It fits services that keep a local read model in a small embedded store, or in memory with a persisted copy, and need faster recovery.

## Problem

A projection can be correct and still become expensive to rebuild if a busy partition accumulates a long WAL history.

Common symptoms:

- node restart takes too long
- restore callbacks replay a large amount of old history
- WAL storage keeps growing even though older state is no longer useful
- recovery time becomes harder to predict.

## When This Is a Good Fit

Use this pattern when your application state is naturally incremental and older history is less important than fast restore from a recent stable point.

Good examples:

- counters and quotas
- tenant metadata indexes
- job status tables
- workflow summaries
- leader-owned coordination state.

## Kommander Pattern

Replicate ordinary commands as usual, update your projection in the callbacks, and periodically commit a checkpoint after a stable batch of work.

```csharp
RaftReplicationResult write = await raft.ReplicateLogs(
    partitionId: 2,
    type: "QuotaAdjusted",
    data: payload,
    cancellationToken: cancellationToken
);

if (write.Status != RaftOperationStatus.Success)
    return;

if (shouldCheckpoint)
{
    // Your own code: everything below the checkpoint must be durable in your store.
    await quotaProjection.FlushAsync(cancellationToken);

    await raft.ReplicateCheckpoint(
        partitionId: 2,
        cancellationToken: cancellationToken
    );
}
```

With a durable WAL adapter and `syncWrites` on, the checkpoint becomes a durable boundary. Later, automatic compaction can remove WAL entries older than the last committed checkpoint.

```mermaid
flowchart LR
    subgraph WAL["Partition WAL"]
        direction LR
        Old["Entries older than the checkpoint"] --> CP["Committed checkpoint"]:::leader
        CP --> New["Retained entries after the checkpoint"]
    end
    Compact["Automatic compaction"] -. "removes" .-> Old
    New -->|"replayed on restart"| Restore["OnLogRestored"]
    Restore --> Proj[("quotaProjection")]
```

## Applying State

:::warning A projection held only in memory loses state
A restart redelivers only the entries after the last committed checkpoint, and a checkpoint carries no application data. An in-memory projection therefore restarts without everything below the checkpoint. Every replica must persist its projection, not only the leader, because a checkpoint commits on every replica.
:::

Use one deterministic handler for both callbacks. A restart can redeliver an entry that the store already holds, so the store must skip it:

```csharp
Task<bool> Apply(int partitionId, RaftLog log)
{
    if (log.LogType == "QuotaAdjusted")
        quotaProjection.ApplyOnce(partitionId, log.Id, log.LogData!);

    return Task.FromResult(true);
}

raft.OnReplicationReceived += Apply;
raft.OnLogRestored += Apply;
```

If your store flushes in the background, configure [`ApplicationDurabilityProvider`](../operations/wal-commit-durability.md#application-durability-floor). It moves replay and compaction to the point your store reached. It is a safety option: if it reports a point above what your store really holds, you lose those entries.

## What Your Application Owns

Kommander records the checkpoint entry. Your application still owns:

- the projection structure
- the rule for deciding when a checkpoint is worth writing
- restore behavior in `OnLogRestored`
- any local snapshot or persisted read-model format.

## Notes

- Do not checkpoint after every command unless you have measured a real need.
- Good checkpoint moments are batch boundaries, closed workflow stages, or periodic milestones.
- If you never write checkpoints, compaction reclaims nothing, unless a snapshot install sets a checkpoint.
- After compaction, a new or lagging replica can catch up only from a snapshot. Register an `IRaftPartitionStateTransfer` that exports and imports your projection. See [Snapshot Installation](../operations/snapshot-installation.md#implement-the-partition-state-transfer).
- Checkpointing helps restore and storage behavior, but it does not replace correct replay logic.
