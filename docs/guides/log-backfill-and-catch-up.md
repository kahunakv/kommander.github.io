# Log Backfill And Catch-Up

Backfill brings a node that fell behind back up to date. It needs no manual copy of data, and it leaves no gaps in the log. It also lets a new learner catch up before it becomes a voter.

Backfill is automatic and on by default (`BackfillEnabled = true`). You do not call it, and you usually do not tune it. Read this page when a follower or a new learner doesn't catch up with the leader, for example when a join takes a long time. Read it also before you change the backfill settings. If compaction already removed the entries that a follower needs, backfill cannot help. Kommander then uses [Snapshot Installation](../operations/snapshot-installation.md).

Followers can fall behind, for example when they are paused or when they join as new learners. Normal live replication handles small delays. Backfill handles larger gaps.

## How It Works

A follower log must stay contiguous and consistent with the leader.

If the leader has committed entries `1..10` and a follower only has `1..3`, the leader cannot simply send entry `10`. That would leave a hole from `4..9`.

Two terms appear throughout this page.

- **Anchor:** the log position that a batch attaches to. The leader names the entry just before the batch, and the follower checks that it has that entry.
- **Frontier:** how far along the log a follower has progressed.

Backfill fills the missing range in bounded chunks.

1. The leader detects that a follower is behind.
2. It reads a slice of missing committed entries from its WAL.
3. It sends that slice with an anchor.
4. The follower appends the slice only if the anchor matches.
5. The process repeats until the follower is close enough for normal live replication.

```mermaid
sequenceDiagram
  participant L as Leader
  participant W as Leader WAL
  participant F as Follower
  Note over L: follower lag exceeds BackfillThreshold
  loop until the follower is close enough for live replication
    L->>W: read a slice of missing committed entries
    W-->>L: up to MaxBackfillEntriesPerRound and MaxBackfillBytesPerRound
    L->>F: batch with PrevLogIndex, PrevLogTerm, entries
    alt anchor matches
      F->>F: append, replace any divergent uncommitted tail
      F-->>L: success ack with ProtocolFrontier and DurableFrontier
    else anchor missing
      F-->>L: LogMismatch
      Note over L: back up and retry from an earlier point
    end
  end
```

## Live Replication vs Backfill

Kommander has two replication paths.

| Path | Used when | Log matching anchor | Bound |
| --- | --- | --- | --- |
| Live replication | A follower is keeping up with current traffic. | No. `PrevLogIndex = 0`. | Ordinary replication traffic, for example proposals and commits. |
| Backfill | A follower lags by more than `BackfillThreshold`. | Yes. Uses `PrevLogIndex` and `PrevLogTerm`. | Up to `MaxBackfillEntriesPerRound` entries and `MaxBackfillBytesPerRound` payload bytes per round. |

The live path is intentionally not anchored. A slightly slow follower may not have the latest anchor yet. An anchor check on the live path would reject its appends outside the backfill recovery loop, and that can stall proposals.

The backfill path is anchored because its job is specifically to repair missing history and replace divergent uncommitted tails.

## Detecting Lag

The leader tracks follower progress.

When a follower is behind the leader's committed index by more than `BackfillThreshold`, the leader starts sending bounded backfill rounds.

`BackfillThreshold` is not a disable switch. It controls the actively-behind trigger. However, a follower can need backfill below the threshold, for example after a crash that lost entries, or when a small gap remains after writes stop. Set `BackfillEnabled = false` only when a deployment intentionally does not want Kommander to catch lagging followers up through log shipping or snapshot fallback.

You can inspect the observed follower lag with `GetFollowerLagAsync`.

```csharp
long? lag = await raft.GetFollowerLagAsync(
    partitionId: 1,
    followerEndpoint: "node-b:7000"
);
```

`null` means the local node does not have a recorded lag value for that follower and partition.

For richer diagnostics, read the leader's last follower progress snapshot.

```csharp
RaftFollowerProgress? progress = raft.GetFollowerProgress(
    partitionId: 1,
    followerEndpoint: "node-b:7000"
);
```

Follower acknowledgements carry both a protocol frontier and a durable frontier. `ProtocolFrontier` is the gap-aware commit frontier the follower has accepted at the Raft protocol level. `DurableFrontier` is the point the follower has actually written through locally. This matters during disk stalls. A follower can know about a higher commit point while its WAL write is pending. Leaders use the durable frontier for retention decisions. This means that compaction does not remove the log range that the follower needs when its disk answers.

The result of `GetFollowerProgress` also has these fields.

- `WalStallMs` and `WalStalled`.
- The leader commit index at the time of the report.
- A monotonic report timestamp.

Treat `null` as unknown. It usually means this node is not the partition leader or has not heard from that follower in the current leadership term.

Leaders also expose refusal diagnostics through `GetBackfillStatuses`.

```csharp
IReadOnlyList<RaftBackfillStatus> statuses =
    raft.GetBackfillStatuses(partitionId);
```

An entry means that the leader can't safely send an anchored batch to that follower. No committed entry exists at the follower's anchor. The fields `AnchorIndex`, `FirstAvailableIndex`, and `LastCheckpoint` help you separate two cases.

- the anchor sits in an unresolved proposed range that must be repaired before backfill can continue
- compaction removed the follower's next needed entry, and the follower needs snapshot installation.

This is diagnostic only. It is a point-in-time leader-side view and should not be used as a correctness gate.

## Anchored Backfill

A backfill batch has three parts.

- `PrevLogIndex`
- `PrevLogTerm`
- the missing committed entries after that index.

The follower checks:

"Do I already have the entry at `PrevLogIndex` with term `PrevLogTerm`?"

If yes, it appends the batch. If it has an uncommitted divergent tail after that anchor, the tail is truncated and replaced by the leader's entries.

If no, the follower answers `LogMismatch`. The leader backs up and retries from an earlier point.

A follower can also report `LogMismatch` from a heartbeat when it detects a stable presence gap in its log. The report is debounced: the same anchor must remain stuck across consecutive heartbeats before the follower asks the leader for anchored repair. That avoids noisy backfill during ordinary in-flight repairs.

## Bounded Rounds

Backfill is intentionally bounded by `MaxBackfillEntriesPerRound` and `MaxBackfillBytesPerRound`.

These bounds stop one slow follower from forcing the leader to read and ship a huge amount of WAL history in one operation. The byte bound matters when log entries are large. An entry-count limit alone can materialize a very large batch. Kommander always allows one entry through, even if that single entry is larger than the byte limit. This means that an oversized command does not block convergence forever.

Large catch-ups happen across multiple rounds while normal replication and heartbeat traffic continue.

## No-Progress Pacing

A follower can acknowledge a backfill batch, and its committed frontier might not advance. For example, it may have accepted duplicate entries but miss the commit marker or a lower anchor that makes the range contiguous.

Kommander treats that as a no-progress episode only after a later success acknowledgement proves the frontier did not move. It then backs off before sending the same kind of batch again.

- the pause starts around `HeartbeatInterval`
- it doubles each time the follower proves no progress again
- it is capped by `BackfillNoProgressPauseCap`
- a real frontier advance resets the pause.

After `BackfillNoProgressAnchorFallbackShips` fruitless ships, the leader stops anchoring the next repair at `nextIndex` and anchors at the follower's reported committed frontier instead. Anchoring lower may resend idempotent entries, but it is safer than repeatedly anchoring above the entry the follower actually needs.

## Shared Backfill Reads

When several followers are behind at the same anchor in one heartbeat round, the leader reads that missing range from the WAL once and fans the same immutable batch out to each follower.

For gRPC, the encoded form is also shared for the round. This reduces repeated work when a group of learners or restarted followers catches up from the same point, for example repeated WAL reads and Protobuf encoding.

The cache is intentionally short-lived. It exists only for the current heartbeat round. This means that later commits or compaction don't need to invalidate it.

Empty reads are shared too. If the leader has compacted past a requested range, the followers that wait at that anchor can move to the snapshot decision after one shared empty WAL read.

## Compaction Floor And Snapshot Repair

Backfill can send only the entries that the leader has retained.

Automatic compaction removes older log history below committed checkpoints. That creates a compaction floor: the earliest retained log index.

An anchor below the floor does not by itself need a snapshot. If the leader has retained the follower's next needed entry, the leader ships from there, even though compaction removed the entry under it. If the follower's latest report shows that a refused anchor was only out of date, the leader anchors at the newer position in the next round. Snapshot rescue starts only when the leader cannot produce the committed entries that would make the follower contiguous.

If a follower needs entries that the leader no longer has, the runtime falls through to snapshot installation when the relevant transfer hook is registered. If snapshot transfer can't proceed or fails repeatedly, inspect `GetSnapshotStatuses(partitionId)`.

```mermaid
flowchart TD
  behind(["Follower needs repair"]) --> retained{"Leader still has the committed entries that make the follower contiguous?"}
  retained -- yes --> backfill["Anchored backfill from the retained log"]
  retained -- no --> hook{"Transfer hook registered?"}
  hook -- yes --> snapshot["Snapshot installation"]
  hook -- no --> stuck["Follower stays behind, inspect GetSnapshotStatuses"]
  snapshot -- "close the new gap" --> backfill
```

A successful snapshot can leave the follower behind by the entries that commit while the snapshot moves from the leader to the follower. The follower closes that new gap from the retained log. During this period, its reported frontiers can appear stationary. For this reason, `BackfillSeededCatchUpGraceCap` delays only the no-progress probe's decision to start another snapshot. A backfill that is genuinely below the compaction floor escalates immediately. The grace doesn't delay an application-requested reseed.

Kommander does not escalate to a snapshot just because one repair batch was anchored below the retained floor. The follower's reports can show that it is committed and durable through the leader's last checkpoint. In that case, a snapshot would only resend state that the follower already covers, and the leader repairs from the retained log entries above the checkpoint.

This matters for dynamic membership and for replica placement. A new learner in a heavily compacted cluster can need a snapshot, and each snapshot needs a transfer hook.

- `IRaftSystemStateTransfer` for the application state on partition `0`.
- `IRaftPartitionStateTransfer` for the whole state of a user partition. This is the preferred hook for catch-up.
- `IRaftStateMachineTransfer` as the fallback for a user partition when `IRaftPartitionStateTransfer` is not registered.

See [Snapshot Installation](../operations/snapshot-installation.md#implement-the-partition-state-transfer) for the contract of each hook.

## Durable-Write Stalls

Backfill and snapshot transfer pause when an acknowledgement from the follower shows that its WAL write is stalled past `WalStallWarnThreshold`. A stalled disk can't apply entry-carrying backfill or install a snapshot yet. More bytes would mostly increase memory and retry pressure.

Heartbeats continue during the stall. Compaction doesn't go past the follower's reported durable frontier, within `CompactionLiveReplicaLagBudget`. Once the follower's WAL answers, ordinary backfill can resume from the retained log. Watch these metrics.

- `raft.wal.oldest_pending_write_age_ms` on the stalled node
- `raft.backfill.wal_stall_pauses_total` on the leader
- `raft.snapshot.transfers_deferred_wal_stall_total` if the follower is below the compaction floor.

## Contiguous Delivery

Kommander delivers committed entries to application callbacks in log order.

If a follower sees a committed entry above a missing retained index, it withholds the later entry and waits for backfill to repair the gap. It does not skip forward and permanently lose the missing callback.

If the missing index is at or below the checkpoint floor, the gap is treated as compacted history. Snapshot installation seeds the checkpoint boundary, and delivery resumes after that boundary.

## Application-Requested Reseed

Sometimes the Raft log can look complete while the application projection is not usable. Examples include an application import bug, a local projection directory that was deleted, or an external store that lost state independently of Kommander's WAL.

In that case, the follower can ask the current leader to reseed it with a forced snapshot.

```csharp
raft.SetCandidacyWithheld(partitionId, withheld: true);

RaftOperationStatus status =
    await raft.RequestReseedAsync(partitionId, cancellationToken);

if (status != RaftOperationStatus.Success)
{
    // NodeIsNotLeader: this node leads the partition. It must give up leadership first.
    // Errored: no leader is known, or this node does not host the partition.
    logger.LogWarning("Reseed of partition {Partition} not requested: {Status}", partitionId, status);
}
```

`Success` means that Kommander sent the request and applies are on hold. It does not mean that the snapshot arrived. Register `IRaftPartitionStateTransfer` on all nodes, and watch its `ImportPartitionState` to see the install.

`RequestReseedAsync` is called on the replica that needs repair. Delivery of committed application entries for that partition stops at once, and the replica asks the leader to commit a fresh checkpoint newer than the request. The leader then sends a forced snapshot. The receiver imports that snapshot even when its WAL boundary already appears to cover the requested index. The purpose of a reseed is to repair application state, which can be broken even when the Raft log is complete.

`SetCandidacyWithheld` is the companion safety switch. While candidacy is withheld, the replica doesn't campaign, and it ignores leadership-transfer suggestions that target it. It votes and replicates as usual, and it applies entries again once the reseed completes. The flag is in memory and per node. This means that it resets at a restart. It does not step down a replica that already leads. Release the flag after the application confirms that the imported state is healthy.

```csharp
raft.SetCandidacyWithheld(partitionId, withheld: false);
```

The reseed hold is bounded by `ReseedRequestTimeout`. If the leader cannot commit and ship the fresh snapshot before the timeout, the follower resumes local delivery and may request reseed again.

```mermaid
sequenceDiagram
  participant App as Application
  participant R as Replica that needs repair
  participant L as Partition leader
  App->>R: SetCandidacyWithheld(partitionId, true)
  App->>R: RequestReseedAsync(partitionId)
  Note over R: holds committed application delivery
  R->>L: reseed request
  R-->>App: Success, request sent
  L->>L: commit a checkpoint newer than the request
  L->>R: forced snapshot
  Note over R: imports the snapshot, delivery resumes above its boundary
  App->>App: confirm the imported state is healthy
  App->>R: SetCandidacyWithheld(partitionId, false)
```

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `BackfillEnabled` | `true` | Master switch for leader-driven backfill and snapshot fallback. `false` leaves lagging followers stale unless another path catches them up. |
| `BackfillThreshold` | `10` | Follower lag must exceed this before the actively-behind backfill trigger starts. Smaller values start active backfill earlier. |
| `FollowerSaturationBackoff` | `1 s` | Pause entry-carrying backfill to a follower after the follower signals WAL saturation. Heartbeats continue. |
| `MaxBackfillEntriesPerRound` | `128` | Maximum committed entries sent in one backfill round. Larger values catch up faster but send larger batches. |
| `MaxBackfillBytesPerRound` | `4 MiB` | Maximum log-payload bytes materialized for one backfill batch. If a single entry exceeds the limit, that one entry is sent. |
| `BackfillNoProgressPauseCap` | `30 s` | Maximum pause between fruitless backfill batches to the same follower. |
| `BackfillNoProgressAnchorFallbackShips` | `2` | Number of fruitless ships before the next repair anchors at the follower's reported commit frontier. Values at or below `0` disable this fallback. |
| `BackfillSeededCatchUpGraceCap` | `3 min` | Maximum grace after snapshot seeding before no-progress detection can offer the follower another snapshot. `TimeSpan.Zero` disables the grace. |
| `WalStallWarnThreshold` | `500 ms` | Pending WAL-write age at which a follower's ack is treated as a durable-write stall for backfill and snapshot transfer decisions. |
| `CompactionLiveReplicaLagBudget` | `1000000` | Minimum retained below-checkpoint entry depth for a lagging replica. |
| `CompactionLiveReplicaLagWindow` | `3 min` | Recent commit window that raises retention as the write rate rises. |
| `CompactionLiveReplicaLagCap` | `10000000` | Maximum entry budget contributed by the rate-sensitive window. |
| `CompactionSilentPeerRetentionWindow` | `2 min` | Bounded retention window for a peer that stopped answering. |
| `ReseedRequestTimeout` | `3 min` | Bound for follower-requested forced reseed snapshots. Expiry releases held applies and allows another request later. |

Compaction settings also affect catch-up indirectly.

- `CompactEveryOperations`
- `CompactNumberEntries`
- `MaxEntriesPerCompaction`.

More aggressive compaction can make snapshot repair more likely for far-behind followers.

## Operational Notes

- Small follower delays should settle through live replication.
- Persistent lag beyond `BackfillThreshold` should trigger backfill.
- A very high `BackfillThreshold` doesn't disable all repair paths. Use `BackfillEnabled = false` for that.
- If lag does not shrink, inspect the WAL read latency and the transport failures. Check the follower health too.
- If lag is stuck but the leader is not busy, check `raft.backfill.no_progress_pauses_total`. This counter means that Kommander paces duplicate backfill work. The follower acknowledges that work, but its frontier doesn't advance.
- If a follower has a durable-write stall, Kommander pauses entry-carrying backfill and snapshot transfer until the WAL answers. Check `raft.wal.oldest_pending_write_age_ms` on the follower before raising catch-up limits.
- If `GetBackfillStatuses(partitionId)` is not empty for a long time, compare `LastCheckpoint` with `FirstAvailableIndex` to decide whether you are waiting on unresolved proposed entries or need snapshot repair.
- If `GetSnapshotStatuses(partitionId)` is not empty for a long time, the follower likely needs state below the retained WAL floor and snapshot repair is stuck or retrying.
- If the WAL is caught up but the application projection is missing or untrusted, withhold candidacy and call `RequestReseedAsync` on that replica. Normal backfill can't repair the projection.
- If several learners join at once, shared backfill reads reduce leader-side storage and encoding work. `MaxBackfillEntriesPerRound` controls the per-round catch-up size in all cases.
- For learner promotion, lag must stay within `LearnerPromotionLag` for `LearnerPromotionStableWindow`.

## Related Reading

- [Dynamic Cluster Membership](./dynamic-cluster-membership.md)
- [Snapshot Installation](../operations/snapshot-installation.md)
- [Configuration](../reference/configuration.md)
- [WAL Internals](../internals/wal.md)
- [Compaction Internals](../internals/compaction.md)
