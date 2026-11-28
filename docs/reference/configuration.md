# Configuration

Use this page to look up a setting of `RaftConfiguration`. You do not need to read it from top to bottom. A new node needs only a few settings. The [Getting Started](../getting-started.md) example sets only `NodeName`, `NodeId`, `Host`, `Port`, `InitialPartitions`, and `GrpcScheme`. It uses the defaults for the other settings.

Change another setting when a guide or a metric tells you to. The guide for each feature explains when its settings matter.

`RaftConfiguration` controls the behavior of a node, for example its identity and its election timing. The first table lists all options. The sections after it repeat options by feature, for example Transport Security and Replica Placement. They add detail that matters for that feature.

Most durations are `TimeSpan` values. `StartElectionTimeout`, `EndElectionTimeout`, `SlowRaftStateMachineLog`, and the options whose names end in `Ms` are numbers of milliseconds. `HttpTimeout` is a number of seconds.

Options marked **Safety option** can break a Raft safety or durability guarantee, or leave the transport unauthenticated. Do not tune them for throughput. See [Safety Option Audit](#safety-option-audit). Options marked **No effect** exist on the type, but no code reads them.

| Property | Default | Description |
| --- | ---: | --- |
| `NodeName` | machine name | Stable node name used when deriving a node id. |
| `NodeId` | `0` | Integer node id. `0` or a negative value means derive from `NodeName`. |
| `Host` | `null` | Host advertised as part of the node endpoint. |
| `Port` | `0` | Port advertised as part of the node endpoint. |
| `InitialPartitions` | `1` | Number of initial user partitions. Partition `0` is reserved; application partitions start at `1`. |
| `MaxPartitions` | `0` | Optional cluster-wide limit on live data partitions. `0` means no limit. Configure the same value on all nodes. |
| `HttpScheme` | `https://` | Scheme used by `RestCommunication`. With a REST or gRPC transport, startup throws `RaftException` when this is `http://` while `TransportSecurity.RequireTls` is `true`. |
| `GrpcScheme` | `https://` | Scheme prepended to peer endpoints when opening gRPC channels. Use `http://` only for cleartext HTTP/2 test environments. |
| `TransportSecurity` | new options object | Transport security and node authentication settings for network transports. **Safety option.** The shipped `NodeAuthenticationMode` is `Disabled`: peers are not authenticated, and anything that can reach the transport can send append and vote requests, which is enough to rewrite committed state. Use `SharedSecret` or `MutualTls` in production. See [Transport Security](#transport-security). |
| `HttpAuthBearerToken` | empty | Obsolete bearer token for REST requests. Use `TransportSecurity.SharedSecret` instead. **Safety option.** Setting it does not turn authentication on: with `NodeAuthenticationMode = Disabled`, peers stay unauthenticated. `RestCommunication` also sends the token verbatim in a bearer header on all requests unless the mode is `MutualTls`. This means that anything that can read the traffic can read the token. |
| `HttpTimeout` | `5` | REST request timeout in seconds. |
| `HttpVersion` | `2.0` | REST HTTP version. |
| `HeartbeatInterval` | `500 ms` | Leader heartbeat interval. |
| `RecentHeartbeat` | `100 ms` | Per-partition heartbeat throttle window for leader heartbeats sent to a follower. Must be lower than `HeartbeatInterval`; `TimeSpan.Zero` disables the de-dup window. |
| `VotingTimeout` | `1500 ms` | Candidate vote wait timeout. |
| `CheckLeaderInterval` | `250 ms` | Leader election supervision interval. |
| `TimerInitialDelay` | `2500 ms` | Initial delay before periodic Raft timers start firing. |
| `UpdateNodesInterval` | `5000 ms` | How often the node refreshes its discovery and membership view. Also the approximate cadence of the full safety sweep over all partitions. |
| `StartElectionTimeout` | `2000 ms` | Lower election timeout bound. |
| `EndElectionTimeout` | `4000 ms` | Upper election timeout bound. |
| `StartElectionTimeoutIncrement` | `100 ms` | **Obsolete, no effect.** No code reads this option. There is no election backoff: Kommander re-draws each timeout at random between `StartElectionTimeout` and `EndElectionTimeout`. |
| `EndElectionTimeoutIncrement` | `200 ms` | **Obsolete, no effect.** No code reads this option. There is no election backoff: Kommander re-draws each timeout at random between `StartElectionTimeout` and `EndElectionTimeout`. |
| `ElectionTimeoutSeed` | `null` | Optional deterministic seed for partition election timeout randomization. Use in tests and simulations when you need reproducible leader-election timing. |
| `TickSource` | system monotonic clock | Monotonic tick source used by elapsed-time gates. Production should keep the default; deterministic simulations replace it with a virtual clock. |
| `EnableInternalTimers` | `true` | When `false`, wall-clock timers are not registered and an external driver must trigger timer work. Intended for deterministic simulations only. |
| `EnableInternalSchedulingThreads` | `true` (`false` in thread-free builds) | When `false`, partition executors, WAL writes, and outbound dispatchers do not create their own scheduling threads. Intended for deterministic simulations only. |
| `EnableHostPumpedScheduling` | `true` in thread-free builds | Browser/thread-free build option that pumps partition executors, WAL writes, and outbound dispatch from async continuations on the host scheduler. It doesn't use OS threads for this work. Exists only in `KOMMANDER_THREAD_FREE` builds. |
| `InvariantChecks` | build-dependent | Controls built-in consensus invariant checks. Default policy throws in debug builds and logs/counts in release builds. Process-wide: in a process with several `RaftManager` instances, the last one started wins. |
| `SlowRaftStateMachineLog` | `50 ms` | Slow partition state-machine operation warning threshold. |
| `SlowRaftWALMachineLog` | `25 ms` | **Obsolete, no effect.** The source marks it reserved, and no code reads it. Use `WalStallWarnThreshold` to report stalled WAL writes. |
| `ReadIOThreads` | `8` | Fair scheduler workers for synchronous WAL reads. |
| `WriteIOThreads` | `4` | Fair scheduler workers for synchronous WAL writes. |
| `MaxQueuedClientProposalsPerPartition` | `2048` | Per-partition client proposal queue limit. When full, new proposals are rejected with `ProposalQueueFull`. Set to `0` or lower to disable the limit. |
| `MaxWalQueueDepthPerPartition` | `4096` | Per-partition WAL scheduler pending-write depth limit. When exceeded, WAL backpressure is propagated. This puts a bound on the queue growth. |
| `MaxGlobalWalQueueDepth` | `0` | Global WAL scheduler pending-write depth limit across all partitions. `0` disables the global cap. Only the per-partition limits then apply. |
| `MaxWalBatchSize` | `256` | Maximum WAL write operations grouped into one storage flush. Larger batches reduce call overhead but can increase individual write latency. |
| `SqliteWalShardCount` | `0` | **Obsolete, no effect.** No code reads this option. Use the `shardCount` argument of the `SqliteWAL` constructor. See [WAL Write Batching](#wal-write-batching). |
| `MaxWalGroupBatchPartitions` | `64` | Maximum number of ready partitions coalesced into one cross-partition WAL write call. For RocksDB this can reduce many partition writes to one `db.Write` / fsync. For SQLite this allows the adapter to group writes by shard. |
| `WalGroupCommitLingerMs` | `0` | Adaptive WAL group-commit linger window in milliseconds. Values above `0` let a write worker briefly gather more ready partitions before issuing one storage sync. |
| `WalSingleFsyncCommit` | `true` | Enables the auto-commit single-fsync fast path. Acknowledges when the proposed entry is quorum-durable and writes the committed marker lazily. **Safety option.** With `true`, an `autoCommit` write is acknowledged before the leader's committed marker is on disk. The acknowledgement then rests entirely on quorum durability of the proposed entry. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, that entry is fsynced on a quorum. With `syncWrites: false` or `InMemoryWAL`, a crash can lose the acknowledged write. |
| `FanOutBeforeLocalWrite` | `true` | Lets a leader send a proposal to followers while its local proposed WAL write is queued. The leader doesn't wait for that write to finish before the fan-out. However, it waits for the local proposed write before it returns success. That write is an fsync only on a durable adapter with `syncWrites: true`. |
| `FollowerApplyInOwnTurn` | `true` | Lets a follower acknowledge an append before delivering newly committed entries to the application in separate maintenance turns. The system partition always applies inline. |
| `FollowerApplyTurnTime` | `100 us` | Time budget for one follower application-delivery turn before it yields to queued replication work. `TimeSpan.Zero` leaves only the entry budget. |
| `FollowerApplyTurnBudget` | `1024` | Normal entry budget for one follower application-delivery turn. A large backlog can exceed it to apply backpressure. Values at or below `0` remove the entry limit. |
| `ApplicationDurabilityProvider` | `null` | Optional application-owned durability floor. When set, restart replay widens below checkpoints as needed and compaction is fenced so committed entries are not removed before the application has durably applied them. **Safety option.** With `null`, the WAL checkpoint alone bounds compaction, and an application that has not durably applied an entry below that checkpoint cannot replay it after a crash. A floor reported too high causes the same loss. |
| `MaxDrainQuantumControl` | `8` | Maximum control-plane operations drained per partition-executor wake cycle. |
| `MaxDrainQuantumReplication` | `4` | Maximum replication operations drained per partition-executor wake cycle. |
| `MaxDrainQuantumClient` | `2` | Maximum client operations drained per partition-executor wake cycle. |
| `MaxDrainQuantumMaintenance` | `1` | Maximum maintenance operations drained per partition-executor wake cycle. |
| `GrpcChannelsPerNode` | `4` | Pooled gRPC channels and streaming calls created per peer. Values are clamped to the range `1` through `64`. |
| `GrpcEnableMultipleHttp2Connections` | `false` | Allows each pooled gRPC channel to open additional HTTP/2 connections when stream capacity is saturated. |
| `GrpcEnableSnapshotCompression` | `false` | Enables gzip for gRPC snapshot installation. Hot replication streams remain uncompressed. |
| `GrpcMaxMessageBytes` | `16 MiB` | Maximum gRPC message that this node sends and receives. Keep `MaxOutboundBatchBytes` and `MaxBackfillBytesPerRound` below this value on all peers. |
| `GrpcEnableAppendLogsCoalescing` | `false` | Enables backpressure-driven coalescing of queued append-log stream writes into bounded gRPC batch frames. |
| `GrpcAppendLogsMaxCoalesceBatch` | `256` | Maximum append-log items sent in one coalesced gRPC batch frame. Only applies when `GrpcEnableAppendLogsCoalescing` is enabled. |
| `MaxOutboundQueueBytesPerPeer` | `64 MiB` | Maximum entry-payload bytes queued for one outbound peer. When exceeded, entry-carrying `AppendLogs` messages are dropped and later retried. Control messages and empty heartbeats are not dropped. |
| `MaxOutboundBatchBytes` | `4 MiB` | Maximum log-payload bytes packed into one outbound `BatchRequests` frame. Values at or below `0` disable the byte cap. |
| `EnableSharedExecutorPool` | `true` | Lets user partitions share a bounded executor pool. A partition then doesn't need a dedicated OS thread. Also enables hot-set `CheckLeader` ticks. |
| `PartitionExecutorPoolSize` | `0` | Worker count for the shared partition executor pool. `0` resolves to `Environment.ProcessorCount`; values below `0` are clamped to `1`. |
| `EnableQuiescence` | `true` | Allows idle partitions to suppress per-partition heartbeats and rely on SWIM node liveness until new work arrives. |
| `QuiesceAfter` | `1500 ms` | Idle duration before a leader quiesces a partition. Requires that no proposal is unresolved and that all peers are at the committed frontier. Settled tickets kept for lookup do not prevent quiescence. |
| `LeadershipBarrierTimeout` | `10 s` | Maximum time a newly elected leader waits for its internal promotion barrier to commit before reverting to follower. Must be positive. |
| `ProposalTimeout` | `10 s` | Maximum time a caller waits for `ReplicateLogs` or `ReplicateCheckpoint` to reach a terminal status. The proposal is not cancelled when this fires; the result is indeterminate and is reported as `ProposalTimeout`. Must be positive. |
| `WalStallStepDownTimeout` | `3 s` | How long a leader's local WAL write may remain unanswered before the leader steps down. The node then doesn't campaign again until the write completes. `TimeSpan.Zero` disables the watchdog and candidacy gate. |
| `WalStallWarnThreshold` | `500 ms` | Age at which pending WAL writes are reported as stalls and peer WAL-stall protection activates. `TimeSpan.Zero` disables only the log lines; peer rules use `500 ms`. |
| `SelfRepairPeerDownGrace` | `30 s` | Grace window before promotion-gate self-repair can perform destructive repair while a voter peer is not alive. Set above expected voter restart time; `TimeSpan.Zero` disables the grace. |
| `LeadershipConfirmationTimeout` | `2 s` | Maximum time `ConfirmLeadershipAsync` waits for quorum confirmation and local apply catch-up before returning `false`. |
| `EnableCheckQuorum` | `true` | When enabled, a leader steps down if it has not heard same-term acknowledgements from a majority for the configured check-quorum window. **Safety option.** With `false`, a leader that has lost contact with its voters does not step down by itself. It continues to accept writes that can never commit until it learns of a newer term. This is the two-leader window behind lost acknowledged writes. |
| `CheckQuorumIntervalMultiplier` | `0` | Number of heartbeat intervals used as the check-quorum step-down window when `EnableCheckQuorum` is enabled. `0` derives the window from `StartElectionTimeout`. An explicit value must be at least `2`, and `HeartbeatInterval` times the value must not exceed `StartElectionTimeout`, or `Validate()` throws. With the default timings, the largest valid value is `4`. |
| `CheckQuorumWindow` | derived | Read-only effective window: `HeartbeatInterval` times the multiplier when the multiplier is above `0`, otherwise `StartElectionTimeout` with a floor of two heartbeat intervals. |
| `BackfillEnabled` | `true` | Master switch for leader-driven backfill and snapshot fallback for lagging followers. Keep it `true` unless a consumer owns catch-up by another path. |
| `BackfillThreshold` | `10` | Follower lag threshold that engages the actively-behind backfill trigger. This is not a disable switch; use `BackfillEnabled` to turn backfill off. |
| `FollowerSaturationBackoff` | `1 s` | How long a leader pauses entry-carrying backfill to a follower after that follower signals WAL saturation. Heartbeats continue. |
| `MaxBackfillEntriesPerRound` | `128` | Maximum committed log entries shipped to one stale follower per backfill round. |
| `MaxBackfillBytesPerRound` | `4 MiB` | Maximum payload bytes materialized for one backfill batch. When a single entry exceeds the limit, the batch contains that one entry. |
| `BackfillNoProgressPauseCap` | `30 s` | Maximum exponential pause between backfill batches when a follower acknowledges batches but its commit frontier doesn't advance. |
| `BackfillNoProgressAnchorFallbackShips` | `2` | Fruitless backfill ships before the leader stops anchoring the next batch at `nextIndex`. The leader then anchors it at the follower's reported commit frontier. Values at or below `0` disable this fallback. |
| `BackfillSeededCatchUpGraceCap` | `3 min` | Maximum extra grace after a successful snapshot install before the no-progress probe can escalate to another snapshot. `TimeSpan.Zero` disables the grace. |
| `SnapshotReceiveSessionTtl` | `30 s` | Idle timeout for an incomplete snapshot receive session. Expiry is lazy and happens on later snapshot receives. |
| `SnapshotMaxPendingSessions` | `8` | Maximum concurrent snapshot receive sessions buffered by one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum total bytes buffered by active and installing snapshot receive sessions. |
| `SnapshotStagingDirectory` | `null` | Node-private directory used to spill snapshot receive sessions to disk. With `null`, all staged snapshot bytes stay in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Resident snapshot-staging budget when `SnapshotStagingDirectory` is set. `0` stages all sessions on disk. |
| `AllowLegacySnapshotSenders` | `false` | Compatibility switch for peers that do not send snapshot leader and boundary metadata. Keep disabled for normal clusters. **Safety option.** With `true`, chunks that carry no leader term or endpoint are allowed. Kommander then can't fence a chunk from a superseded leader by term. |
| `LostAcknowledgedEntriesPolicy` | `Quarantine` | What a partition does when its WAL restore finds that it might have lost entries that it had acknowledged. `Quarantine` withholds votes and candidacy until a leader repairs the log. `AcceptAndLog` logs the loss at Critical, and the partition then operates normally. It is for a single-voter partition that would otherwise stay leaderless. **Safety option.** With `AcceptAndLog`, the partition votes and leads from the shorter log. This means that a candidate that never had a lost committed entry can overwrite it. Of the built-in adapters, only `RocksDbWAL` records the evidence for this check; see [WAL Adapters](./adapters.md#wal-adapters). |
| `SnapshotTransferStepTimeout` | `2 min` | Maximum no-progress time for one outbound snapshot-transfer step. A hung export, stream read, chunk send, or follower install fails the attempt. The normal retry and backoff then continue. |
| `SnapshotChunkAckTimeout` | `15 s` | Maximum time to wait for one snapshot chunk acknowledgement. The effective per-chunk bound is the smaller of this value and `SnapshotTransferStepTimeout`. |
| `ReseedRequestTimeout` | `3 min` | Maximum time a follower-requested reseed may keep committed applies held while the leader produces and ships the forced snapshot. Expiry resumes local delivery and the follower may request reseed again. |
| `SnapshotRescueMaxConsecutiveCycles` | `3` | Consecutive below-floor snapshot rescue cycles before the leader trips a convergence breaker for that follower. Values at or below `0` disable the breaker. |
| `SnapshotRescueProbeInterval` | `5 min` | Probe cadence after the snapshot rescue breaker trips. Values at or below `0` disable probes until the follower converges by another path. |
| `SnapshotExportRetryCacheMaxBytes` | `64 MiB` | Maximum leader-side snapshot export cached for retries at the same index. Larger exports stream chunk by chunk and aren't cached. |
| `MaxPreAuthRequestBodyBytes` | `32 MiB` | Maximum REST request body read and digested before a shared-secret signature is verified. Larger bodies are refused with 413. **Safety option.** This bounds the work that an unauthenticated caller can cause. All bytes below the limit are read and buffered on an unproven credential. If a host has also raised its request limit, a higher value enlarges that work. |
| `JoinTimeout` | `60 s` | Liveness deadline for seed admission and initial partition-map assembly. `JoinCluster` throws `TimeoutException` when it expires. It does not limit a learner that continues to make catch-up progress. |
| `JoinPromotionStallTimeout` | `5 min` | Maximum time a seed-joining learner may show no catch-up progress while waiting for voter promotion. A failed admitted joiner is withdrawn from the roster. |
| `LearnerPromotionLag` | `10` | Maximum lag that a learner can have on any partition and be caught up enough for promotion. |
| `LearnerPromotionStableWindow` | `3 s` | How long a learner must remain within `LearnerPromotionLag` before promotion to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Time a placement-added learner may remain not promotable before the placement controller logs a diagnostic warning. It does not change promotion decisions. |
| `GossipInterval` | `5 s` | Interval between membership gossip rounds. |
| `GossipFanout` | `2` | Random peers contacted per gossip round. `0` disables gossip. |
| `PingTimeout` | `500 ms` | SWIM direct/indirect probe timeout. |
| `IndirectPingFanout` | `2` | Number of relay peers used for indirect SWIM probes. |
| `SuspicionTimeout` | `5 s` | How long a node is `Suspect` before it becomes `Dead`. |
| `DeadMemberEvictionGrace` | `10 min` | How long a node remains `Dead` before the system-partition leader may evict it. The eviction path performs a final direct probe before committing removal. |
| `EnableAutoRejoin` | `true` | Allows a running node that discovers it was removed from the committed roster to run the join flow again automatically. With `false`, the node remains `NotMember`. |
| `PingInterval` | `1 s` | SWIM ping round interval. Set to `0` or lower to disable the detector. Must be greater than `0` and lower than `StartElectionTimeout` when `EnableQuiescence` is `true`. |
| `EnableLeaderBalancer` | `false` | Enables automatic redistribution of partition leadership across live voters. |
| `EnableLoadReports` | `false` | Explicitly enables the gossip of the load report, which carries partition leadership and load, even when the leader balancer is off. Other settings also enable the report automatically. `LoadReportsEnabled` lists them. |
| `LoadReportsEnabled` | derived | Read-only effective switch. `true` when `EnableLoadReports`, `EnableLeaderBalancer`, or `EnablePlacementRebalancer` is `true`, or when `ReplicationFactor` is above `0`. |
| `LeaderBalancerReportInterval` | `5 s` | **Obsolete, no effect.** No code reads this option. A node builds and gossips its report once per gossip round. This means that `GossipInterval` sets the real cadence. |
| `LeaderBalancerInterval` | `30 s` | Interval between balancing passes on the system-partition leader. |
| `LeaderBalancerReportTtl` | `20 s` | Maximum report age accepted by the balancer. Keep it above `GossipInterval`. A node produces one report per gossip round. `Validate()` does not check this. |
| `CountDeadband` | `1` | Allowed leader-count difference around the ideal before count balancing acts. |
| `LoadImbalanceThreshold` | `0.25` | Fractional load skew required before the planner considers a count-neutral swap. |
| `MinLeaderStabilityMs` | `5000 ms` | Minimum leadership age before a partition is eligible to move. |
| `MoveCooldown` | `60 s` | Time after a successful or timed-out suggestion before the partition can move again. |
| `MaxMovesPerPass` | `4` | Maximum moves planned in one balancing pass. |
| `MaxConcurrentTransfers` | `2` | Maximum outstanding transfers across the cluster. |
| `LeaderBalancerOpsWeight` | `1.0` | Operations-per-second weight in the partition load score. |
| `LeaderBalancerQueueWeight` | `0.5` | Queue-depth weight in the partition load score. |
| `SuggestionTimeout` | `15 s` | Time allowed for a suggested move to appear in a fresh load report. |
| `EnableSlowNodeAvoidance` | `false` | Enables the leader balancer's degraded-node avoidance tier. When enabled, nodes with unusually high WAL commit wait are avoided as leader-transfer targets and existing leaderships are drained away from them. Requires `EnableLeaderBalancer`. |
| `SlowNodeMultiplier` | `3.0` | Ratio above the cluster median WAL commit wait before a node becomes a slow candidate. Must be greater than `1.0`. |
| `SlowNodeFloorMs` | `10 ms` | Absolute WAL commit-wait floor. A node with a commit wait below it isn't considered slow, even if its ratio to the median is high. |
| `SlowNodeMinSamples` | `20` | Minimum WAL group-batch observations required before a node can be classified. Quiet or newly restarted nodes remain unknown, and they aren't drained. |
| `SlowNodeObservationTtl` | `30 s` | Maximum age of the most recent commit-wait observation before a node is treated as unknown. |
| `SlowNodeEnterPasses` | `3` | Consecutive balancer passes a node must look slow before it is classified as degraded. |
| `SlowNodeExitPasses` | `6` | Consecutive clean passes required before a classified node is released. |
| `ReplicationFactor` | `0` | Target voter replicas per user partition. `0` means legacy full replication across all roster voters. |
| `EnablePlacementRebalancer` | `false` | Enables ongoing replica placement repair, trim, balancing, and conversion of legacy full-replication ranges to explicit placement. In-flight transitions complete even when it is disabled. |
| `PlacementPassEnabled` | derived | Read-only effective switch for placement passes. `true` when `ReplicationFactor` is above `0` or `EnablePlacementRebalancer` is `true`. |
| `PlacementPassInterval` | `5 s` | Cadence for placement-controller passes on the system-partition leader. Independent of the leader-balancer timer. A value of zero or lower disables the timer. Event-driven kicks can run in that case too. |
| `MaxReplicaMovesPerPass` | `4` | Maximum new replica placement moves started in one controller pass across repair and balance priorities. |
| `MaxConcurrentReplicaTransfers` | `1` | Maximum balance-class replica transfers allowed in flight at once. Repair work has a separate budget. |
| `MaxConcurrentReplicaRepairs` | `3` | Maximum repair-class replica moves allowed in flight at once, such as re-replication after node loss or decommission drain. |
| `DecommissionDrainTimeout` | `2 min` | Maximum time `RequestLeaveAsync` waits for replica evacuation after committing the local member as `Leaving`. On expiry, the role is rolled back to `Voter`, and the leave returns `DrainTimedOut`. |
| `ReplicaCountDeadband` | `1` | Per-node replica-count imbalance tolerated before balancing moves are emitted. Under-replication repairs ignore it. |
| `Zone` | `null` | Optional locality hint for the local node. The placement planner prefers distinct zones when hints are available. |
| `CompactEveryOperations` | `10000` | Committed operations between automatic WAL compaction triggers per partition. Set to `0` or lower to disable automatic compaction. A pass removes only entries below the partition's last checkpoint. This means that a deployment that doesn't call `ReplicateCheckpoint` and doesn't install a snapshot doesn't compact. |
| `CompactNumberEntries` | `100` | Max entries the WAL adapter is asked to remove per `CompactLogsOlderThan` call. Values below `1` are treated as `1`. |
| `MaxEntriesPerCompaction` | `5000` | Upper bound on entries removed during one triggered compaction pass before yielding. Values below `CompactNumberEntries` are treated as `CompactNumberEntries`. |
| `CompactionLiveReplicaLagBudget` | `1000000` | Minimum entry depth retained below the checkpoint for a lagging replica. The time window can raise the effective budget. Values at or below `0` disable the hold on that node. |
| `CompactionLiveReplicaLagWindow` | `3 min` | Recent committed history used to raise the live-replica retention budget with the write rate. `TimeSpan.Zero` uses the entry count alone. |
| `CompactionLiveReplicaLagCap` | `10000000` | Maximum entries by which the time window can raise live-replica retention. Values at or below `0` disable the window. |
| `CompactionSilentPeerRetentionWindow` | `2 min` | How long a bounded log tail is held back from compaction for a peer that stopped answering. During that time, a peer that restarts quickly can catch up from the log, and it doesn't need a snapshot right away. `TimeSpan.Zero` disables the hold. |
| `CompactionDurabilityClampReportInterval` | `60 s` | Rate limit and stall threshold for warnings when `ApplicationDurabilityProvider` clamps compaction. Values at or below `0` keep only streak start and end log lines. |

## Transport Security

`TransportSecurity` is a nested `RaftTransportSecurityOptions` object used by network transports such as REST and gRPC.

| Property | Default | Description |
| --- | ---: | --- |
| `NodeAuthenticationMode` | `Disabled` | Node-to-node authentication mode. Supported values are `Disabled`, `SharedSecret`, and `MutualTls`. **Safety option.** With `Disabled`, peers are not authenticated: anything that can reach the transport can send append and vote requests, which is enough to rewrite committed state. |
| `SharedSecret` | `null` | Shared cluster secret used for signed node-to-node requests when `NodeAuthenticationMode` is `SharedSecret`. |
| `HeaderName` | `X-Kommander-Cluster-Auth` | HTTP header or transport metadata name that carries the request signature. |
| `RequireTls` | `true` | Reject non-TLS network transport requests when authentication requires secure transport. Startup also throws when this is `true` and `HttpScheme` is `http://`. **Safety option.** With `false`, replication traffic can travel in cleartext. Log payloads and any shared secret on the wire are then readable by anything on the path. |
| `AllowInsecureCertificateValidation` | `false` | Development-only certificate validation bypass for client transports. Do not enable in production. **Safety option.** With `true`, peer certificates are not validated. TLS then doesn't prove who the peer is. |
| `AllowedClockSkew` | `60 s` | Maximum clock skew allowed when validating signed requests. |
| `TrustedServerCertificateThumbprints` | empty | Optional SHA-256 thumbprint allow-list for peer server certificates used by outbound REST and gRPC clients. |
| `TrustedClientCertificateThumbprints` | empty | SHA-256 thumbprint allow-list for peer client certificates used by incoming `MutualTls` requests. With an empty list, any certificate that completes the TLS handshake is trusted. This means that an embedded host whose listener does not validate certificates trusts all certificates. `Kommander.Server` doesn't start in `MutualTls` mode with an empty list. |
| `ClientCertificatePath` | `null` | Path to the PKCS#12 client certificate this node presents to peers in `MutualTls` mode. |
| `ClientCertificatePassword` | `null` | Password for `ClientCertificatePath`. Empty is valid for password-less archives. |
| `ClientCertificate` | `null` | Pre-loaded `X509Certificate2` for embedded hosts. Takes precedence over `ClientCertificatePath` and is not bound by the server CLI. |

The configuration supports `HttpAuthBearerToken` for legacy compatibility. Internally, `GetEffectiveTransportSecurity()` uses that bearer token when `TransportSecurity.SharedSecret` is not set and `NodeAuthenticationMode` is not `MutualTls`.

`MutualTls` requires a client certificate and cannot be combined with `AllowInsecureCertificateValidation`. The certificate is loaded once and retained by long-lived REST and gRPC handlers. This means that a certificate rotation needs two steps. Roll the trust lists first. Then restart the nodes with the new certificate.

`GetTransportAuthenticator()` captures the effective security at first use. If you change `TransportSecurity` after that, call `InvalidateTransportAuthenticator()`. There is no automatic invalidation.

## Safety Option Audit

At startup, `RaftManager` calls `RaftConfiguration.GetSafetyOptionDeviations()`. The audit lists valid settings that leave a known safety or liveness fence off or weakened. It does not throw, and it does not change configuration values. `Validate()` handles the failures for invalid values.

Each reported deviation has five parts.

- The option name.
- The option kind: `Safety` or `Liveness`.
- The current value.
- The value that leaves the fence on.
- The operational hazard.

These settings are typical deviations.

- Disabled transport authentication.
- `EnableCheckQuorum = false`.
- No `ApplicationDurabilityProvider`.
- Disabled backfill.
- Disabled snapshot rescue breakers.
- An unbounded outbound queue.
- A disabled live-replica compaction hold.

Use these startup logs as a deployment audit. A shipped default may be informational, while a setting explicitly weakened by the application should be reviewed before production use.

`RaftSafetyOptionAudit.Classification` assigns a kind to all options. There are six kinds: `Safety`, `Liveness`, `Performance`, `Deployment`, `Diagnostics`, and `Derived`. The table lists the eight `Safety` options.

| Option | Hazard | Reported at startup |
| --- | --- | --- |
| `TransportSecurity` | `NodeAuthenticationMode = Disabled` leaves peers unauthenticated. Anything that can reach the transport can then rewrite committed state. `RequireTls = false` exposes payloads and secrets on the path. `AllowInsecureCertificateValidation = true` means that TLS doesn't prove the identity of the peer. | Yes, per setting |
| `HttpAuthBearerToken` | Does not turn authentication on, and travels verbatim in a REST header. | No |
| `WalSingleFsyncCommit` | With `true`, the acknowledgement rests on quorum durability of the proposed entry. Combined with `syncWrites: false` or `InMemoryWAL`, a crash can lose an acknowledged write. | No |
| `ApplicationDurabilityProvider` | With `null`, an application that has not durably applied an entry below the checkpoint cannot replay it after a crash. | Yes, as a shipped default |
| `EnableCheckQuorum` | With `false`, an isolated leader continues to accept writes that can never commit. This is the two-leader window behind lost acknowledged writes. | Yes |
| `AllowLegacySnapshotSenders` | With `true`, a chunk from a superseded leader cannot be fenced by term. | Yes |
| `LostAcknowledgedEntriesPolicy` | With `AcceptAndLog`, a partition that lost acknowledged entries votes and leads from the shorter log. This means that a committed entry can be overwritten. | Yes |
| `MaxPreAuthRequestBodyBytes` | Bounds the work an unauthenticated caller can cause. A higher value enlarges it. | No |

## gRPC Transport

| Property | Default | Description |
| --- | ---: | --- |
| `GrpcScheme` | `https://` | URL scheme used when opening channels to peers. Cleartext test clusters can use `http://` when unencrypted HTTP/2 support is enabled by the host. |
| `GrpcChannelsPerNode` | `4` | Number of long-lived channels and matching streaming calls per peer URL. Values below `1` become `1`; values above `64` become `64` and produce a warning. |
| `GrpcEnableMultipleHttp2Connections` | `false` | Lets each channel's handler open more than one HTTP/2 connection to a peer. With `false`, the handler multiplexes all streams over one connection. |
| `GrpcEnableSnapshotCompression` | `false` | Requests gzip encoding for unary snapshot installation and registers the matching server provider. Normal replication streams explicitly remain uncompressed. |
| `GrpcMaxMessageBytes` | `16 MiB` | Max receive size for the gRPC server and max send/receive size for pooled client channels. |
| `GrpcEnableAppendLogsCoalescing` | `false` | Coalesces append-log items that naturally queue behind an in-flight stream write into one `GrpcBatchRequestsRequest`. |
| `GrpcAppendLogsMaxCoalesceBatch` | `256` | Maximum append-log items drained into one coalesced batch frame. The byte cap for the frame is `MaxOutboundBatchBytes`. |
| `MaxOutboundQueueBytesPerPeer` | `64 MiB` | Maximum log-payload bytes queued for one peer in the outbound dispatcher. Over-budget entry-carrying append messages are dropped and retried by heartbeat/backfill; control traffic is not dropped by this budget. |
| `MaxOutboundBatchBytes` | `4 MiB` | Maximum log-payload bytes packed into one outbound transport batch frame. Must not exceed `GrpcMaxMessageBytes`. |

More channels increase per-peer concurrency. However, a channel owns a long-lived `SocketsHttpHandler` and a TCP/HTTP/2 connection. Don't increase `GrpcChannelsPerNode` until measurements show stream saturation. `GrpcEnableMultipleHttp2Connections` can raise concurrency further, with a corresponding increase in connections.

Snapshot compression trades CPU for lower network use during `SendInstallSnapshot`. It does not compress the hot append-log stream.

Append-log coalescing is backpressure-driven. An idle stream sends immediately as a batch of one; Kommander does not add a delay to wait for more work. Under sustained write load, queued append-log items are grouped after the in-flight stream write completes, reducing semaphore acquisitions and HTTP/2 frame churn.

The byte caps prevent one large `BatchRequests` frame from exceeding a peer's gRPC receive limit. Raise `GrpcMaxMessageBytes` on receivers before raising `MaxOutboundBatchBytes` or `MaxBackfillBytesPerRound` on senders. Startup validation throws a `RaftException` for a configuration where `MaxOutboundBatchBytes` or `MaxBackfillBytesPerRound` is greater than `GrpcMaxMessageBytes`.

## Partition Scaling

Kommander can run many partitions on a fixed shared executor pool.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableSharedExecutorPool` | `true` | Master switch for the shared partition executor pool. When enabled, a bounded pool drains the active partitions. Fast `CheckLeader` ticks then target only the hot set. |
| `PartitionExecutorPoolSize` | `0` | Number of pool worker threads. `0` uses `Environment.ProcessorCount`; values below `0` are clamped to `1`. |
| `CheckLeaderInterval` | `250 ms` | Fast leader-check cadence for the system partition and hot user partitions. |
| `UpdateNodesInterval` | `5000 ms` | Approximate cadence of the full safety sweep, which checks all partitions. |

The pool is fixed for the lifetime of the `RaftManager`. To change its size, change the configuration and restart the node. Size it for the partitions that are busy at the same time and for the available CPU. Don't size it for the total partition count.

See [Partition Scaling](../operations/partition-scaling.md) for sizing guidance and the relationship with quiescence.

## Queueing And Backpressure

Kommander uses explicit admission control. This puts a bound on the client traffic and the WAL pressure.

- `MaxQueuedClientProposalsPerPartition` limits pending client proposals in a partition executor.
- `MaxWalQueueDepthPerPartition` and `MaxGlobalWalQueueDepth` limit queued WAL writes before scheduler backpressure is raised.
- `MaxWalBatchSize` controls how many WAL write operations may be combined into one flush.
- `MaxWalGroupBatchPartitions` controls how many ready partitions may share one cross-partition WAL write call.

If a client proposal limit is hit, a new proposal can return `RaftOperationStatus.ProposalQueueFull`. Memory use then doesn't grow indefinitely.

## Leadership And Reads

| Property | Default | Description |
| --- | ---: | --- |
| `LeadershipBarrierTimeout` | `10 s` | Bounds the promotion barrier for a newly elected leader that inherits prior-term WAL entries. During the barrier, heartbeats can flow, but leadership is not published to applications. |
| `ProposalTimeout` | `10 s` | Bounds how long a write caller waits for a proposal outcome. A timeout does not roll back or cancel a quorum-durable proposal. |
| `WalStallStepDownTimeout` | `3 s` | Bounds how long a leader can continue to serve while its local WAL write doesn't complete. A timeout demotes the leader so callers can re-route to a replica with a healthy disk. |
| `WalStallWarnThreshold` | `500 ms` | Controls local durable-write stall logs and the peer-stall threshold used to pause backfill and snapshot transfer toward a stalled follower. |
| `SelfRepairPeerDownGrace` | `30 s` | Defers promotion-gate destructive self-repair while a voter peer is down. Keep it above normal voter restart time so a short outage does not look like proof that missing log ranges are gone. |
| `LeadershipConfirmationTimeout` | `2 s` | Bounds `ConfirmLeadershipAsync`, including its same-term quorum acknowledgement round and the wait for the local apply frontier to cover the confirmed commit index. |
| `EnableCheckQuorum` | `true` | Makes an active leader step down after losing same-term quorum contact for the configured window. This helps stale leaders fail faster. However, a linearizable local read should also use `ConfirmLeadershipAsync`. **Safety option.** With `false`, a leader that has lost contact with its voters does not step down by itself. It continues to accept writes that can never commit until it learns of a newer term. This is the two-leader window behind lost acknowledged writes. |
| `CheckQuorumIntervalMultiplier` | `0` | Multiplier applied to `HeartbeatInterval` for the check-quorum step-down window. `0` derives the window from `StartElectionTimeout`, with a floor of two heartbeat intervals. An explicit value must be at least `2` and must keep the window at or below `StartElectionTimeout`, or `Validate()` throws. Read the effective window from `CheckQuorumWindow`. |

The promotion barrier protects newly elected leaders from serving before inherited committed entries have been applied locally. If a clean failover doesn't inherit a tail, leadership publishes immediately. If prior-term entries exist above the local commit frontier, Kommander commits an internal no-op first. It then drains the inherited entries. Only after that does it publish the node as leader.

When quiescence and check-quorum are both enabled, a quiesced leader remains in the hot set. Its forced heartbeat probe then happens before the check-quorum window expires. This means that an idle partition doesn't wait for the slower full safety sweep to discover lost quorum contact.

`ConfirmLeadershipAsync` is the read-side safety API. Use it before serving authoritative local reads from a leader-owned projection. It confirms that the node has current same-term quorum contact and that its local state machine has applied through the commit index observed by that confirmation round.

## WAL Write Batching

`FairWalScheduler` can batch the writes of one partition, and it can batch writes across partitions.

| Property | Default | Description |
| --- | ---: | --- |
| `MaxWalBatchSize` | `256` | Maximum operations drained from one partition into a single WAL batch. |
| `MaxWalGroupBatchPartitions` | `64` | Maximum ready partitions coalesced into one `IWAL.Write` call. |
| `WalGroupCommitLingerMs` | `0` | Adaptive wait window that lets a WAL worker gather more ready partitions into one sync before writing. |
| `WalSingleFsyncCommit` | `true` | Removes the committed-marker sync from the client-visible `autoCommit` path by acknowledging after propose quorum durability. **Safety option.** With `true`, an `autoCommit` write is acknowledged before the leader's committed marker is on disk. The acknowledgement then rests entirely on quorum durability of the proposed entry. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, that entry is fsynced on a quorum. With `syncWrites: false` or `InMemoryWAL`, a crash can lose the acknowledged write. |
| `FanOutBeforeLocalWrite` | `true` | Overlaps follower replication with the leader's local proposed-entry WAL write. Quorum success also requires the leader's local write. That write is an fsync only on a durable adapter with `syncWrites: true`. |
| `ApplicationDurabilityProvider` | `null` | Optional floor reported by the application for the highest committed WAL index durably applied to the application's own storage. **Safety option.** With `null`, the WAL checkpoint alone bounds compaction, and an application that has not durably applied an entry below that checkpoint cannot replay it after a crash. A floor reported too high causes the same loss. |
| `WriteIOThreads` | `4` | Number of scheduler workers. Each worker can process one cross-partition group batch at a time. |
| `SqliteWalShardCount` | `0` | **Obsolete, no effect.** No code reads this option. Use the `shardCount` argument of the `SqliteWAL` constructor. |

For RocksDB, a group batch spanning many partitions is written through one `WriteBatch`, which can reduce fsync pressure significantly in many-partition deployments.

`WalGroupCommitLingerMs` can improve batch density when ready work arrives staggered. Start with a small value such as `2` ms and measure. The linger is adaptive; workers stop waiting when no additional ready partition appears.

`WalSingleFsyncCommit` is enabled by default for auto-commit writes. Kommander acknowledges after the proposed entry is durable on a quorum, then writes the committed marker lazily. Explicit two-phase writes using `autoCommit: false` keep their separate durable commit behavior.

The word durable depends on the adapter. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, it means fsynced on a quorum. With `syncWrites: false`, a crash can lose an acknowledged write. `InMemoryWAL` does no fsync. `WalSingleFsyncCommit` is classified as a safety option. Treat a change to it as a durability decision, and don't use it to tune throughput.

For SQLite, partitions are distributed across a fixed shard pool. The scheduler submits one cross-partition `IWAL.Write` call, and `SqliteWAL` groups that call by shard before writing. A batch with `P` partitions across `S` SQLite shards costs `S` transactions and fsyncs. When `shardCount` is `1`, all partitions share one shard, and the scheduler group can commit in one SQLite transaction.

`SqliteWalShardCount` is obsolete. No code reads it, and it doesn't change anything. The `shardCount` argument of the `SqliteWAL` constructor sets the count. With the default `0`, a new directory uses `Environment.ProcessorCount`. The resolved value is persisted in the directory's metadata database and becomes authoritative. When you reopen an existing directory, `0` uses that persisted value. A nonzero value that differs from it makes the constructor throw `InvalidOperationException`. A change of the count would remap partitions to different database files.

That creates a practical tuning tradeoff with three points.

- fewer SQLite shards improve batching and reduce fsync pressure
- more SQLite shards allow more independent read/write concurrency
- the shard count is fixed for a WAL data directory after initialization because changing it would remap partitions to different database files.

For more information, for example about the single-fsync fast path and crash recovery, see [WAL Commit Durability](../operations/wal-commit-durability.md).

## Dynamic Membership

Kommander supports runtime changes to cluster membership, with learners and promotion. Gossip spreads the membership data, and SWIM detects failures.

| Property | Default | Description |
| --- | ---: | --- |
| `BackfillEnabled` | `true` | Master switch for leader-driven committed-log backfill and snapshot fallback for lagging followers. |
| `BackfillThreshold` | `10` | Follower lag threshold that engages active committed-log backfill. It does not disable idle-tail or restart-regression repairs. |
| `FollowerSaturationBackoff` | `1 s` | Backoff window after a follower signals WAL saturation. |
| `MaxBackfillEntriesPerRound` | `128` | Maximum committed log entries shipped to one stale follower per backfill round. |
| `MaxBackfillBytesPerRound` | `4 MiB` | Maximum payload bytes read and shipped in one backfill round. |
| `BackfillNoProgressPauseCap` | `30 s` | Maximum pause when a follower acknowledges duplicate batches again and again, but its commit frontier doesn't advance. |
| `BackfillNoProgressAnchorFallbackShips` | `2` | Fruitless ships before the leader re-anchors at the follower's reported frontier. |
| `BackfillSeededCatchUpGraceCap` | `3 min` | Maximum grace after snapshot seeding before no-progress detection can trigger another snapshot. |
| `SnapshotReceiveSessionTtl` | `30 s` | How long an incomplete snapshot receive session may sit idle before the receiver drops its buffered state. |
| `SnapshotMaxPendingSessions` | `8` | Maximum concurrent snapshot receive sessions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum live bytes used by snapshot receive buffers, including completed buffers whose install is in progress. |
| `SnapshotStagingDirectory` | `null` | Node-private directory for snapshot spill files. With `null`, staging is in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Resident staging budget when a spill directory is configured. |
| `AllowLegacySnapshotSenders` | `false` | Allows snapshot chunks that omit `LeaderTerm`, `LeaderEndpoint`, or `LastIncludedTerm`. Use only during a controlled compatibility window. **Safety option.** With `true`, chunks that carry no leader term or endpoint are allowed. Kommander then can't fence a chunk from a superseded leader by term. |
| `SnapshotTransferStepTimeout` | `2 min` | Maximum no-progress time for one outbound snapshot transfer step. |
| `SnapshotRescueMaxConsecutiveCycles` | `3` | Consecutive non-converging rescue cycles before the leader trips a breaker. |
| `SnapshotRescueProbeInterval` | `5 min` | Probe cadence while the rescue breaker is tripped. |
| `SnapshotExportRetryCacheMaxBytes` | `64 MiB` | Maximum snapshot export cached in memory for retry. |
| `JoinTimeout` | `60 s` | Deadline for admission and initial cluster assembly during a join. |
| `JoinPromotionStallTimeout` | `5 min` | No-progress deadline while a seed join waits for learner promotion. |
| `LearnerPromotionLag` | `10` | Maximum lag that a learner can have on any partition and be caught up enough for promotion. |
| `LearnerPromotionStableWindow` | `3 s` | How long a learner must remain within `LearnerPromotionLag` before promotion to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Diagnostic warning threshold for a placement learner that remains not promotable. |
| `GossipInterval` | `5 s` | Interval between membership gossip rounds. |
| `GossipFanout` | `2` | Random peers contacted per gossip round. `0` disables gossip. |
| `PingInterval` | `1 s` | SWIM ping round interval. Set to `0` or lower to disable the detector. Must stay below `StartElectionTimeout` when quiescence is enabled. |
| `PingTimeout` | `500 ms` | SWIM direct/indirect probe timeout. |
| `IndirectPingFanout` | `2` | Number of relay peers used for indirect SWIM probes. |
| `SuspicionTimeout` | `5 s` | How long a node is `Suspect` before it becomes `Dead`. |
| `DeadMemberEvictionGrace` | `10 min` | How long a node remains `Dead` before the system-partition leader may evict it. The leader probes the endpoint once more before committing removal. |
| `EnableAutoRejoin` | `true` | Lets an evicted-but-running node automatically rejoin through the ordinary learner-to-voter path. Keep it enabled unless a remote removal must keep a running process out of the cluster. |

All three built-in transports implement direct and indirect SWIM pings. If you disable SWIM by setting `PingInterval` to `0`, also set `EnableQuiescence = false`.

## Snapshot Installation

The snapshot receive path is bounded and term-aware.

| Property | Default | Description |
| --- | ---: | --- |
| `SnapshotReceiveSessionTtl` | `30 s` | Idle timeout for an incomplete snapshot receive session. The sweep is lazy and happens when another snapshot chunk arrives. |
| `SnapshotMaxPendingSessions` | `8` | Maximum number of concurrent receive sessions buffered across all partitions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum total buffered snapshot bytes. A completed buffer counts until its partition-executor install ends. |
| `SnapshotStagingDirectory` | `null` | Node-private directory used to spill staged snapshots to disk. With `null`, staging is in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Maximum staged snapshot bytes kept resident when a spill directory is configured. `0` stages all sessions on disk. |
| `AllowLegacySnapshotSenders` | `false` | Allows peers that omit the snapshot leader-term and boundary-term fields. Keep disabled unless you are rolling through an older wire contract. **Safety option.** With `true`, chunks that carry no leader term or endpoint are allowed. Kommander then can't fence a chunk from a superseded leader by term. |
| `SnapshotTransferStepTimeout` | `2 min` | Bounds one outbound transfer step: application export, one stream read, one chunk send, or the wait for the follower's install. A step that continues to make progress gets a fresh timeout. A stuck step fails and is retried later. |
| `SnapshotChunkAckTimeout` | `15 s` | Bounds one receiver acknowledgement after the sender transmits a snapshot chunk. The follower's install is not under this bound: the leader asks for its outcome in separate calls, each bounded by this option, for as long as the install shows progress. |
| `ReseedRequestTimeout` | `3 min` | Bounds a follower-initiated forced reseed snapshot. If it expires, the follower releases held applies and can request reseed again. |

The final snapshot chunk is installed on the partition's single-writer executor. That puts four steps in one serial order with the rest of the partition state machine.

- Stale-leader rejection.
- Application import.
- Durable checkpoint-boundary writes.
- Apply-frontier seeding.

See [Snapshot Installation](../operations/snapshot-installation.md) for the receive contract and import requirements.

## Thread-Free Embedded Mode

Kommander's browser target frameworks use a thread-free build for hosts that cannot create OS threads, such as single-threaded `browser-wasm`.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableHostPumpedScheduling` | `true` | An async host pump drives the partition executor pool, the WAL write scheduler, and the outbound dispatcher. Leave enabled for browser hosts unless a deterministic harness drives the node itself. |
| `EnableInternalSchedulingThreads` | `false` | In the thread-free build, validation fails if this is `true`. `Thread.Start` is unavailable there. |
| `EnableSharedExecutorPool` | `true` | Required in the thread-free build. Dedicated partition threads are not available. |

Browser builds leave out six components.

- Server transports.
- gRPC clients.
- RocksDB.
- SQLite.
- Multicast discovery.
- Certificate-based transport security.

Use `InMemoryWAL` and `StaticDiscovery`, with the REST client or the in-memory transport.

See [Thread-Free Embedded Mode](../guides/thread-free-embedded-mode.md) for build settings and runtime limits.

## Automatic Leader Balancing

The optional leader balancer is active only on the current system-partition leader. It balances the leader count first and the measured partition load second. Its data comes from the fresh load report of each node, through gossip. It transfers leadership through the normal Raft handoff path. It does not move data or change partition ranges.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableLeaderBalancer` | `false` | Enables the load report of each node and the balancing passes. Configure it in the same way on all nodes. |
| `EnableLoadReports` | `false` | Explicit opt-in for load-report gossip. Use it to get leader hints and remote partition load signals while the balancer is off. |
| `LeaderBalancerReportInterval` | `5 s` | **Obsolete, no effect.** No code reads this option. A node builds and gossips its report once per gossip round. This means that `GossipInterval` sets the real cadence. |
| `LeaderBalancerInterval` | `30 s` | Controller balancing-pass cadence. |
| `LeaderBalancerReportTtl` | `20 s` | Maximum report age accepted by the controller. Keep it above `GossipInterval`. |
| `CountDeadband` | `1` | Leader-count tolerance used to avoid unnecessary moves. |
| `LoadImbalanceThreshold` | `0.25` | Load-skew threshold for count-neutral swaps. |
| `MinLeaderStabilityMs` | `5000 ms` | Stability gate for newly elected leaders. |
| `MoveCooldown` | `60 s` | Per-partition cooldown after success or timeout. |
| `MaxMovesPerPass` | `4` | Per-pass planning limit. |
| `MaxConcurrentTransfers` | `2` | Cluster-wide in-flight transfer limit. |
| `SuggestionTimeout` | `15 s` | Deadline for a fresh load report to confirm a suggestion. |
| `LeaderBalancerOpsWeight` | `1.0` | Throughput contribution to the load score. |
| `LeaderBalancerQueueWeight` | `0.5` | Queue-pressure contribution to the load score. |
| `EnableSlowNodeAvoidance` | `false` | Enables automatic leadership drain from nodes whose WAL commit wait is much worse than their peers. |
| `SlowNodeMultiplier` | `3.0` | Relative threshold against the cluster median WAL commit wait. |
| `SlowNodeFloorMs` | `10 ms` | Absolute latency floor. A node below it isn't a slow candidate. |
| `SlowNodeMinSamples` | `20` | Minimum recent WAL group-batch observations before classification. |
| `SlowNodeObservationTtl` | `30 s` | Age limit for the commit-wait observation used by the classifier. |
| `SlowNodeEnterPasses` | `3` | Consecutive bad passes before classification. |
| `SlowNodeExitPasses` | `6` | Consecutive clean passes before release. |

For more information, see [Automatic Leader Balancing](../operations/leader-balancing.md).

## Replica Placement

Replica placement controls which nodes host each user partition.

| Property | Default | Description |
| --- | ---: | --- |
| `ReplicationFactor` | `0` | Target number of voter replicas per user partition. `0` means full replication across all roster voters. |
| `EnablePlacementRebalancer` | `false` | Master switch for ongoing placement, including conversion of legacy full-replication ranges to explicit replica sets. Initial placement honors `ReplicationFactor` even when it is disabled, and in-flight transitions complete. |
| `PlacementPassInterval` | `5 s` | Placement-controller cadence on the system-partition leader. This is separate from `LeaderBalancerInterval`. |
| `MaxReplicaMovesPerPass` | `4` | Maximum new add/remove placement moves initiated in one pass. |
| `MaxConcurrentReplicaTransfers` | `1` | Balance-class move budget for ranges with a learner or removing replica. |
| `MaxConcurrentReplicaRepairs` | `3` | Repair-class move budget for under-replicated ranges and decommission evacuation. |
| `DecommissionDrainTimeout` | `2 min` | Drain-first leave timeout before a `Leaving` member rolls back to `Voter`. |
| `ReplicaCountDeadband` | `1` | Replica-count imbalance tolerated before balancing moves are planned. Repairs for under-replicated ranges bypass the deadband. |
| `Zone` | `null` | Optional zone or rack hint for this node. Placement prefers spreading a range's replicas across distinct zones when hints exist. |
| `LearnerPromotionLag` | `10` | Maximum lag at which a learner replica is considered caught up. |
| `LearnerPromotionStableWindow` | `3 s` | Stable catch-up window before a learner replica is promoted to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Diagnostic warning threshold for a learner that remains not promotable. |

`ReplicationFactor = 0` means the legacy behavior, where all committed roster voters host all user partitions. When RF is greater than `0`, each range records a replica set in the committed partition map. Quorum is then computed over the voter replicas of that range.

An existing range can have an empty replica set after a replication factor starts to apply. With `EnablePlacementRebalancer = true`, the controller first records the current roster voters as the explicit replica set. Quorum doesn't change in this step. The controller then converges toward the target RF. With the rebalancer disabled, the range remains fully replicated, and a voter that joins adds another copy. Use `GetPartitionsAwaitingPlacement()` or `raft.placement.ranges_awaiting_initial` to find these ranges.

Prefer odd RF values. RF 4 usually costs more than RF 3, and it tolerates the same number of failures. Both require a majority, and both tolerate one failed replica.

For more information, see [Replica Placement](../guides/replica-placement.md).

## Partition Quiescence

Quiescence suppresses per-partition heartbeat traffic for idle partitions. A leader sends a final quiesce marker, then followers rely on SWIM node liveness until the partition wakes up again.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableQuiescence` | `true` | Enables quiescence for idle partitions. Set it to `false` for periodic per-partition heartbeats at the heartbeat interval. |
| `QuiesceAfter` | `1500 ms` | How long a partition must be idle before it quiesces. During that time, no proposal is unresolved, and all peers are at the committed frontier. Settled tickets kept for lookup do not extend the wait. |
| `PingInterval` | `1 s` | SWIM probe cadence used by quiesced followers to detect leader-node failure. Must be greater than `0` and lower than `StartElectionTimeout` when quiescence is enabled. |
| `SuspicionTimeout` | `5 s` | Time from `Suspect` to `Dead`. Quiesced failover starts at `Suspect`. It doesn't wait for `Dead`. |
| `StartElectionTimeout` | `2000 ms` | Lower election timeout bound. `PingInterval` must be below this while quiescence is enabled. |

## Executor Drain Quanta

The `MaxDrainQuantum*` settings tune how many operations each partition executor drains per wake cycle for each of the four work classes.

- control
- replication
- client
- maintenance.

Higher control and replication quanta help Raft protocol traffic stay ahead of client floods. In most deployments, the defaults are the right starting point.

## Timing Notes

These timing behaviors matter for operators and test authors.

- `HeartbeatInterval` and `CheckLeaderInterval` must both stay below `StartElectionTimeout`. Heartbeats are sent from the `CheckLeader` timer pass. If either interval is at or above the lower election timeout, followers time out before the next heartbeat, and leadership churns indefinitely.
- `RecentHeartbeat` must stay below `HeartbeatInterval`. If the de-dup window is equal to or greater than the heartbeat cadence, timer-driven heartbeats can be skipped continuously and follower repair stops making progress.
- `ElectionTimeoutSeed` lets each partition derive its election timeout randomness from a deterministic seed combined with the partition id and the local node id. That makes election behavior reproducible in tests. The node id gives each node a separate sequence. This means that a split vote can break, even with a fixed seed.
- `RecentHeartbeat` throttles heartbeats per `(node, partition)` pair using monotonic time. One busy partition then can't suppress heartbeats for the other partitions on the same follower. HLC clock skew also doesn't affect the heartbeat de-dup decision.
