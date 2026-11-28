# Dynamic Cluster Membership

Use dynamic membership to change the nodes of a live cluster. You can add a node for more capacity, remove a node for maintenance, or replace a node that failed. The other nodes continue to serve, and the quorum is safe during each change.

Membership changes are always available. You do not enable them. A new node calls `JoinCluster` with seed endpoints or with discovery. A node that leaves calls `LeaveCluster` or `RequestLeaveAsync`. Kommander does the rest.

- A new node starts as a non-voting learner. It does not count toward the quorum.
- The learner receives the data that it is missing and catches up.
- The leader promotes the learner to a voter after its lag is small for long enough.
- A node can leave gracefully. Kommander commits its removal from the roster.
- Kommander evicts a node that is dead for too long. The failure detector is on by default, and all the built-in transports support it. The system-partition leader removes a `Dead` member after `DeadMemberEvictionGrace` (default 10 minutes).

Read this page before you add or remove nodes in production, or when a new node isn't promoted from learner.

## The Committed Roster

The authoritative cluster roster is stored on the system partition, partition `0`.

The roster is a committed Raft record. Discovery results and gossip do not change it. Gossip is the exchange of membership messages between nodes.

The committed roster decides the quorum and the voters.

- Kommander computes the quorum from the committed roster.
- A learner does not count toward the quorum.
- Discovery helps a node find the contact points. It does not define the live membership.
- Gossip can spread the roster faster. It does not decide the nodes that can vote.
- A node doesn't accept an append-log RPC or a snapshot RPC from an endpoint outside the committed roster. The one exception is an endpoint that is already the accepted leader of that term.

## Member Roles

Each member has one of four roles.

- `Learner`: The member receives the replication. It does not vote. It cannot win an election.
- `Voter`: The member counts toward the quorum. It takes a full part in the elections.
- `Leaving`: This is a committed decommission state for a drain-first leave. The node stops its campaigns. The peer lists continue to include it. This means that the evacuation can catch up from it. It can return to `Voter` if the drain cannot finish.
- `NotMember`: `LocalRole` returns this role locally when the committed roster does not contain the node.

The diagram shows the typical lifecycle.

```mermaid
stateDiagram-v2
  state "Removed (NotMember)" as Removed
  [*] --> Learner : AddMember commits
  Learner --> Voter : lag within LearnerPromotionLag for LearnerPromotionStableWindow
  Voter --> Leaving : drain-first RequestLeaveAsync
  Leaving --> Voter : DrainTimedOut
  Leaving --> Removed : RemoveMember commits
  Voter --> Removed : RemoveMember commits (leave or Dead eviction)
  Learner --> Removed : failed join cleanup
  Removed --> Learner : EnableAutoRejoin
```

## Public API

`IRaft` gives the primary membership methods.

```csharp
ClusterMembership roster = raft.GetMembership();
ClusterMemberRole role = raft.LocalRole;

raft.OnMembershipChanged += membership =>
{
    Console.WriteLine($"Roster version: {membership.MembershipVersion}");
};
```

| Type | Properties |
| --- | --- |
| `ClusterMembership` | `MembershipVersion`, `Members`, `Departures` |
| `ClusterMember` | `Endpoint`, `NodeId`, `Role`, `JoinedVersion` |

`MembershipVersion` is the monotonic version of the roster. Each committed membership change increments it, for example an add or a remove.

## Watch The Membership Changes

Use `OnMembershipChanged` when your application must observe the roster changes. This is useful for logs or metrics.

```csharp
raft.OnMembershipChanged += membership =>
{
    foreach (ClusterMember member in membership.Members)
        Console.WriteLine($"{member.Endpoint} -> {member.Role}");
};
```

The callback has three important properties.

- The callback receives a snapshot of the full roster.
- It fires when this node advances to a newer committed membership version.
- Each handler must stay fast. It must not block the loop of the system coordinator.

## Join A Cluster

You can join through discovery. You can also join through explicit seed endpoints.

This example joins with seeds.

```csharp
using CancellationTokenSource joinTimeout = new(TimeSpan.FromSeconds(30));

await raft.JoinCluster(
    seeds: ["node-a:7000", "node-b:7000", "node-c:7000"],
    cancellationToken: joinTimeout.Token
);
```

This example joins with discovery.

```csharp
using CancellationTokenSource joinTimeout = new(TimeSpan.FromSeconds(30));

await raft.JoinCluster(joinTimeout.Token);
```

The join has four steps.

1. The existing cluster commits `AddMember` for the new endpoint.
2. The new node enters as a `Learner`.
3. The leader replicates the state to it.
4. The leader promotes it to `Voter` after it is caught up for long enough.

```mermaid
sequenceDiagram
  participant N as New node
  participant S as System-partition leader
  participant L as Partition leaders
  N->>S: JoinCluster (seeds or discovery)
  S->>S: commit AddMember on partition 0
  Note over N: Learner, no vote
  L->>N: backfill or snapshot installation
  N-->>L: acknowledgements, lag shrinks
  Note over S: lag within LearnerPromotionLag for LearnerPromotionStableWindow
  S->>S: commit promotion to Voter
  S-->>N: committed roster names N as Voter
  Note over N: JoinCluster returns
```

`JoinCluster(...)` does not return when the cluster only knows the node. It waits for the node to become a committed voter.

Two configuration deadlines cover different failure modes.

| Property | Default | Description |
| --- | ---: | --- |
| `JoinTimeout` | `60 s` | Bounds seed admission and the initial partition-map assembly. |
| `JoinPromotionStallTimeout` | `5 min` | Bounds how long a learner may show no catch-up progress while it waits for promotion. |

Promotion is deliberately progress-aware. Catching up a node can take longer than a fixed deadline when it needs a large snapshot. However, the join continues while it makes progress, for example while a partition frontier advances or snapshot chunks arrive. A cancellation token from the caller can stop any phase earlier.

If a seed join fails after the cluster admitted the learner, Kommander asks the system-partition leader to remove it before throwing. This prevents a failed join from leaving a permanently stalled learner in the committed roster. If that cleanup cannot be acknowledged, Kommander logs a warning and an operator should inspect the roster.

## Graceful Leave And Decommission

A node can leave with this call.

```csharp
await raft.LeaveCluster(dispose: true);
```

`LeaveCluster` is the helper for a shutdown. It has three steps.

1. The node stops its campaigns immediately. This is a local step, separate from the committed `Leaving` role above.
2. It tries to commit `RemoveMember(self)` on partition `0`.
3. The node shuts down, whether or not that commit succeeded.

The node can be the system-partition leader. It then removes itself under the old quorum. After that, it steps down.

`LeaveCluster` does not tell you if the removal committed. When you need to know, use `RequestLeaveAsync`.

For a controlled decommission, use `RequestLeaveAsync` first.

```csharp
LeaveClusterResult result = await raft.RequestLeaveAsync(cancellationToken);

if (result.Left)
    await raft.LeaveCluster(dispose: true, cancellationToken);
```

`RequestLeaveAsync` asks the cluster to remove the local node from the committed roster. It does not stop the node. An operator or a host service can then examine the result before the end of the process.

`RequestLeaveAsync` uses a drain-first decommission in one case. That case needs `EnablePlacementRebalancer = true` and a committed partition map that names the leaving node. Otherwise, Kommander removes the member directly. With placement in use, you must then repair its replicas yourself. The drain has five steps.

1. The cluster commits the member role as `Leaving`.
2. The placement passes add replacement replicas on the nodes that stay.
3. The learners catch up. The cluster promotes them.
4. Kommander removes the replicas on the leaving node.
5. The final `RemoveMember` commits when no active range names the leaving node.

```mermaid
sequenceDiagram
  participant N as Leaving node
  participant S as System-partition leader
  participant R as Remaining nodes
  N->>S: RequestLeaveAsync
  S->>S: commit role Leaving
  Note over N: stops campaigns, stays a replication source
  S->>R: placement pass adds replacement learners
  N-)R: replication during the drain
  alt drain finishes
    S->>S: promote the caught-up learners
    S->>N: remove the replicas on the leaving node
    S->>S: commit RemoveMember, no active range names N
    S-->>N: Committed, Drained = true
  else DecommissionDrainTimeout expires
    S->>S: role returns to Voter
    S-->>N: DrainTimedOut
  end
```

With this sequence, no partition loses durability during a planned removal. The leaving node is available as a replication source during the drain. Kommander stops its campaigns while its committed role is `Leaving`.

`RequestLeaveAsync` returns one of these results.

- `Committed`: Kommander removed the node from the roster.
- `NotAMember`: The roster did not contain the node.
- `RefusedInsufficientVoters`: After the removal, the cluster would have zero voters.
- `RefusedDrainInProgress`: Another member drains now. Retry after that drain ends.
- `NotInitialized`: The local node doesn't have a committed roster to leave yet.
- `NoLeader`: Kommander could not resolve the system-partition leader.
- `Timeout`: The cancellation token or the deadline of the caller bounded the request. The removal can have committed. Read the roster again before you decide.
- `DrainTimedOut`: The evacuation did not finish before `DecommissionDrainTimeout`. The role returned to `Voter`.
- `Evicted`: The cluster evicted the node as a dead member while the decommission was in progress. The replicas were not fully evacuated. Don't stop the node as if the decommission completed.

`LeaveClusterResult.Left` is true for `Committed` and for `NotAMember`. It is false for `Evicted`. `LeaveClusterResult.Drained` tells you if the evacuation moved all replicas that named the node before the removal. After a refused request or a failed request, the node is a normal participant, or it becomes one again. After a committed removal, it stops its campaigns. Shut it down, or restart it through the normal join path.

An eviction and a requested removal look identical in the member list because the endpoint is absent in both cases. Kommander now records the reason in the committed roster's bounded `Departures` history. A removal requested by the node remains final. An eviction voids the decommission attempt: the request returns `Evicted`, the leave suppression is released, and `EnableAutoRejoin` can admit the still-running node as a learner before promoting it to voter again. Retry the decommission only after the node has rejoined.

When a timed-out drain is confirmed rolled back to `Voter`, Kommander also releases the leave suppression state. The node can campaign normally and, if it is evicted later for an unrelated failure, `EnableAutoRejoin` works as it does for any other voter. If rollback cannot be confirmed, the suppression remains. The original removal can finish later in that case, and the warning in that path requires operator attention.

Only one member can be `Leaving` at a time. Do not use RF 1 for a planned decommission workflow. A range can have the leaving node as its only voter. That range cannot drain safely after a loss of leadership during the drain.

## Automatic Promotion

The promotion from a learner to a voter is automatic.

The leader promotes a learner after two conditions. The learner must stay sufficiently close to the committed log. It must hold that position for a sufficient time. `LearnerPromotionLag` and `LearnerPromotionStableWindow` control the two conditions.

Therefore, the join of a node doesn't harm the quorum availability during its catch-up.

Replica placement also logs a warning when an added learner remains not promotable for `LearnerPromotionStallWarningAfter`, which defaults to 30 seconds. The message identifies the last failed check, for example an unanswered probe or excessive lag. This threshold is diagnostic only and does not force or cancel promotion.

## Catch-Up And Snapshot Repair

Kommander uses bounded log backfill for the catch-up of a learner. Backfill is the transfer of missing committed log entries from the leader.

Backfill works while the learner needs entries above the current compaction floor. The WAL can already compact the history that a learner needs. The WAL is the write-ahead log. The leader then changes to snapshot installation. This needs the relevant application transfer hook.

- A learner catches up from the retained committed log history first.
- `IRaftSystemStateTransfer` can repair the application deltas on partition `0`.
- `IRaftPartitionStateTransfer` repairs the whole state of a user partition. It is the preferred hook for the catch-up of a learner.
- `IRaftStateMachineTransfer` moves a key range during a split. For catch-up, Kommander uses it only when `IRaftPartitionStateTransfer` is not registered.
- A heavily compacted cluster can block a promotion when the necessary transfer hook is missing.
- A join timeout can mean two things. The learner could not catch up from the retained WAL. The learner could not install a snapshot.

See [Log Backfill And Catch-Up](./log-backfill-and-catch-up.md) for the ordinary catch-up of a follower. See [Snapshot Installation](../operations/snapshot-installation.md) for the repair path below the floor.

## Failure Detection And Eviction

Kommander also has a failure detector in the SWIM style. A node that fails a direct ping and an indirect ping through the peers becomes `Suspect`, and then `Dead`. The system-partition leader can then evict it.

For the full liveness model, see [SWIM Failure Detection](./swim-failure-detection.md).

Kommander enables SWIM by default. `PingInterval` defaults to `1 second`.

Set `PingInterval` to `0` or lower only when you want no failure detection. Then also set `EnableQuiescence = false`. A quiesced partition depends on SWIM to detect a dead leader node.

## Transport Support

All three built-in transports support these features.

- the roster commits and the join flow
- the RPCs for a graceful leave
- the remote lag checks for a learner promotion. A promotion then doesn't depend on local observations only.
- snapshot installation, which needs the relevant transfer hook
- the direct SWIM probe and the indirect SWIM probe
- the gossip anti-entropy, and the load reports of the leader balancer.

## Important Status Values

A membership operation can return these statuses.

| Status | Meaning |
| --- | --- |
| `Success` | The membership change committed. |
| `StaleMembership` | The roster changed after the computation of the operation. Read the membership again. Then retry. |
| `ConcurrentMembershipChange` | Another membership change is in flight. Retry after it commits. |
| `InsufficientVoters` | The removal would leave fewer voters than a majority needs, and the cluster would be unavailable. Do not retry. |

## Eviction Races And Auto-Rejoin

The eviction of a dead member is conservative on purpose.

`DeadMemberEvictionGrace` defaults to `10 minutes`. A member can stay `Dead` after that grace period. The system-partition leader then makes one final direct probe before it commits `RemoveMember`. If the endpoint responds, Kommander marks it alive. It then skips the eviction in that pass.

This prevents the eviction of a node that entered the `Dead` state for a short time during a slow restart. That node becomes reachable again before the commit of the removal.

A live node can find that Kommander removed it from the committed roster. With `EnableAutoRejoin = true`, the node starts the join flow again automatically. It enters as a learner. It returns to the voter role after a normal catch-up. Kommander suppresses the auto-rejoin during a requested graceful leave and before the first successful join of the node. If the cluster evicts the node while `RequestLeaveAsync` is active, the committed `Evicted` departure reason cancels that suppression because the requested drain did not complete.

Disable the auto-rejoin only for one operational model. In that model, you remove a live node remotely on purpose. You expect that process to stay outside the cluster while it is up.

## Configuration Settings

[Configuration](../reference/configuration.md) gives the defaults and the operational notes for the primary membership settings in this list.

- `BackfillThreshold`
- `BackfillEnabled`
- `FollowerSaturationBackoff`
- `MaxBackfillEntriesPerRound`
- `JoinTimeout`
- `JoinPromotionStallTimeout`
- `LearnerPromotionLag`
- `LearnerPromotionStableWindow`
- `LearnerPromotionStallWarningAfter`
- `GossipInterval`
- `GossipFanout`
- `PingInterval`
- `PingTimeout`
- `IndirectPingFanout`
- `SuspicionTimeout`
- `DeadMemberEvictionGrace`
- `EnableAutoRejoin`
- `DecommissionDrainTimeout`
- `PlacementPassInterval`
- `EnableQuiescence`
- `QuiesceAfter`

## Practical Advice

- Connect `OnMembershipChanged` to your logs or your metrics. Roster changes are then observable.
- Keep `EnableQuiescence = false` if you disable SWIM with `PingInterval = 0`.
- A learner can stay a learner. Examine the catch-up behavior and the compaction behavior first. Do not assume that the elections are broken.
- Partition `0` is reserved for the system state of Kommander. The membership changes commit there. They do not commit through a user partition.

## Related Reading

- [Creating A Node](./creating-a-node.md)
- [SWIM Failure Detection](./swim-failure-detection.md)
- [Partition Quiescence](./partition-quiescence.md)
- [Configuration](../reference/configuration.md)
- [IRaft API](../reference/iraft-api.md)
- [Adapters](../reference/adapters.md)
