# Checkpoints And Compaction

Checkpoints and compaction keep the WAL from growing without limit. The WAL is the write-ahead log. Without compaction, each node keeps every log entry of every partition. Disk use then grows for as long as the cluster runs.

A checkpoint is a marker that your application writes into the log of a partition. It records that the log prefix is durable in consensus. Kommander cannot verify that your application has a stable point there, so write a checkpoint only when it does. After the checkpoint commits, compaction can remove the WAL entries that are older than it.

:::warning Compaction removes entries for good
- If your application applies entries to its own storage asynchronously, set `ApplicationDurabilityProvider`. This is a safety option. Without it, only the checkpoint bounds compaction, so an application that has not durably applied an entry below the checkpoint cannot replay it after a crash. See [Application Durability Floor](./wal-commit-durability.md#application-durability-floor).
- A follower that falls below the compaction floor can catch up only through a snapshot. If no transfer hook is registered, it stays stuck. See [Snapshot Installation](./snapshot-installation.md).
:::

Your application must do one thing for this to work. Automatic compaction is on by default: Kommander schedules a compaction pass on each partition every `10000` committed operations (`CompactEveryOperations`). But Kommander does not write checkpoints on a schedule of its own. If your application never calls `ReplicateCheckpoint`, the compaction passes run but usually find nothing to remove.

This page covers the runtime side: how to write a checkpoint, and what limits compaction. For the application side, such as when to write a checkpoint and how a restore uses it, read [Checkpointing And Recovery](../guides/checkpointing-and-recovery.md).

## Replicate A Checkpoint

Use `ReplicateCheckpoint` to write a checkpoint entry. It uses the same Raft quorum path as a normal proposal:

```csharp
RaftReplicationResult checkpoint = await raft.ReplicateCheckpoint(
    partitionId: 1,
    cancellationToken: cancellationToken
);
```

Internally, a checkpoint uses these log types:

- `ProposedCheckpoint`
- `CommittedCheckpoint`
- `RolledBackCheckpoint`

## Automatic Compaction

Kommander can start automatic WAL compaction for each partition after a configured number of committed operations.

The relevant settings are:

- `CompactEveryOperations`
- `CompactNumberEntries`
- `MaxEntriesPerCompaction`
- `CompactionLiveReplicaLagBudget`
- `CompactionSilentPeerRetentionWindow`
- `CompactionDurabilityClampReportInterval`

A compaction pass does these steps:

1. It reads the last committed checkpoint.
2. It asks the WAL adapter to remove the entries that are older than that checkpoint.
3. It repeats in batches until no eligible work remains, or until it reaches the configured limit for one pass.

Because of the limit, one compaction trigger cannot hold the partition for an unbounded time.

```mermaid
flowchart TD
    T(["Every CompactEveryOperations committed operations"]) --> R["Read the last committed checkpoint"]
    R --> D["Remove up to CompactNumberEntries older entries"]
    D --> Q{"Eligible work left and under MaxEntriesPerCompaction?"}
    Q -- yes --> D
    Q -- no --> Y(["Yield until the next trigger"])
```

## Live Replica Lag Hold

Compaction also considers live follower progress. If a follower is alive, still acknowledging the leader, and has not yet replicated entries below the checkpoint, the leader can temporarily hold the compaction floor behind that follower.

`CompactionLiveReplicaLagBudget` is the minimum number of below-checkpoint entries retained for this purpose. The default is `1000000`. Kommander also sizes retention from the entries committed during `CompactionLiveReplicaLagWindow`, capped by `CompactionLiveReplicaLagCap`. The effective budget is:

```text
max(entry budget, min(entries committed during the window, entry cap))
```

The time window keeps the amount of recoverable history useful as the write rate rises. The cap bounds the disk cost. Before a new leader has enough rate history, the fixed entry budget applies by itself.

Set `CompactionLiveReplicaLagWindow = TimeSpan.Zero` or `CompactionLiveReplicaLagCap <= 0` to use only the fixed count. Values at or below `0` for `CompactionLiveReplicaLagBudget` disable the hold on that node. Disabling it is safe for correctness, but it can make snapshot installation more common when followers are healthy but temporarily behind.

The leader sends the retention floor with appends. Followers honor that floor within their own configured budget, so a leadership change is less likely to discard the log tail another replica still needs. `CompactionSilentPeerRetentionWindow` also protects a peer that is temporarily silent or has not yet reported a frontier to a newly elected leader.

`CompactionSilentPeerRetentionWindow` adds a bounded hold for a peer that stopped answering. Inside the window, the leader keeps enough log tail for the peer to recover from a short restart or pause without immediately needing a snapshot. The budget still limits how much WAL can be retained. When the window expires, the silent peer no longer holds compaction back and snapshot rescue can seed it later.

`CompactionDurabilityClampReportInterval` controls the warning cadence when `ApplicationDurabilityProvider` keeps compaction clamped. A clamped pass is not automatically a stalled application flusher; under load, the application floor can lag while still advancing. Kommander logs the start of a clamped streak, rate-limited reminders, a stronger stalled warning only when the floor stays unchanged for the interval, and a clear line when the streak ends.

## Retain Floors

`SetMinRetainIndex(partitionId, index)` can protect a WAL tail from compaction.

This is useful when an application keeps its own local snapshot. The application then needs only the deltas after that snapshot for an offline replay:

```csharp
raft.SetMinRetainIndex(partitionId, snapshotIndex + 1);
```

This call and `AcquireRetentionHold` work on every partition that the node hosts, including partition `0`. They hold back compaction only and do not change where restart replay starts. For application deltas on partition `0`, also use `ApplicationDurabilityProvider`. See [System Partition State Snapshots](../guides/system-partition-state-snapshots.md).

The retain floor is in memory. You must set it again after a process restart.

A value of `0` or lower gives no protection. The retain floor is one of the floors that bound a compaction pass. See the diagram below.

## Retention Holds

Use `AcquireRetentionHold(partitionId, index)` when the retention is temporary. Also use it when several independent consumers can protect different WAL ranges at the same time.

```csharp
using IDisposable hold = raft.AcquireRetentionHold(
    partitionId: 1,
    index: firstLogIndexNeeded
);

await copyJob.CopyLogsAsync(cancellationToken);
```

Retention holds compose safely:

- Each hold protects the entries down to its own index.
- The effective hold floor is the minimum index of the active holds.
- The disposal of a handle releases exactly one hold.
- A second disposal of the same handle does nothing.
- The holds are in memory. You must acquire them again after a restart.
- A hold protects only the node that takes it. On a node that does not host the partition, the call returns a handle that protects nothing.

`SetMinRetainIndex` is useful for one owner that publishes a local snapshot boundary continuously. `AcquireRetentionHold` is safer for short work such as a point-in-time recovery capture, a backup export, or concurrent consumers. Those consumers must not overwrite the floor of each other.

Each floor on this page bounds the same compaction pass. The pass removes only the entries below the lowest floor.

```mermaid
flowchart LR
    CP["Last committed checkpoint"] --> MIN
    AD["ApplicationDurabilityProvider floor"] --> MIN
    RH["Lowest active AcquireRetentionHold"] --> MIN
    MR["SetMinRetainIndex floor"] --> MIN
    LR["Live replica lag hold"] --> MIN
    MIN{"Lowest floor"} --> E["Effective compaction floor"]
    E --> X["Entries below it can be removed"]
```

See [System Partition State Snapshots](../guides/system-partition-state-snapshots.md) for the delta pattern on partition `0`.

## Snapshot Boundaries

A follower installs a snapshot. Kommander then writes a durable `CommittedCheckpoint` at the snapshot index. That checkpoint says that the snapshot covers every committed entry up to that index and includes it.

The WAL backend decides atomically to keep or to truncate the suffix above the boundary:

- It retains the suffix if the local entry at the snapshot index has the same term.
- It truncates the suffix if the term is different. Normal backfill then repairs the suffix from the leader.

The snapshot import of the application must be idempotent for the same snapshot identity. The application import can succeed while the durable boundary write fails. The leader can then retry the snapshot.

See [Snapshot Installation](./snapshot-installation.md) for the full install sequence.

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `CompactEveryOperations` | `10000` | Committed operations between automatic compaction triggers. Set to `0` or lower to disable automatic compaction. |
| `CompactNumberEntries` | `100` | Maximum entries removed per adapter delete batch. |
| `MaxEntriesPerCompaction` | `5000` | Maximum entries removed during one triggered compaction pass before yielding. |
| `CompactionLiveReplicaLagBudget` | `1000000` | Minimum retained entry depth for a lagging replica. The rate-sensitive time window can raise it. |
| `CompactionLiveReplicaLagWindow` | `3 min` | Recent commit window used to size retention by write rate. `TimeSpan.Zero` uses only the fixed count. |
| `CompactionLiveReplicaLagCap` | `10000000` | Upper bound on the entries added by the time-sized window. Values at or below `0` disable the window. |
| `CompactionSilentPeerRetentionWindow` | `2 min` | Bounded time a non-answering peer can keep a retained log tail for restart catch-up. |
| `CompactionDurabilityClampReportInterval` | `60 s` | Warning cadence and stalled-floor threshold for application durability clamp diagnostics. |
