# Automatic Leader Balancing

Each Kommander user partition is an independent Raft group with its own leader. Each group elects its leader independently. Therefore, one node can lead many more partitions than its peers. The busiest partitions can also collect on one node, even with similar leader counts.

Read this page when one node is busier than its peers because it leads more partitions, or because it leads the hottest partitions. The signs are:

- One node leads more partitions than its peers at all times.
- The leader counts look even, but the hot partitions collect on one node.
- The node-level latency or the queue depth follows the current distribution of leaders.

The optional leader balancer moves leadership across the live voting members in small steps. It balances the leader count first. It then examines the measured partition load. This spreads the work of replication, heartbeats, and proposals. It does not move partition data. It does not change partition ranges.

The balancer is disabled by default. To use it, set `EnableLeaderBalancer = true` on every node. A small cluster with few user partitions can get no benefit, because there are too few leaderships to distribute.

Leadership can move only among the voter replicas of the partition when you enable [replica placement](../guides/replica-placement.md). Placement selects the nodes that host the range. But the balancer plans from the cluster roster and does not know the replica set. It can pick a target that does not host the range. The current leader then refuses that transfer, and the suggestion times out. See [Suggestions Time Out](#suggestions-time-out).

## Enable The Balancer

Enable the balancer on every node. Then every member publishes load reports. Every member can also take part in a consistent way.

```csharp
RaftConfiguration configuration = new()
{
    EnableLeaderBalancer = true
};
```

The default settings are conservative on purpose. Use them before you change the move limits or the timings.

The balancer exchanges reports through membership gossip. Gossip is the exchange of membership messages between nodes. Keep `GossipFanout` above `0`. Use a transport that implements `SendGossip`. The in-memory, gRPC, and REST transports of Kommander support this path.

Size gossip for the cluster. A balance pass needs a fresh report from every live voter, but nodes do not forward reports. Each node sends its own report to `GossipFanout` random peers per round, and the system-partition leader may not be one of them. With the defaults, a three-node cluster is fine: each node has two peers, and `GossipFanout` is `2`, so every round reaches every peer. In a larger cluster, the leader can miss a voter's report for several rounds, and the default `LeaderBalancerReportTtl` of `20 s` covers only four `GossipInterval` rounds of `5 s`. As the cluster grows, raise `GossipFanout` or `LeaderBalancerReportTtl`, or lower `GossipInterval`. A rising `raft.balancer.skipped_passes_total` can show that the current values are too low.

## How The Balancer Works

Partition `0` is the system partition. It coordinates the cluster. Only its current leader runs balance passes. This gives one controller for the full cluster.

Every node reports these items on each gossip round (`GossipInterval`):

- the partitions that it leads now
- the recent leader-side operations per second in the replicated log of each led partition
- the client queue depth and the WAL queue depth, which estimate the pending pressure
- the time that each leadership was stable.

The reports are advisory. They stay in memory. The runtime does not append them to the Raft log. The global view ignores each report that is older than `LeaderBalancerReportTtl`.

The load score of a partition is:

```text
load = LeaderBalancerOpsWeight * log operations/second
     + LeaderBalancerQueueWeight * (client queue depth + WAL queue depth)
```

The log operations per second value is an exponentially weighted moving average (EWMA). It counts the leader-side `ReplicateLogs` path. It smooths short spikes. It still adapts when a partition stays busy or becomes idle. See [Partition Load Signals](../guides/partition-load-signals.md) for the related public accessors.

Each node also reports its recent WAL commit wait. The balancer can use that node-level signal to avoid a degraded storage path. This is disabled by default because it moves leadership away from a node.

## How A Balance Pass Works

The system-partition leader does these steps at each `LeaderBalancerInterval`:

1. It builds a cluster-wide view from the fresh reports.
2. It reconciles the transfers that earlier passes suggested.
3. It skips the pass if a fresh report from any live voter is missing.
4. It plans a limited set of useful moves.
5. It asks the current leader of each partition to transfer leadership to the selected target.

The controller sends suggestions, because only the current leader of a partition can transfer that partition safely. The recipient makes three checks before it uses the normal Raft transfer path for leadership. It confirms that it still leads the partition. It confirms that the partition is eligible. It confirms that the target is a live voter in the cluster roster. The recipient ignores each stale or invalid suggestion. The transfer itself refuses a target that is not a peer of the partition, which is the check that enforces replica placement.

The controller does not block during a transfer. A later report confirms if the target became the leader. The controller clears each suggestion that times out. It can select that partition again after the cooldown.

```mermaid
sequenceDiagram
    participant N as Every node
    participant C as Partition 0 leader
    participant L as Current partition leader
    participant T as Target voter
    loop every GossipInterval
        N-)C: own report to GossipFanout random peers, which may include this leader
    end
    Note over C: every LeaderBalancerInterval
    Note over C: build view, reconcile earlier suggestions
    alt fresh report from a live voter is missing
        Note over C: skip the pass
    else view is complete
        Note over C: plan up to MaxMovesPerPass moves
        C-)L: TransferLeadershipSuggestionRequest
        Note over L: still leader, partition eligible, target a live roster voter
        L->>T: leadership transfer, if the target is a peer of the partition
        Note over T: becomes partition leader
        T-)C: next report confirms the move
    end
```

## Balance Policy

The planner uses three stages. The degraded-node stage is optional and runs before normal balancing.

### Degraded Node Avoidance

When `EnableSlowNodeAvoidance = true`, the controller compares each node's WAL commit wait with the median wait across the cluster. A node becomes a slow candidate only when it is both:

- above `SlowNodeFloorMs`
- at least `SlowNodeMultiplier` times the median.

Kommander also requires enough recent samples, and at least three nodes with such samples. A two-node cluster therefore never classifies a node. A quiet node, a newly restarted node, or a node with stale observations is treated as unknown for that pass. An unknown node that is not classified yet is not drained and is not excluded as a transfer target. A node that is already classified stays classified while it is unknown, as long as at least three other nodes can be judged.

After `SlowNodeEnterPasses` consecutive bad passes, the node is classified as degraded. The balancer then stops choosing it as a target and starts transferring the partition leaderships it already holds to healthy voters. After `SlowNodeExitPasses` consecutive clean passes, the node is released.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Candidate: bad pass
    Candidate --> Healthy: clean pass
    Candidate --> Degraded: SlowNodeEnterPasses consecutive bad passes
    Degraded --> Healthy: SlowNodeExitPasses consecutive clean passes
    note right of Candidate
        bad pass means above SlowNodeFloorMs
        and at least SlowNodeMultiplier x median
    end note
    note right of Degraded
        not chosen as a target
        its leaderships drain to healthy voters
    end note
```

This is only a leadership drain. The node keeps its replicas, its vote, and its cluster membership. It can still catch up followers and serve as a follower. The drain removes leader-side write pressure from a node whose disk path is much slower than its peers.

The classifier refuses to drain a majority of voters. If half or more of the live voters look slow, Kommander treats that as a cluster-wide storage or load condition instead of a single-node failure.

### Leader Count

First, the planner moves leaderships from the nodes above the ideal count to the nodes below it. It needs both kinds of node to plan a move. Take the total leader count divided by the live voter count. A node is over when it leads more than that value rounded up, plus `CountDeadband`, minus `1`. A node is under when it leads fewer than that value rounded down. The planner moves the hottest eligible partition from the node with the most leaders to the node with the fewest.

### Measured Load

The planner compares the node load when the count stage plans no move. It can plan a count-neutral swap if the skew, `(max - min) / max` across the live voters, is more than `LoadImbalanceThreshold`. In a swap, a hot partition moves to the cooler node. A cold partition moves in the opposite direction. The planner uses the swap only when the swap reduces the imbalance.

## Safety And Churn Controls

A partition is eligible only in these conditions:

- The partition is in the `Active` lifecycle state.
- Its current leader was stable for a minimum of `MinLeaderStabilityMs`.
- The target is a live voter in the cluster roster. The planner does not check the replica set of the partition.
- The partition is not in `MoveCooldown`.
- The partition has no outstanding transfer suggestion.
- When degraded-node avoidance is enabled, the target is not classified as degraded.

`MaxMovesPerPass` limits the new plans in one pass. `MaxConcurrentTransfers` limits the transfers that are already in flight across the cluster.

The balancer changes leadership only. It does not change membership, partition ownership, hash ranges, WAL contents, or application state. Each actual move uses the validation in `TransferLeadershipAsync`. The information of the controller can be incomplete or stale. The expected result is then a skipped, rejected, or unnecessary suggestion. The balancer never bypasses Raft safety.

## Configuration

| Property | Default | Description |
| --- | ---: | --- |
| `EnableLeaderBalancer` | `false` | Enables the load reports and the automatic balance passes. Configure it in the same way on every node. |
| `LeaderBalancerReportInterval` | `5 s` | **Obsolete, has no effect.** No code reads this option. Reports go out on `GossipInterval`. |
| `GossipInterval` | `5 s` | The interval between gossip rounds. Each node sends its report on each round. |
| `GossipFanout` | `2` | The number of random peers that receive a node's gossip message on each round. Nodes do not forward reports. `0` turns gossip off, so the balancer gets no reports and skips its passes. |
| `LeaderBalancerInterval` | `30 s` | The interval at which the system-partition leader runs a balance pass. |
| `LeaderBalancerReportTtl` | `20 s` | The maximum report age that the global view accepts. Keep it at several `GossipInterval` rounds. Kommander does not validate this. |
| `CountDeadband` | `1` | The permitted difference in leader count above the rounded-up ideal count before count balancing acts. |
| `LoadImbalanceThreshold` | `0.25` | The load skew, `(max - min) / max`, that is necessary before load balancing examines a swap. |
| `MinLeaderStabilityMs` | `5000 ms` | The minimum leadership age before a partition can move. |
| `MoveCooldown` | `60 s` | The time after a success or a timeout before the planner can select that partition again. |
| `MaxMovesPerPass` | `4` | The maximum number of moves that one balance pass plans. The free `MaxConcurrentTransfers` slots also cap each pass, so the defaults allow at most `2`. |
| `MaxConcurrentTransfers` | `2` | The maximum number of outstanding transfers across the cluster. |
| `SuggestionTimeout` | `15 s` | The time permitted for a suggested move to appear in a fresh report. |
| `LeaderBalancerOpsWeight` | `1.0` | The weight of the operations per second in the partition load score. |
| `LeaderBalancerQueueWeight` | `0.5` | The weight of the pending queue depth in the partition load score. |
| `EnableSlowNodeAvoidance` | `false` | Enables the degraded-node stage. Requires `EnableLeaderBalancer`. |
| `SlowNodeMultiplier` | `3.0` | How many times above the cluster median WAL commit wait a node must be before it can be a slow candidate. |
| `SlowNodeFloorMs` | `10 ms` | Absolute WAL commit-wait floor. Nodes below this latency are never slow candidates. |
| `SlowNodeMinSamples` | `20` | Minimum WAL group-batch observations before a node is judged. |
| `SlowNodeObservationTtl` | `30 s` | Maximum age of the last WAL commit-wait observation before the node becomes unknown. |
| `SlowNodeEnterPasses` | `3` | Consecutive bad passes before classification. |
| `SlowNodeExitPasses` | `6` | Consecutive clean passes before release. |

Keep `SuggestionTimeout` longer than the leadership transfer time plus the time that the new leader's report takes to reach the controller. That report needs at least one `GossipInterval`, and more when the cluster has more peers than `GossipFanout`, because a round can miss the controller. If the timeout is too short, the controller can record a successful move as timed out before the report arrives.

Increase `CountDeadband`, `LoadImbalanceThreshold`, `MoveCooldown`, or `MinLeaderStabilityMs` if leadership changes too often. Increase the move limits or decrease `LeaderBalancerInterval` only after the metrics show slow convergence.

For degraded-node avoidance, keep `SlowNodeMultiplier` above `1.0`. The runtime rejects lower values because they can classify much of the cluster. Treat `SlowNodeEnterPasses` and `SlowNodeExitPasses` as pass counts, not seconds. With the default `LeaderBalancerInterval` of 30 seconds, the default enter delay is about 90 seconds and the default release delay is about 180 seconds.

## Metrics

Subscribe to the .NET meter with the name `Kommander`:

| Metric | Type | Meaning |
| --- | --- | --- |
| `raft.balancer.moves_total` | Counter | Suggested moves with the tag `outcome=planned`, `drain`, `succeeded`, or `timed_out`. |
| `raft.balancer.skipped_passes_total` | Counter | Passes that the controller skipped because a fresh report from a live voter was missing. |
| `raft.balancer.count_imbalance` | Gauge | The highest leader count minus the mean leader count per live voter. |
| `raft.balancer.load_imbalance` | Gauge | The highest node load divided by the mean node load, minus `1`. |
| `raft.balancer.slow_nodes` | Gauge | Number of nodes currently classified as degraded by the system-partition leader. |

The imbalance gauges have a meaning on the process that hosts the system-partition leader. A healthy rebalance usually shows planned moves, then successful moves, while both imbalance gauges fall.

Use the gauges for the trend only. Do not compare them with the thresholds, because the planner uses different formulas. For example:

- Node loads of `10` and `5` give a `load_imbalance` of `0.33`, but a planner skew of `0.5`.
- Leader counts of `4`, `2`, and `2` give a `count_imbalance` of `1.33`, but no move, because no node is below the rounded-down ideal of `2`.

## Troubleshooting

### The Balancer Is Enabled, But Nothing Moves

Check these conditions:

- `EnableLeaderBalancer` is enabled on every node.
- `GossipFanout` is more than `0`.
- A fresh report from every live voter reaches the system-partition leader within `LeaderBalancerReportTtl`.
- A move meets the planner's rules in [Leader Count](#leader-count) or [Measured Load](#measured-load). The imbalance gauges do not show this.
- The eligible partitions are `Active` and stable, and their cooldown is complete.
- Under replica placement, the selected targets host the partition.

A rise in `raft.balancer.skipped_passes_total` usually means an incomplete global view of the reports. In a cluster with more peers than `GossipFanout`, raise `GossipFanout` or `LeaderBalancerReportTtl`, or lower `GossipInterval`.

### A Node Is Being Drained

Look at `raft.balancer.moves_total{outcome=drain}` and `raft.balancer.slow_nodes`. A drain means Kommander found a node whose WAL commit wait was much worse than its peers for enough consecutive passes.

Check the node's disk latency, filesystem stalls, RocksDB or SQLite pressure, and WAL queue depth before changing the threshold. If `raft.balancer.slow_nodes` flips between `0` and `1`, raise `SlowNodeMultiplier` or `SlowNodeExitPasses` so transient latency does not move leadership repeatedly.

### Suggestions Time Out

Examine `raft.balancer.moves_total{outcome=timed_out}`. The usual causes are stale ownership information, a target that cannot accept the transfer, or a transport delivery failure. Another cause is a `SuggestionTimeout` that is shorter than the time a report takes to reach the controller.

Under replica placement, a target that does not host the range is another cause. The planner can choose any live roster voter, but the current leader refuses a target that is not a peer of the partition. The controller gets no refusal message. It records `timed_out` at `SuggestionTimeout`, then applies `MoveCooldown` to that partition. The node logs the transfer outcome at `Information` level.

### Leadership Moves Too Often

Increase the deadband, the load threshold, the stability window, or the cooldown. Also confirm that the application traffic does not move quickly between partitions. The balancer can react only to the load that it observes.

For manual transfers and a wait for a stable leader, see [Leadership Control](./leadership-control.md). For changes to the partition topology, see [Elastic Partitions](../guides/elastic-partitions.md).
