# Partition Quiescence

Partition quiescence reduces the heartbeat traffic of idle partitions.

In normal Raft, a leader sends periodic heartbeats to every follower, for every partition that it leads. That behavior is useful while a partition is active. It is expensive when a cluster has many idle partitions.

Quiescence lets an idle partition become quiet. The partition keeps safe failover. With the default `EnableCheckQuorum`, a quiet leader still sends occasional heartbeat rounds, so idle traffic falls but does not stop. See [Check-Quorum Probes](#check-quorum-probes).

Quiescence is on by default (`EnableQuiescence = true`). You do not need to do anything to use it. Read this page to understand why an idle partition sends fewer heartbeats, or to tune when a partition becomes quiet.

Quiescence depends on [SWIM failure detection](./swim-failure-detection.md). If you turn SWIM off (a `PingInterval` of zero or less), you must also set `EnableQuiescence = false`. Otherwise, Kommander rejects the configuration.

## What Quiescence Does

A partition leader can find that a partition was idle for a sufficient time. The leader then sends a quiesce marker to the followers. After that, it stops the periodic heartbeats for that partition, apart from the [check-quorum probes](#check-quorum-probes).

A follower that receives the marker changes its behavior. It no longer treats a missing heartbeat for that partition as a reason to start an election. Instead, it uses SWIM node liveness to decide if the node of the leader is still alive. SWIM is the failure detector of Kommander.

The leader keeps its leadership while the partition is quiet.

For the failure detector itself, see [SWIM Failure Detection](./swim-failure-detection.md).

## Idle Heartbeat Cost

Without quiescence, every partition sends a heartbeat at each `HeartbeatInterval`, and the heartbeat traffic grows with the node count and the partition count. A cluster with many idle partitions then spends network work and CPU work on traffic that carries no application data.

With quiescence, followers watch node liveness through SWIM, which runs once per node, not once per partition. Leaders replace the periodic heartbeats with check-quorum probes.

For the CPU side and the timer side of scaling with many partitions, see [Partition Scaling](../operations/partition-scaling.md).

## How A Partition Quiesces

A leader can quiesce a partition when all of these conditions are true:

- `EnableQuiescence` is `true`.
- The partition is not already quiesced.
- There are no unresolved proposals. Completed proposals retained for ticket lookup do not keep the partition active.
- Every peer is at the leader's committed frontier.
- The idle time of the partition is more than `QuiesceAfter`.

The leader then sends an `AppendLogs` message with `Quiesce = true`. Each follower sets its local quiesced flag for that partition.

Quiescence is local runtime state. It is not a replicated application log entry. It does not change the quorum math.

## How A Partition Wakes Up

Each real write wakes the partition.

On the leader, the sequence is:

1. A client proposal arrives.
2. The leader clears the local quiesced state.
3. The runtime replicates the entry in the normal way.
4. The periodic heartbeats start again.

On a follower, any normal append with `Quiesce = false` clears the quiesced state.

The burst of writes ends. The partition can quiesce again when its idle time is more than `QuiesceAfter`.

Writes are not the only wake path. A quiesced leader also wakes for:

- a peer that falls behind, or a new peer with no recorded progress
- a `ConfirmLeadershipAsync` round, which sends a forced heartbeat
- a check-quorum probe
- a leadership transfer
- a pre-vote from a committed member, which means that the member cannot see this leader. A restarted follower is the common case.

A quiesced follower also wakes when SWIM reports the leader's node as `Suspect` or `Dead`, and when the leader is no longer a peer of this partition's range.

```mermaid
sequenceDiagram
  participant C as Client
  participant L as Partition leader
  participant F as Followers
  Note over L: idle for more than QuiesceAfter, no unresolved proposals, peers caught up
  L->>F: AppendLogs with Quiesce = true
  Note over F: set the local quiesced flag
  Note over L,F: no periodic heartbeats for this partition
  opt EnableCheckQuorum on, majority silent for half of CheckQuorumWindow
    L->>F: forced heartbeat with Quiesce = false
    F-->>L: acknowledgement
    L->>F: new quiesce marker once the conditions hold again
  end
  C->>L: proposal
  Note over L: clear the local quiesced state
  L->>F: normal append with Quiesce = false
  Note over F: clear the quiesced state
  Note over L,F: periodic heartbeats start again
```

## Check-Quorum Probes

Check quorum makes a leader step down when it loses contact with a majority of voters. An isolated leader then cannot keep accepting writes that never commit. `EnableCheckQuorum` is on by default, and it limits what quiescence saves.

A quiesced leader receives no acknowledgements, so Kommander does not trust its silence for long. When a majority of voters has been silent for half of `CheckQuorumWindow`, the leader wakes and sends one forced heartbeat round. That round also wakes the followers, because it carries `Quiesce = false`.

- If a majority answers, the partition quiesces again once the quiesce conditions hold. The leader sends a new marker, and the cycle repeats while the partition stays idle.
- If no majority answers by the full window, the leader steps down.

By default, `CheckQuorumWindow` equals `StartElectionTimeout`. So the window is `2 s`, and the probe starts after `1 s` of silence. For comparison, the default `HeartbeatInterval` is `500 ms`. Expect a smaller saving than "no heartbeats" suggests. Compare `raft.heartbeats_sent_total` with and without your idle workload instead of assuming a number. That counter includes the forced rounds, but not the quiesce markers.

:::warning Safety option
Do not turn off `EnableCheckQuorum` to save idle traffic. With it off, a quiesced leader does go silent. But a leader that lost contact with its voters then does not step down on its own. It keeps accepting writes that can never commit until it learns of a newer term. That is the two-leader window behind lost acknowledged writes.
:::

## Failover While Quiesced

A quiesced follower does not use the election timeout of that partition while the node of the leader is still `Alive`.

Instead, the follower watches the SWIM node state:

- `Alive`: the follower stays quiet.
- `Suspect` or `Dead`: the follower leaves the quiesced state and starts the normal pre-vote path and election path.

The follower does the same if the leader's node stays `Alive` but no longer hosts this partition's range, for example after placement removes the leader's replica.

```mermaid
stateDiagram-v2
  state "Following with heartbeats" as Following
  state "Quiesced follower" as Quiesced
  state "Pre-vote and election" as Election
  Following --> Quiesced : quiesce marker
  Quiesced --> Following : append with Quiesce = false
  Quiesced --> Quiesced : SWIM says leader node Alive
  Quiesced --> Election : SWIM says leader node Suspect or Dead
  Quiesced --> Election : leader left the range
  Following --> Election : election timeout, no heartbeat
```

The failover starts at `Suspect`, not at `Dead`, so it does not wait for `SuspicionTimeout`. One `PingInterval` is the best case. Each node probes one random peer per round, so a follower may not probe the leader's node right away. A failed probe then waits up to one `PingTimeout` for the direct ping and one for the relays. A follower that does not probe the node itself learns of the suspicion through gossip, on the `GossipInterval` timer.

## Timing Requirements

Quiescence depends on SWIM.

Kommander validates these conditions when `EnableQuiescence = true`:

- `PingInterval > 0`
- `PingInterval < StartElectionTimeout`.

With SWIM disabled, a quiesced follower has no signal that the node of the leader died. With a `PingInterval` that is too high, the failover of a quiesced partition is slower than the ordinary election timeout.

The defaults are valid:

- `EnableQuiescence = true`
- `QuiesceAfter = 1500 ms`
- `PingInterval = 1 s`
- `StartElectionTimeout = 2000 ms`.

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `EnableQuiescence` | `true` | Enables quiescence for idle partitions. Set it to `false` to keep the classic heartbeat of each partition at every interval. |
| `QuiesceAfter` | `1500 ms` | The idle time with no unresolved proposals and every peer caught up before the leader sends a quiesce marker and stops the periodic heartbeats. |
| `EnableCheckQuorum` | `true` | **Safety option.** Makes a leader step down when it loses contact with a majority. A quiesced leader then sends [probes](#check-quorum-probes) and stays in the hot set. |
| `PingInterval` | `1 s` | The SWIM probe cadence. It must be more than `0` and less than `StartElectionTimeout` when quiescence is enabled. |
| `SuspicionTimeout` | `5 s` | The time from `Suspect` to `Dead`. Quiesced failover starts at `Suspect`. Therefore, this value does not gate the quiesced failover latency directly. |
| `StartElectionTimeout` | `2000 ms` | The lower bound of the election timeout. `PingInterval` must be below this value while quiescence is enabled. |

## Operational Notes

- Quiescence is useful when you run many partitions and many of them are idle.
- A quiesced partition must wake immediately when a write arrives.
- A node can stay SWIM-alive while one partition executor stops its progress. Quiesced followers can then fail to elect a replacement for that partition. This is a known limit of node-level liveness for the suppression of idle partitions.
- Set `EnableQuiescence = false` in a test or a deployment where you disable SWIM with `PingInterval = 0`.

## Related Reading

- [Dynamic Cluster Membership](./dynamic-cluster-membership.md)
- [Partition Scaling](../operations/partition-scaling.md)
- [SWIM Failure Detection](./swim-failure-detection.md)
- [Leader Election Internals](../internals/leader-election.md)
- [Configuration](../reference/configuration.md)
