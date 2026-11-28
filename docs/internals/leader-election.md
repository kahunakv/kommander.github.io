# Leader Election Internals

Each partition elects a separate leader. This page explains how a Kommander election works. It covers the timeouts and the pre-vote round. It also covers the repair checks that a new leader makes before it serves the application.

Read this page when you debug frequent leader changes or tune the election timeouts. It also helps you find why a node did not become leader. Elections are automatic. You do not need to start or manage them.

To act on leadership, read other pages. [Leadership Control](../operations/leadership-control.md) shows how to wait for a stable leader. [Leader Balancing](../operations/leader-balancing.md) spreads leaders across the nodes. The timing settings are in [Configuration](../reference/configuration.md).

## Node States

A partition state machine can be in one of three usual Raft roles.

| State | Meaning |
| --- | --- |
| Follower | Processes leader messages and votes for candidates. |
| Candidate | Requests votes after the leader appears unavailable. |
| Leader | Handles proposals and sends heartbeats or append-log messages. |

```mermaid
stateDiagram-v2
    state "Pre-vote round (still Follower)" as PreVote
    [*] --> Follower
    Follower --> PreVote: election timeout, no fresh leader
    PreVote --> Follower: no pre-vote quorum
    PreVote --> Candidate: pre-vote quorum
    Candidate --> Leader: vote quorum
    Candidate --> Follower: VotingTimeout without quorum
    Candidate --> Follower: higher term seen
    Leader --> Follower: higher term seen
    note right of Leader
        Promotion gates run before
        leadership is published
    end note
```

## Heartbeats

Leaders periodically send heartbeats. In Kommander, an empty append-log request acts as the heartbeat path.

Followers measure the time since the last leader contact on the monotonic tick source. They don't use hybrid logical clock timestamps for this. This means that a leader with a clock that is ahead can't delay failover. If the leader is quiet for longer than the election timeout, the follower starts the pre-vote round.

Quiescence changes this, and it is on by default (`EnableQuiescence`). An idle quiesced partition sends no heartbeats. Its followers then ignore the timeout. They start the pre-vote round when SWIM, the node-level failure detector, marks the leader's node as `Suspect` or `Dead`. They also start it when the leader has left the partition's replica set. See [Partition Quiescence](../guides/partition-quiescence.md).

## Election Timeout

Each partition chooses a randomized election timeout between `StartElectionTimeout` and `EndElectionTimeout`.

Randomized timeouts reduce the chance that many followers become candidates at the same time.

When `ElectionTimeoutSeed` is set, a node doesn't use `Random.Shared`. It derives its random sequence from three values.

- The seed.
- The partition id.
- The node id.

That makes election timing reproducible for tests and simulations. The node id matters. If all nodes in a partition shared one sequence, they would retry at the same instant, and the vote would always split.

If an election fails to find quorum, the node returns to follower and draws a new random timeout from the same range. There is no backoff. A growing timeout would push the nodes toward the same upper bound, where they fire together and split the vote again. `StartElectionTimeoutIncrement` and `EndElectionTimeoutIncrement` are on `RaftConfiguration`, but no runtime code reads them. This means that a change to them doesn't do anything.

## PreVote Phase

Kommander implements the Raft pre-vote pattern.

Before a follower increments its term or becomes a candidate, it first does a side-effect-free pre-vote round for `currentTerm + 1`.

During this phase, the follower behaves in four ways.

1. It remains a follower.
2. It does not bump `currentTerm`.
3. It does not record a real vote.
4. It asks peers whether they would vote for it if a real election started.

Peers grant a pre-vote only when all three of these conditions are true.

- They do not consider a current leader fresh.
- The proposed term is not stale.
- The candidate's log is at least as up to date as their own.

Pre-vote requests and replies carry a `PreVote` flag on the vote RPCs so the transport can distinguish probes from real elections.

As a result, an isolated or stale node cannot keep inflating terms and disrupting a healthy leader. If it doesn't get a pre-vote quorum, it never starts a real election.

## Becoming Candidate

Kommander doesn't use a global "am I outdated?" check. Each voter judges the candidate's log when it answers a vote request. This means that a node that is behind fails to reach quorum.

A node does hold back its candidacy in three cases.

- Its oldest WAL write has been unanswered past `WalStallStepDownTimeout`. A stalled disk must not win a term.
- Your application called `SetCandidacyWithheld` because its local state is incomplete.
- Its log has a gap, and it knows a fresher live voter. This deferral stops after 10 rounds. This means that a peer that doesn't campaign can't block the node forever.

A partition quarantined for lost acknowledged entries neither votes nor campaigns. See [Lost Acknowledged Entries](wal.md#lost-acknowledged-entries).

When a follower reaches pre-vote quorum, Kommander promotes it into a real election. The election then has five steps.

1. The node clears the known leader.
2. It increments the term.
3. It votes for itself.
4. It asks peers for votes.
5. It waits for `VotingTimeout`.

If pre-vote does not reach quorum, the node remains a follower and no real election state is mutated.

```mermaid
sequenceDiagram
    participant A as Node A (follower)
    participant B as Node B
    participant C as Node C

    Note over A: election timeout elapsed, term T
    A->>B: RequestVotes PreVote=true, term T+1
    A->>C: RequestVotes PreVote=true, term T+1
    B-->>A: pre-vote granted
    C-->>A: pre-vote granted
    Note over A: pre-vote quorum, becomes Candidate, term T+1, votes for itself
    A->>B: RequestVotes term T+1
    A->>C: RequestVotes term T+1
    B-->>A: vote granted
    Note over A: quorum, promotion gates, then Leader
    A->>B: heartbeat (empty AppendLogs)
    A->>C: heartbeat (empty AppendLogs)
```

## Becoming Leader

A candidate becomes leader when it reaches quorum. After leadership is established, it begins sending heartbeats and can accept proposals for that partition.

The term protects against stale messages. Requests from old leaders or old terms are rejected so an outdated node cannot continue committing work.

## Promotion-Gate Self-Repair

A winner can inherit a log with proposed entries, marker holes, or a divergent tail. Kommander uses promotion gates before it publishes leadership to the application. The gates drain safely committed inherited entries and repair tails that cannot be used by the new leader.

Some repair is destructive: it can truncate an orphaned tail or skip over a gap that no reachable quorum can fill. `SelfRepairPeerDownGrace` delays that destructive self-repair while a voter peer is not alive. This gives a briefly restarted voter time to return with the missing range before the survivors conclude the range is gone.

The default is `30 s`. Set it above the normal restart time for a voter in your environment. However, the grace is bounded. After it expires, Kommander can self-repair so a permanently missing peer does not leave the partition leaderless forever.

## PreVote During Network Partitions

Pre-vote helps most during network partitions and recoveries. For example, a follower becomes isolated while the other two nodes in a three-node cluster continue making progress. If there were no pre-vote, that stale follower could come back with an inflated term and create avoidable election churn. With pre-vote, it probes first, fails to get quorum while isolated, and rejoins as a follower when communication is restored.

## Heartbeat Throttling

Leaders throttle repeated heartbeats with the `RecentHeartbeat` window.

Kommander keys that throttle by both node and partition. One node can host many partitions. A throttle keyed only by node would let one active partition suppress heartbeats for all other partitions on the same follower. That would trigger avoidable elections.

`RecentHeartbeat` is measured with the monotonic tick source. Kommander doesn't subtract hybrid-logical-clock timestamps from peers for it. This means that a skewed peer clock can't freeze heartbeat de-dup and silence the repair path. The configuration must keep `RecentHeartbeat < HeartbeatInterval`; set it to `TimeSpan.Zero` in special test harnesses that intentionally disable the window.
