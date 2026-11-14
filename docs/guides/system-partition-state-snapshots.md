# System Partition State Snapshots

Read this page only if your application stores its own cluster-wide state on partition `0` and writes that state as deltas. Most applications keep their data on user partitions and do not need this page.

The feature lets you replicate small changes cheaply and still repair a node that falls behind. Without it, you must write the full state at every change to stay safe after compaction. To use it, implement `IRaftSystemStateTransfer` and register it on every node with `RegisterSystemStateTransfer`. The registration is not replicated. Kommander then calls your transfer when a node needs repair.

Partition `0` is the system partition of Kommander. Kommander uses it for cluster-wide metadata such as the membership and the partition maps.

An application can also replicate its own small cluster-wide control state on partition `0`. It must use its own log type. This is useful for these items:

- a small registry that every node shares
- feature flags
- lease metadata
- routing metadata
- a compact control-plane map of the application.

Deltas cause a problem after compaction. A node that falls behind cannot rebuild the whole state from the remaining deltas, because compaction removed the old ones. `IRaftSystemStateTransfer` gives that node a repair path.

## Cost Of Full-State Writes

Without this feature, the pattern that is safe for compaction writes the full control state of the application at each change. That pattern is correct, but it is expensive:

- Each small change replicates the whole state.
- The WAL writes grow with the total size of the state. The WAL is the write-ahead log.
- The network traffic grows with the total size of the state.
- A frequent update such as a lease renewal becomes costly.

With system-state snapshots, the application replicates cheap deltas on partition `0`. It also gives a hook for a whole-state snapshot for the repair.

## Important Rules For Partition 0

Partition `0` is reserved for system-wide state. Application code can use it with care. There are rules:

- Use your own string for the log type.
- Do not use `_RaftSystem`. Kommander reserves that log type.
- Register the system-state transfer on every node if your partition `0` entries are deltas.
- Keep your own local snapshot logic and restore logic. A restart is then fast. It does not need a full state snapshot from another node.

The user partitions still start at `1`. The elastic partition APIs do not create, split, merge, or remove partition `0`.

## Full Snapshots Or Deltas

There are two ways to store the application state on partition `0`.

| Pattern | Write Cost | Compaction Safety |
| --- | --- | --- |
| A full snapshot at each change | `O(total state)` for each write | Any entry that survives can rebuild the state. |
| A delta at each change, plus `IRaftSystemStateTransfer` | `O(one change)` for each write | A whole-state snapshot repairs a node below the floor. |

Use the full snapshot when the state is very small and changes rarely.

Use the deltas and the system-state transfer when the state can grow or changes frequently.

## The Integration Contract

The safe delta pattern has five parts:

1. Implement `IRaftSystemStateTransfer`.
2. Register it on every node.
3. Replicate the deltas to partition `0` under your own log type.
4. Persist a local application snapshot at intervals. Record the committed index of that snapshot.
5. Report that index through `ApplicationDurabilityProvider`, so that compaction and restart replay keep the deltas above it.

## Implement The Transfer

`IRaftSystemStateTransfer` exports and imports the whole application state of partition `0`.

```csharp
public sealed class ControlStateTransfer : IRaftSystemStateTransfer
{
    private readonly ControlStateStore store;

    public ControlStateTransfer(ControlStateStore store)
    {
        this.store = store;
    }

    public Task<Stream> ExportPartitionState(
        int partitionId,
        long upToIndex,
        CancellationToken ct
    )
    {
        return store.ExportSnapshotAsStream(upToIndex, ct);
    }

    public Task ImportPartitionState(
        int partitionId,
        Stream snapshot,
        CancellationToken ct
    )
    {
        return store.ImportSnapshotAtomically(snapshot, ct);
    }
}
```

`ExportPartitionState` must return the complete application state at `upToIndex`. Kommander uses that index to seed the follower checkpoint after the import.

`ImportPartitionState` must be atomic. The process can crash, or the import can fail in the middle. The old state must stay usable. Kommander can then retry.

The import receives only the stream. Write `upToIndex` into the stream that you export, and have the import save it as your durable snapshot index in the same atomic write. If that index stays below the imported state, the next restart can find it below the compaction floor. The node then refuses to replay deltas to your application and asks the leader for another snapshot.

## Register On Every Node

The registration is local process state. Kommander does not replicate it.

Make this call on every node. Prefer a call before `JoinCluster`:

```csharp
raft.RegisterSystemStateTransfer(
    new ControlStateTransfer(controlStateStore)
);
```

Pass `null` to clear the registration.

This method is separate from `RegisterStateMachineTransfer`. That other method moves the data of a user partition during a split. One node can register both.

## Replicate The Deltas On Partition 0

Use `ReplicateLogs` with `partitionId: 0` and your own log type:

```csharp
RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId: 0,
    type: "control-state-delta",
    data: encodedDelta,
    cancellationToken: cancellationToken
);

if (result.Status == RaftOperationStatus.Success)
{
    long committedIndex = result.LogIndex;
}
```

`result.LogIndex` gives the committed index. The callbacks deliver the same value as `RaftLog.Id`.

Never use `_RaftSystem` as the log type. Kommander reserves it for its own partition maps, its membership records, and its split and merge metadata.

## Restore From A Local Snapshot And The Deltas

Your application can keep its own local snapshot. Record the committed index inside that snapshot.

Without a provider, restart replay starts at the last checkpoint on partition `0`. A checkpoint above your snapshot index means that the deltas between the two are never delivered again, and the node does not know that it lost them. The provider moves the replay down to your snapshot index:

```csharp
public sealed class ControlStateDurability : IApplicationDurabilityProvider
{
    private readonly ControlStateStore store;

    public ControlStateDurability(ControlStateStore store)
    {
        this.store = store;
    }

    public long GetDurablyAppliedIndex(int partitionId)
    {
        // -1 means "no opinion": user partitions stay anchored at their checkpoints.
        if (partitionId != 0)
            return -1;

        // Read this from durable storage. Return 0 when no snapshot exists yet.
        return store.ReadDurableSnapshotIndex();
    }
}

RaftConfiguration configuration = new()
{
    ApplicationDurabilityProvider = new ControlStateDurability(controlStateStore)
};
```

:::warning ApplicationDurabilityProvider is a safety option
The value must never be higher than what your storage holds durably. A value that is too high lets compaction remove deltas you still need, and restart replay skips them. A value that is too low is safe, because Kommander only delivers some entries again.
:::

At startup, do these steps:

1. Load the local application snapshot.
2. Remember its committed index. This example calls it `snapshotIndex`.
3. Let Kommander replay the deltas above the floor through `OnLogRestored`. It reads the floor from your provider first.
4. Apply only the restored logs with `log.Id > snapshotIndex`.

Example:

```csharp
long snapshotIndex = await controlStateStore.LoadLocalSnapshot(ct);

raft.OnLogRestored += async (partitionId, log) =>
{
    if (partitionId == 0 && log.LogType == "control-state-delta")
    {
        if (log.Id > snapshotIndex)
            await controlStateStore.ApplyDelta(log.LogData);
    }

    return true;
};
```

The `log.Id > snapshotIndex` check prevents a second application of a delta, for example when the provider's value lags behind your snapshot. Your local snapshot already contains that delta.

## Retain Floor

On partition `0`, the floor that protects your deltas comes from `ApplicationDurabilityProvider`. When the provider returns `snapshotIndex`, compaction keeps `snapshotIndex + 1` and above: the first delta outside your local snapshot, and everything after it.

The important details are:

- Kommander reads the provider at restart and at each compaction pass, so nothing needs to be set again after a restart.
- `-1` gives no protection. `0` protects everything, so compaction removes nothing until you report a snapshot.
- The effective compaction boundary is the lowest of the checkpoint, this floor, any `SetMinRetainIndex` floor or retention hold, and the hold for a lagging replica.
- Kommander also skips delivery of application entries at or below the floor at restart. Its own `_RaftSystem` entries still replay.

For temporary work such as a backup copy, use `AcquireRetentionHold(0, index)`. It keeps the deltas until you dispose the handle:

```csharp
using IDisposable hold = raft.AcquireRetentionHold(partitionId: 0, index: snapshotIndex + 1);

await backup.CopyRetainedTailAsync(cancellationToken);
```

`AcquireRetentionHold` and `SetMinRetainIndex` hold back compaction only. They are in memory, they reset at restart, and they do not change where restart replay starts. Use `ApplicationDurabilityProvider` for restart replay. See [Checkpoints And Compaction](../operations/checkpoints-and-compaction.md).

## Repair Below The Floor

A node is below the floor when it needs log entries that the leader already compacted.

Kommander can repair that node with `IRaftSystemStateTransfer` registered:

1. The leader exports the whole application state through `ExportPartitionState(0, checkpointIndex, ct)`.
2. Kommander streams the snapshot to the follower.
3. The follower imports it through `ImportPartitionState(0, stream, ct)`.
4. Kommander seeds a committed checkpoint at that index.
5. The normal replication continues after the checkpoint.

The application implements the export and the import. Kommander controls the snapshot trigger, the division into chunks, the transport, and the checkpoint seed.

```mermaid
sequenceDiagram
    participant LT as Leader IRaftSystemStateTransfer
    participant L as Partition 0 leader
    participant F as Follower below the floor
    participant FT as Follower IRaftSystemStateTransfer
    L->>LT: ExportPartitionState(0, checkpointIndex, ct)
    LT-->>L: Snapshot stream
    L->>F: Snapshot chunks, SnapshotKind.SystemState
    Note over F: Buffer chunks in a bounded receive session
    Note over F: Validate the leader and term on the partition 0 executor
    F->>FT: ImportPartitionState(0, stream, ct)
    FT-->>F: Imported
    Note over F: Write the CommittedCheckpoint and advance the frontiers
    F-->>L: Install result
    L-)F: Normal replication after the checkpoint
```

## Install Semantics

A system-state snapshot uses `SnapshotKind.SystemState`.

The leader sends the snapshot as chunks. The follower buffers those chunks in a bounded receive session. It then installs the complete snapshot on the single-writer executor of partition `0`.

That install path is important, because it serializes these steps:

- the validation of a stale leader and the term
- your `ImportPartitionState` callback
- the durable `CommittedCheckpoint` boundary
- the update of the commit frontier and the apply frontier, which lets the backfill continue after the snapshot.

The import method must be idempotent for a repeat of the same snapshot. The import can succeed while the WAL checkpoint boundary write fails. The leader then receives a failure. It retries the same snapshot. The import receives only the stream, so use the `upToIndex` that you wrote into the stream to detect a repeat.

These settings control the buffer for a snapshot receive:

| Setting | Default | Description |
| --- | ---: | --- |
| `SnapshotReceiveSessionTtl` | `30 s` | Kommander expires an idle receive session lazily, on later snapshot traffic. |
| `SnapshotMaxPendingSessions` | `8` | The maximum number of concurrent snapshot receive sessions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | The maximum bytes in the buffer across the active sessions and the completed buffers in their install. |
| `AllowLegacySnapshotSenders` | `false` | A compatibility switch for an older peer. That peer does not send the leader metadata and the boundary metadata of a snapshot. |

`AllowLegacySnapshotSenders` is a safety option. A wrong value can break a Raft safety guarantee, because the receiver accepts a snapshot without the metadata that it uses to validate the leader and the boundary. Keep it disabled in a normal cluster. Enable it for a controlled rolling compatibility window only.

## Checkpoints And Compaction

The checkpoints still drive the compaction. Without a replicated checkpoint, little or no WAL history becomes eligible for removal.

For the delta state on partition `0`:

```csharp
await raft.ReplicateCheckpoint(0, cancellationToken);
```

The checkpoint says that the old history can be removable. The floor from your provider says how far the compaction can go, and it keeps the deltas that your local snapshot still needs for an offline replay. Without a provider, compaction and restart replay both follow the checkpoint alone.

## Testing Checklist

These tests are useful for an application integration:

- Replicate a delta. Assert that `RaftReplicationResult.LogIndex` matches the `RaftLog.Id` value in the callback.
- Persist a local snapshot. Restart. Apply only the restored logs above the snapshot index.
- Configure `ApplicationDurabilityProvider` and replicate a checkpoint above the snapshot index. Run compaction, restart, and verify that the deltas above the snapshot index are delivered through `OnLogRestored`.
- Drive a follower below the compaction floor. Assert that Kommander calls `ImportPartitionState`.
- Verify that no application write uses `_RaftSystem`.

## Related Reading

- [IRaft API](../reference/iraft-api.md)
- [Snapshot Installation](../operations/snapshot-installation.md)
- [Checkpoints And Compaction](../operations/checkpoints-and-compaction.md)
- [Architecture Overview](../architecture/overview.md)
- [Log Backfill And Catch-Up](./log-backfill-and-catch-up.md)
