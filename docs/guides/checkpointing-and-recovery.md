# Checkpointing And Recovery

A checkpoint gives your application a durable safe point inside the log of a partition. "Durable" here needs a durable WAL adapter with `syncWrites` on, the default for `SqliteWAL` and `RocksDbWAL`. `InMemoryWAL` does no fsync, so its checkpoints do not survive a restart.

In Kommander, Raft replicates a checkpoint in the same way as a normal write. After the commit, the WAL can compact the entries that are older than that checkpoint. The WAL is the write-ahead log.

Checkpoints give you two gains. A restart replays less history, because the restore starts at the last committed checkpoint. The WAL also stops growing without limit, because compaction can remove the entries before the checkpoint. Kommander does not write checkpoints on a schedule or for routine compaction, so your application must decide when to write one. Kommander writes one itself only to serve a reseed request and after a split's state transfer.

This guide tells you when to write a checkpoint, what a checkpoint does during a restore, and how a checkpoint relates to compaction.

## What A Checkpoint Means

A checkpoint is a marker. It says this:

"Consensus made everything before this point durable. The partition can replay from this point."

This does **not** mean that Kommander serializes your domain state for you, or that your application saved its state. Your application still owns its state machine and its restore logic.

:::warning Persist your state before you rely on a checkpoint
A restart replays only from the last checkpoint forward. Entries below it are not delivered again. If a node holds their effect only in memory, or in a store that it has not flushed yet, the node silently loses them after a crash.

A checkpoint commits on every replica, so a flush on the leader alone is not enough. Either persist each entry durably inside your callback, or configure [`ApplicationDurabilityProvider`](../operations/wal-commit-durability.md#application-durability-floor), which keeps replay and compaction below the point your store reached.
:::

Kommander gives these parts:

- replicated checkpoint entries
- a restore that starts at the last committed checkpoint boundary in the WAL, unless an `ApplicationDurabilityProvider` moves that start
- eligibility for automatic compaction of the older log history.

## When To Write A Checkpoint

Write a checkpoint at these times:

- after a meaningful batch of committed work
- after you rebuild or refresh a derived local snapshot
- after a workflow phase, when a replay of the older history is no longer useful
- before a partition receives a large quantity of more traffic.

These patterns are less useful:

- a checkpoint after each single command
- no checkpoint at all
- a checkpoint in place of the restore logic of the application.

Without a checkpoint, compaction can reclaim little or nothing.

## Basic Flow

The usual sequence is:

1. Replicate the normal application entries.
2. Apply them through your state machine, and make that state durable.
3. Replicate a checkpoint at intervals.
4. Let automatic compaction remove the older WAL history with time.

Example:

```csharp
RaftReplicationResult write = await raft.ReplicateLogs(
    partitionId: 2,
    type: "OrderPlaced",
    data: payload,
    cancellationToken: cancellationToken
);

if (write.Status != RaftOperationStatus.Success)
    return;

// Your own code: every entry below the checkpoint must already be durable in your store.
await orderStore.FlushAsync(cancellationToken);

RaftReplicationResult checkpoint = await raft.ReplicateCheckpoint(
    partitionId: 2,
    cancellationToken: cancellationToken
);
```

`ReplicateCheckpoint` uses the same quorum path as a regular replication. Therefore, it still needs the partition leader and the follower acknowledgements before the commit.

## What Occurs During A Restore

At a restore, Kommander replays the WAL forward from the last committed checkpoint boundary. With an [`ApplicationDurabilityProvider`](../operations/wal-commit-durability.md#application-durability-floor), the start depends on the floor that it reports. A floor below the checkpoint moves the start down, and on a user partition a floor above the checkpoint moves it up.

```mermaid
flowchart LR
  subgraph wal["Partition WAL"]
    direction LR
    old["Entries older than the checkpoint"] --> cp["Last committed checkpoint"] --> tail["Committed entries after the checkpoint"]
  end
  compaction(["Automatic compaction"]) -. "removes in batches" .-> old
  restore(["Restore"]) -- "replays forward from here" --> cp
```

For your application:

- A newer checkpoint reduces the history that the node can replay.
- The older history can disappear after compaction.
- Your restore code must still be correct from the retained checkpoint boundary forward.

Your rebuild behavior can need to be deterministic. Keep your restore path compatible with this sequence: start at the newest retained checkpoint, then replay the remaining committed entries.

## Relationship To Compaction

The checkpoints drive the automatic compaction.

The primary settings are:

- `CompactEveryOperations`
- `CompactNumberEntries`
- `MaxEntriesPerCompaction`

At each compaction, Kommander does these steps:

1. It finds the last committed checkpoint of the partition, then takes the lowest floor that applies. [Retain floors, retention holds, the application durability floor, and a lagging replica](../internals/compaction.md#retain-floor) can each hold it below the checkpoint.
2. It removes the entries that are older than that floor, in batches.
3. It stops when no eligible work remains, or when it reaches the limit of the pass.

```mermaid
flowchart TD
  trigger(["Pass after CompactEveryOperations operations"]) --> find["Find the last committed checkpoint"]
  find --> found{"Checkpoint found?"}
  found -- no --> done(["Pass ends"])
  found -- yes --> batch["Remove up to CompactNumberEntries entries older than the lowest floor"]
  batch --> more{"Eligible entries left and under MaxEntriesPerCompaction?"}
  more -- yes --> batch
  more -- no --> done
```

Therefore, the checkpoints set the upper limit of the old WAL data that the system can remove, and the other floors can lower it. The compaction settings control **how fast** the system removes it.

Compaction has a cost for a node that is far behind. After compaction, that node cannot catch up from the log of the leader. It needs a snapshot of your application state. Register a transfer hook on every node for this case. See [Snapshot Installation](../operations/snapshot-installation.md#implement-the-partition-state-transfer).

## A Practical Strategy

For most applications, start with this approach:

- Write the normal commands freely.
- Add a checkpoint at a stable milestone. Do not add one at each write.
- Observe the WAL growth and the restore time.
- Increase the checkpoint frequency only if the replay time or the storage growth becomes a problem.

Examples of a stable milestone:

- each few hundred or few thousand applied operations
- the end of an accounting period
- the end of a tenant import
- the end of a durable workflow stage.

## What Your Application Still Owns

Kommander does not create a business snapshot file automatically. It does not serialize your in-memory domain objects.

Your application still decides these items:

- the state that it reconstructs during `OnLogRestored`
- the local snapshot representation, if it keeps one
- the point at which a checkpoint has a meaning for your domain
- the restore time and the WAL growth that are acceptable.

## Related Reading

- [Checkpoints And Compaction](../operations/checkpoints-and-compaction.md)
- [WAL Internals](../internals/wal.md)
- [Compaction Internals](../internals/compaction.md)
