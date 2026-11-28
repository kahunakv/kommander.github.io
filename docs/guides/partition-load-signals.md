# Partition Load Signals

Use these signals to find a partition that is hot or that cannot keep up, before you split it. A request count in your own code is not enough. When the disk reaches its limit, the rate is flat while the work waits in a queue. These signals show that difference.

Kommander always measures the signals. You read them through `IRaft` on any node. To read the values of a partition that another node leads, the leader of that partition must publish a load report. See [Local And Remote Values](#local-and-remote-values).

Kommander doesn't split a partition automatically. Your code decides, for example with a [conservative split trigger](#build-a-conservative-split-trigger). The optional [leader balancer](../operations/leader-balancing.md) uses a load score from the same rate and queue depth to rank its leadership moves.

Kommander gives three advisory signals. The signals tell you if the replicated log of a partition is busy or saturated. The WAL is the write-ahead log. It is the durable store for log entries.

| Signal | Meaning | Idle behavior |
| --- | --- | --- |
| `LogOpsPerSecond` | Smoothed rate of leader-side operations that enter the replicated log | Decays toward `0` |
| `WalQueueDepth` | Pending or in-flight WAL writes for the partition | Drains to `0` |
| `CommitWaitMs` | Smoothed enqueue-to-durable latency for WAL writes | Remains at its last observed value |

These signals are measurements only. They do not split partitions. They do not take part in consensus.

## Rate Alone Hides Saturation

Throughput can stay flat when the storage reaches its fsync limit. An fsync is a durable flush to disk. Two partitions can report the same `LogOpsPerSecond` at that limit. The first partition gets slightly more work than it can commit. The second partition gets much more work. The storage ceiling hides the difference between them.

Saturation shows the difference.

- A high rate with a low queue depth means that the partition is busy, but the WAL can handle the load.
- A high rate with a queue depth that rises and doesn't return to zero means that work arrives faster than the WAL pipeline completes it.
- A high rate with an increased commit wait shows that writes wait longer for durability.
- A low rate means that the partition is not hot now. This is true even if `CommitWaitMs` shows an older high value.

Require a high rate and sustained saturation before a split. Do not split after one high rate sample.

## Read The Signals

`IRaft` gives all three methods. You can call them from any node.

```csharp
int partitionId = 14;

double logOpsPerSecond = raft.GetPartitionLogOpsPerSecond(partitionId);
int walQueueDepth = raft.GetPartitionWalQueueDepth(partitionId);
double commitWaitMs = raft.GetPartitionCommitWaitMs(partitionId);
```

`GetPartitionLogOpsPerSecond` counts the leader-side `ReplicateLogs` path. It does not count follower `AppendLogs`, checkpoints, or maintenance work. It also does not count operations that stay out of the replicated log. Thus the rate helps you estimate the work that one more partition log can take.

The rate is an exponentially weighted moving average (EWMA). Its half-life is approximately seven seconds. The rate answers to sustained traffic. It does not treat a short spike as a permanent change.

`GetPartitionWalQueueDepth` gives an approximate snapshot of the pending or in-flight work in `FairWalScheduler`. `GetPartitionCommitWaitMs` gives an EWMA of the time from WAL enqueue to durable completion.

## Local And Remote Values

When the local node leads the partition, each accessor reads the in-process measurement directly.

When another node leads the partition, the accessor reads the latest load report of that leader. Gossip carries the report. Gossip is the exchange of membership messages between nodes. Remote visibility across the cluster needs this configuration.

```csharp
RaftConfiguration configuration = new()
{
    EnableLoadReports = true,
    GossipFanout = 2
};
```

`EnableLoadReports` controls the publication of the load report that carries these signals. Three other settings also turn on the load report.

- `EnableLeaderBalancer`
- `EnablePlacementRebalancer`
- A global `ReplicationFactor` above `0`

If none of these settings is on, local leader reads continue to work. Remote reads then usually return `0`.

```mermaid
flowchart LR
  call(["GetPartitionLogOpsPerSecond and the other accessors"]) --> local{"Local node leads the partition?"}
  local -- yes --> inproc["In-process measurement"]
  local -- no --> known{"Stored report from the known leader?"}
  known -- "yes, it claims the partition" --> gossip["Value from that report, possibly stale"]
  known -- "yes, it does not claim the partition" --> zero["Returns 0"]
  known -- "no report, or no known leader" --> any{"Any stored report claims the partition?"}
  any -- yes --> newest["Newest claim from any node, possibly stale"]
  any -- no --> zero
```

Remote values can lag behind reality, and no upper bound limits their age.

- **A report goes out on the gossip timer.** Each node builds its report once per `GossipInterval`, `5 s` by default. No code reads `LeaderBalancerReportInterval` now. This means that the setting currently doesn't change anything.
- **A report is not forwarded.** A gossip message carries only the sender's own report, and it goes to `GossipFanout` random peers. If a node has more peers than `GossipFanout`, a given peer can miss that node's report for several rounds. When `GossipFanout` is at least the peer count, a round reaches all peers.
- **The accessors do not check report age.** A node stores the last report that it received from each endpoint. Only the system-partition leader evicts the old ones, during a balance pass. This means that a dead leader's last nonzero value can stay visible on other nodes, while no leader is known or while the new leader's report has not arrived.

The rate is also smoothed. Therefore, act on a sustained window, and do not expect immediate changes. For a decision that must use current values, read them on the node that leads the partition.

## Understand A Zero Result

All accessors return `0` when no stored report claims the partition. They also return `0` when the known leader's report does not claim it. Therefore, `0` has two possible meanings.

- The partition is truly idle.
- The value is not available on this node yet.

For an automatic split trigger, both meanings must cause no action. A `0` doesn't prove that the remote leader is idle. A nonzero remote value doesn't prove current work either. It can come from an old report.

`CommitWaitMs` has one more caveat. After the writes stop, its last estimate doesn't change until another batch completes. Always use it together with `LogOpsPerSecond`. An old latency value must not make an idle partition look hot.

## Build A Conservative Split Trigger

Use a sustained condition. Do not use one crossing of a threshold. Run the trigger on the node that leads the partition, where the accessors read in-process values. A trigger on another node can act on a dead leader's last report.

```csharp
bool splitCandidate =
    raft.GetPartitionLogOpsPerSecond(partitionId) >= minimumLogRate &&
    raft.GetPartitionWalQueueDepth(partitionId) >= minimumWalDepth;
```

Your application must test that condition across several samples. If the trigger reads remote values, the samples must cover several `GossipInterval` rounds. Add a cooldown after a split. The cooldown gives the route changes and the new leadership time to become stable.

```mermaid
flowchart TD
  sample(["Sample the signals"]) --> hot{"LogOpsPerSecond and WalQueueDepth above thresholds?"}
  hot -- "no, or 0" --> sample
  hot -- yes --> sustained{"Held across several samples?"}
  sustained -- no --> sample
  sustained -- yes --> split["Split the partition"]
  split --> cooldown["Cooldown while routes and leadership settle"]
  cooldown --> sample
```

Start with `WalQueueDepth` as the saturation signal. It clears when the backlog drains. Add `CommitWaitMs` only if the batches drain the queues too fast for reliable depth samples.

## Splits And Shared Fsync

The Kommander WAL scheduler batches writes across partitions. Partitions on one node can also share the same storage flush path. A split of one hot partition into two partitions on the same node adds one more Raft group. It does not add fsync capacity.

After a split, make sure that a different node leads the new partition, if your goal is less disk saturation. Automatic [leader balancing](../operations/leader-balancing.md) can move leadership. However, you must observe the placement and validate it against your workload.

The signals answer one question: is this partition hot or saturated? They do not tell you if you can split the key range safely. They do not move the application state. They do not select the node for the new leader.

## Metrics

The .NET meter with the name `Kommander` exports the WAL saturation signal directly.

| Metric | Type | Tags | Meaning |
| --- | --- | --- | --- |
| `raft.wal.queue_depth` | Observable gauge | `partition_id` | Pending or in-flight WAL operations per partition |

`LogOpsPerSecond` and `CommitWaitMs` have no dedicated metrics now. Read them through the `IRaft` accessors.

## Related Reading

- [Splitting A Hot Partition](./splitting-a-hot-partition.md)
- [Elastic Partitions](./elastic-partitions.md)
- [Automatic Leader Balancing](../operations/leader-balancing.md)
- [Metrics And Diagnostics](../internals/metrics-and-diagnostics.md)
- [WAL Internals](../internals/wal.md)
