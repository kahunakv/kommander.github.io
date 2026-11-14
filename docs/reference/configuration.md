# Configuration

Use this page to look up a setting of `RaftConfiguration`. You do not need to read it from top to bottom. A new node needs only a few settings. The [Getting Started](../getting-started.md) example sets only `NodeName`, `NodeId`, `Host`, `Port`, and `InitialPartitions`, and keeps the defaults for everything else.

Change another setting when a guide or a metric tells you to. The guide for each feature explains when its settings matter.

`RaftConfiguration` controls node identity, network behavior, election timing, and fair WAL scheduler workers. The first table lists every option. The sections after it repeat options by feature, for example Transport Security, Replica Placement, and Partition Quiescence, and add detail that matters for that feature.

Most durations are `TimeSpan` values. `StartElectionTimeout`, `EndElectionTimeout`, `SlowRaftStateMachineLog`, and the options whose names end in `Ms` are plain numbers of milliseconds. `HttpTimeout` is a number of seconds.

Options marked **Safety option** can break a Raft safety or durability guarantee, or leave the transport unauthenticated. Do not tune them for throughput. See [Safety Option Audit](#safety-option-audit). Options marked **No effect** exist on the type, but no code reads them.

| Property | Default | Description |
| --- | ---: | --- |
| `NodeName` | machine name | Stable node name used when deriving a node id. |
| `NodeId` | `0` | Integer node id. `0` or a negative value means derive from `NodeName`. |
| `Host` | `null` | Host advertised as part of the node endpoint. |
| `Port` | `0` | Port advertised as part of the node endpoint. |
| `InitialPartitions` | `1` | Number of initial user partitions. Partition `0` is reserved; application partitions start at `1`. |
| `MaxPartitions` | `0` | Optional cluster-wide limit on live data partitions. `0` means no limit. Configure the same value on every node. |
| `HttpScheme` | `https://` | Scheme used by `RestCommunication`. With a REST or gRPC transport, startup throws `RaftException` when this is `http://` while `TransportSecurity.RequireTls` is `true`. |
| `GrpcScheme` | `https://` | Scheme prepended to peer endpoints when opening gRPC channels. Use `http://` only for cleartext HTTP/2 test environments. |
| `TransportSecurity` | new options object | Transport security and node authentication settings for network transports. **Safety option.** The shipped `NodeAuthenticationMode` is `Disabled`: peers are not authenticated, and anything that can reach the transport can send append and vote requests, which is enough to rewrite committed state. Use `SharedSecret` or `MutualTls` in production. See [Transport Security](#transport-security). |
| `HttpAuthBearerToken` | empty | Obsolete bearer token for REST requests. Use `TransportSecurity.SharedSecret` instead. **Safety option.** Setting it does not turn authentication on: with `NodeAuthenticationMode = Disabled`, peers stay unauthenticated. `RestCommunication` also sends the token verbatim in a bearer header on every request unless the mode is `MutualTls`, so anything that can read the traffic can read it. |
| `HttpTimeout` | `5` | REST request timeout in seconds. |
| `HttpVersion` | `2.0` | REST HTTP version. |
| `HeartbeatInterval` | `500 ms` | Leader heartbeat interval. |
| `RecentHeartbeat` | `100 ms` | Per-partition heartbeat throttle window for leader heartbeats sent to a follower. Must be lower than `HeartbeatInterval`; `TimeSpan.Zero` disables the de-dup window. |
| `VotingTimeout` | `1500 ms` | Candidate vote wait timeout. |
| `CheckLeaderInterval` | `250 ms` | Leader election supervision interval. |
| `TimerInitialDelay` | `2500 ms` | Initial delay before periodic Raft timers start firing. |
| `UpdateNodesInterval` | `5000 ms` | How often the node refreshes its discovery and membership view. Also the approximate cadence of the full safety sweep over every partition. |
| `StartElectionTimeout` | `2000 ms` | Lower election timeout bound. |
| `EndElectionTimeout` | `4000 ms` | Upper election timeout bound. |
| `StartElectionTimeoutIncrement` | `100 ms` | **Obsolete, no effect.** No code reads this option. There is no election backoff: Kommander re-draws each timeout at random between `StartElectionTimeout` and `EndElectionTimeout`. |
| `EndElectionTimeoutIncrement` | `200 ms` | **Obsolete, no effect.** No code reads this option. There is no election backoff: Kommander re-draws each timeout at random between `StartElectionTimeout` and `EndElectionTimeout`. |
| `ElectionTimeoutSeed` | `null` | Optional deterministic seed for partition election timeout randomization. Use in tests and simulations when you need reproducible leader-election timing. |
| `TickSource` | system monotonic clock | Monotonic tick source used by elapsed-time gates. Production should keep the default; deterministic simulations replace it with a virtual clock. |
| `EnableInternalTimers` | `true` | When `false`, wall-clock timers are not registered and an external driver must trigger timer work. Intended for deterministic simulations only. |
| `EnableInternalSchedulingThreads` | `true` (`false` in thread-free builds) | When `false`, partition executors, WAL writes, and outbound dispatchers do not create their own scheduling threads. Intended for deterministic simulations only. |
| `EnableHostPumpedScheduling` | `true` in thread-free builds | Browser/thread-free build option that pumps partition executors, WAL writes, and outbound dispatch from async continuations on the host scheduler instead of OS threads. Exists only in `KOMMANDER_THREAD_FREE` builds. |
| `InvariantChecks` | build-dependent | Controls built-in consensus invariant checks. Default policy throws in debug builds and logs/counts in release builds. Process-wide: in a process with several `RaftManager` instances, the last one started wins. |
| `SlowRaftStateMachineLog` | `50 ms` | Slow partition state-machine operation warning threshold. |
| `SlowRaftWALMachineLog` | `25 ms` | **Obsolete, no effect.** The source marks it reserved, and no code reads it. Use `WalStallWarnThreshold` to report stalled WAL writes. |
| `ReadIOThreads` | `8` | Fair scheduler workers for synchronous WAL reads. |
| `WriteIOThreads` | `4` | Fair scheduler workers for synchronous WAL writes. |
| `MaxQueuedClientProposalsPerPartition` | `2048` | Per-partition client proposal queue limit. When full, new proposals are rejected with `ProposalQueueFull`. Set to `0` or lower to disable the limit. |
| `MaxWalQueueDepthPerPartition` | `4096` | Per-partition WAL scheduler pending-write depth limit. When exceeded, WAL backpressure is propagated instead of allowing unbounded growth. |
| `MaxGlobalWalQueueDepth` | `0` | Global WAL scheduler pending-write depth limit across all partitions. `0` disables the global cap and keeps only per-partition limits. |
| `MaxWalBatchSize` | `256` | Maximum WAL write operations grouped into one storage flush. Larger batches reduce call overhead but can increase individual write latency. |
| `SqliteWalShardCount` | `0` | **Obsolete, no effect.** No code reads this option. Use the `shardCount` argument of the `SqliteWAL` constructor. See [WAL Write Batching](#wal-write-batching). |
| `MaxWalGroupBatchPartitions` | `64` | Maximum number of ready partitions coalesced into one cross-partition WAL write call. For RocksDB this can reduce many partition writes to one `db.Write` / fsync. For SQLite this allows the adapter to group writes by shard. |
| `WalGroupCommitLingerMs` | `0` | Adaptive WAL group-commit linger window in milliseconds. Values above `0` let a write worker briefly gather more ready partitions before issuing one storage sync. |
| `WalSingleFsyncCommit` | `true` | Enables the auto-commit single-fsync fast path. Acknowledges when the proposed entry is quorum-durable and writes the committed marker lazily. **Safety option.** With `true`, an `autoCommit` write is acknowledged before the leader's committed marker is on disk, so the acknowledgement rests entirely on quorum durability of the proposed entry. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, that entry is fsynced on a quorum. With `syncWrites: false` or `InMemoryWAL`, a crash can lose the acknowledged write. |
| `FanOutBeforeLocalWrite` | `true` | Lets a leader send a proposal to followers while its own WAL proposed write is queued, instead of waiting for the local proposed write to finish first. The leader still waits for its own proposed write before returning success. That write is an fsync only on a durable adapter with `syncWrites: true`. |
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
| `GrpcMaxMessageBytes` | `16 MiB` | Maximum gRPC message this node sends and accepts. Keep `MaxOutboundBatchBytes` and `MaxBackfillBytesPerRound` below this value on every peer. |
| `GrpcEnableAppendLogsCoalescing` | `false` | Enables backpressure-driven coalescing of queued append-log stream writes into bounded gRPC batch frames. |
| `GrpcAppendLogsMaxCoalesceBatch` | `256` | Maximum append-log items sent in one coalesced gRPC batch frame. Only applies when `GrpcEnableAppendLogsCoalescing` is enabled. |
| `MaxOutboundQueueBytesPerPeer` | `64 MiB` | Maximum entry-payload bytes queued for one outbound peer. When exceeded, entry-carrying `AppendLogs` messages are dropped and later retried; control messages and empty heartbeats still pass. |
| `MaxOutboundBatchBytes` | `4 MiB` | Maximum log-payload bytes packed into one outbound `BatchRequests` frame. Values at or below `0` disable the byte cap. |
| `EnableSharedExecutorPool` | `true` | Lets user partitions share a bounded executor pool instead of each partition owning a dedicated OS thread. Also enables hot-set `CheckLeader` ticks. |
| `PartitionExecutorPoolSize` | `0` | Worker count for the shared partition executor pool. `0` resolves to `Environment.ProcessorCount`; values below `0` are clamped to `1`. |
| `EnableQuiescence` | `true` | Allows idle partitions to suppress per-partition heartbeats and rely on SWIM node liveness until new work arrives. |
| `QuiesceAfter` | `1500 ms` | Idle duration before a leader quiesces a partition. Requires no unresolved proposal and every peer at the committed frontier. Settled tickets kept for lookup do not prevent quiescence. |
| `LeadershipBarrierTimeout` | `10 s` | Maximum time a newly elected leader waits for its internal promotion barrier to commit before reverting to follower. Must be positive. |
| `ProposalTimeout` | `10 s` | Maximum time a caller waits for `ReplicateLogs` or `ReplicateCheckpoint` to reach a terminal status. The proposal is not cancelled when this fires; the result is indeterminate and is reported as `ProposalTimeout`. Must be positive. |
| `WalStallStepDownTimeout` | `3 s` | How long a leader's local WAL write may remain unanswered before it steps down and refuses to campaign again until the write completes. `TimeSpan.Zero` disables the watchdog and candidacy gate. |
| `WalStallWarnThreshold` | `500 ms` | Age at which pending WAL writes are reported as stalls and peer WAL-stall protection activates. `TimeSpan.Zero` disables only the log lines; peer rules use `500 ms`. |
| `SelfRepairPeerDownGrace` | `30 s` | Grace window before promotion-gate self-repair can perform destructive repair while a voter peer is not alive. Set above expected voter restart time; `TimeSpan.Zero` disables the grace. |
| `LeadershipConfirmationTimeout` | `2 s` | Maximum time `ConfirmLeadershipAsync` waits for quorum confirmation and local apply catch-up before returning `false`. |
| `EnableCheckQuorum` | `true` | When enabled, a leader steps down if it has not heard same-term acknowledgements from a majority for the configured check-quorum window. **Safety option.** With `false`, a leader that has lost contact with its voters does not step down on its own. It keeps accepting writes that can never commit until it learns of a newer term: the two-leader window behind lost acknowledged writes. |
| `CheckQuorumIntervalMultiplier` | `0` | Number of heartbeat intervals used as the check-quorum step-down window when `EnableCheckQuorum` is enabled. `0` derives the window from `StartElectionTimeout`. An explicit value must be at least `2`, and `HeartbeatInterval` times the value must not exceed `StartElectionTimeout`, or `Validate()` throws. With the default timings, the largest valid value is `4`. |
| `CheckQuorumWindow` | derived | Read-only effective window: `HeartbeatInterval` times the multiplier when the multiplier is above `0`, otherwise `StartElectionTimeout` with a floor of two heartbeat intervals. |
| `BackfillEnabled` | `true` | Master switch for leader-driven backfill and snapshot fallback for lagging followers. Set to `false` only when a consumer owns catch-up by another path. |
| `BackfillThreshold` | `10` | Follower lag threshold that engages the actively-behind backfill trigger. This is not a disable switch; use `BackfillEnabled` to turn backfill off. |
| `FollowerSaturationBackoff` | `1 s` | How long a leader pauses entry-carrying backfill to a follower after that follower reports WAL saturation. Heartbeats continue. |
| `MaxBackfillEntriesPerRound` | `128` | Maximum committed log entries shipped to one stale follower per backfill round. |
| `MaxBackfillBytesPerRound` | `4 MiB` | Maximum payload bytes materialized for one backfill batch. The batch still contains one entry when a single entry exceeds the limit. |
| `BackfillNoProgressPauseCap` | `30 s` | Maximum exponential pause between backfill batches when a follower acknowledges batches without advancing its commit frontier. |
| `BackfillNoProgressAnchorFallbackShips` | `2` | Fruitless backfill ships before the leader anchors the next batch at the follower's reported commit frontier instead of `nextIndex`. Values at or below `0` disable this fallback. |
| `BackfillSeededCatchUpGraceCap` | `3 min` | Maximum extra grace after a successful snapshot install before the no-progress probe can escalate to another snapshot. `TimeSpan.Zero` disables the grace. |
| `SnapshotReceiveSessionTtl` | `30 s` | Idle timeout for an incomplete snapshot receive session. Expiry runs lazily on later snapshot receives. |
| `SnapshotMaxPendingSessions` | `8` | Maximum concurrent snapshot receive sessions buffered by one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum total bytes buffered by active and installing snapshot receive sessions. |
| `SnapshotStagingDirectory` | `null` | Node-private directory used to spill snapshot receive sessions to disk. `null` keeps all staged snapshot bytes in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Resident snapshot-staging budget when `SnapshotStagingDirectory` is set. `0` stages every session on disk. |
| `AllowLegacySnapshotSenders` | `false` | Compatibility switch for peers that do not send snapshot leader and boundary metadata. Keep disabled for normal clusters. **Safety option.** With `true`, Kommander accepts chunks that carry no leader term or endpoint, so it cannot fence a chunk from a superseded leader by term. |
| `LostAcknowledgedEntriesPolicy` | `Quarantine` | What a partition does when its WAL restore finds it may have lost entries it had acknowledged. `Quarantine` withholds votes and candidacy until a leader repairs the log. `AcceptAndLog` logs the loss at Critical and runs normally, for a single-voter partition that would otherwise stay leaderless. **Safety option.** With `AcceptAndLog`, the partition votes and leads from the shorter log, so a candidate that never had a lost committed entry can overwrite it. Of the built-in adapters, only `RocksDbWAL` records the evidence for this check; see [WAL Adapters](./adapters.md#wal-adapters). |
| `SnapshotTransferStepTimeout` | `2 min` | Maximum time one outbound snapshot-transfer step may spend without progress. A hung export, stream read, chunk send, or follower install fails the attempt so normal retry/backoff can continue. |
| `SnapshotChunkAckTimeout` | `15 s` | Maximum time to wait for one snapshot chunk acknowledgement. The effective per-chunk bound is the smaller of this value and `SnapshotTransferStepTimeout`. |
| `ReseedRequestTimeout` | `3 min` | Maximum time a follower-requested reseed may keep committed applies held while the leader produces and ships the forced snapshot. Expiry resumes local delivery and the follower may request reseed again. |
| `SnapshotRescueMaxConsecutiveCycles` | `3` | Consecutive below-floor snapshot rescue cycles before the leader trips a convergence breaker for that follower. Values at or below `0` disable the breaker. |
| `SnapshotRescueProbeInterval` | `5 min` | Probe cadence after the snapshot rescue breaker trips. Values at or below `0` disable probes until the follower converges by another path. |
| `SnapshotExportRetryCacheMaxBytes` | `64 MiB` | Maximum leader-side snapshot export cached for retries at the same index. Larger exports stream chunk-by-chunk without caching. |
| `MaxPreAuthRequestBodyBytes` | `32 MiB` | Maximum REST request body read and digested before a shared-secret signature is verified. Larger bodies are refused with 413. **Safety option.** This bounds the work an unauthenticated caller can cause, because every byte below the limit is read and buffered on an unproven credential. Raising it, on a host that has also raised its own request limit, enlarges that work. |
| `JoinTimeout` | `60 s` | Liveness deadline for seed admission and initial partition-map assembly. `JoinCluster` throws `TimeoutException` when it expires. It does not limit a learner that is still making catch-up progress. |
| `JoinPromotionStallTimeout` | `5 min` | Maximum time a seed-joining learner may show no catch-up progress while waiting for voter promotion. A failed admitted joiner is withdrawn from the roster. |
| `LearnerPromotionLag` | `10` | Maximum lag a learner may have on any partition and still be considered caught up enough for promotion. |
| `LearnerPromotionStableWindow` | `3 s` | How long a learner must remain within `LearnerPromotionLag` before promotion to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Time a placement-added learner may remain not promotable before the placement controller logs a diagnostic warning. It does not change promotion decisions. |
| `GossipInterval` | `5 s` | Interval between membership gossip rounds. |
| `GossipFanout` | `2` | Random peers contacted per gossip round. `0` disables gossip. |
| `PingTimeout` | `500 ms` | SWIM direct/indirect probe timeout. |
| `IndirectPingFanout` | `2` | Number of relay peers used for indirect SWIM probes. |
| `SuspicionTimeout` | `5 s` | How long a node stays `Suspect` before becoming `Dead`. |
| `DeadMemberEvictionGrace` | `10 min` | How long a node remains `Dead` before the system-partition leader may evict it. The eviction path performs a final direct probe before committing removal. |
| `EnableAutoRejoin` | `true` | Allows a running node that discovers it was removed from the committed roster to automatically run the join flow again instead of remaining `NotMember`. |
| `PingInterval` | `1 s` | SWIM ping round interval. Set to `0` or lower to disable the detector. Must be greater than `0` and lower than `StartElectionTimeout` when `EnableQuiescence` is `true`. |
| `EnableLeaderBalancer` | `false` | Enables automatic redistribution of partition leadership across live voters. |
| `EnableLoadReports` | `false` | Explicitly enables gossip of partition leadership and load reports even when the leader balancer is off. Reports are also enabled automatically by leader balancing, placement rebalancing, or a nonzero global `ReplicationFactor`. |
| `LoadReportsEnabled` | derived | Read-only effective switch. `true` when `EnableLoadReports`, `EnableLeaderBalancer`, or `EnablePlacementRebalancer` is `true`, or when `ReplicationFactor` is above `0`. |
| `LeaderBalancerReportInterval` | `5 s` | **Obsolete, no effect.** No code reads this option. A node builds and gossips its report once per gossip round, so `GossipInterval` sets the real cadence. |
| `LeaderBalancerInterval` | `30 s` | How often the system-partition leader runs a balancing pass. |
| `LeaderBalancerReportTtl` | `20 s` | Maximum report age accepted by the balancer. Keep it above `GossipInterval`, because a node produces one report per gossip round. `Validate()` does not check this. |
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
| `SlowNodeFloorMs` | `10 ms` | Absolute WAL commit-wait floor below which a node is never considered slow, even if its ratio to the median is high. |
| `SlowNodeMinSamples` | `20` | Minimum WAL group-batch observations required before a node can be classified. Quiet or newly restarted nodes remain unknown instead of being drained. |
| `SlowNodeObservationTtl` | `30 s` | Maximum age of the most recent commit-wait observation before a node is treated as unknown. |
| `SlowNodeEnterPasses` | `3` | Consecutive balancer passes a node must look slow before it is classified as degraded. |
| `SlowNodeExitPasses` | `6` | Consecutive clean passes required before a classified node is released. |
| `ReplicationFactor` | `0` | Target voter replicas per user partition. `0` means legacy full replication across every roster voter. |
| `EnablePlacementRebalancer` | `false` | Enables ongoing replica placement repair, trim, balancing, and conversion of legacy full-replication ranges to explicit placement. In-flight transitions still complete when disabled. |
| `PlacementPassEnabled` | derived | Read-only effective switch for placement passes. `true` when `ReplicationFactor` is above `0` or `EnablePlacementRebalancer` is `true`. |
| `PlacementPassInterval` | `5 s` | Cadence for placement-controller passes on the system-partition leader. Independent of the leader-balancer timer. Non-positive disables the timer, but event-driven kicks can still run. |
| `MaxReplicaMovesPerPass` | `4` | Maximum new replica placement moves started in one controller pass across repair and balance priorities. |
| `MaxConcurrentReplicaTransfers` | `1` | Maximum balance-class replica transfers allowed in flight at once. Repair work has a separate budget. |
| `MaxConcurrentReplicaRepairs` | `3` | Maximum repair-class replica moves allowed in flight at once, such as re-replication after node loss or decommission drain. |
| `DecommissionDrainTimeout` | `2 min` | Maximum time `RequestLeaveAsync` waits for replica evacuation after committing the local member as `Leaving`. On expiry the role is rolled back to `Voter` and the leave reports `DrainTimedOut`. |
| `ReplicaCountDeadband` | `1` | Per-node replica-count imbalance tolerated before balancing moves are emitted. Under-replication repairs ignore it. |
| `Zone` | `null` | Optional locality hint for the local node. The placement planner prefers distinct zones when hints are available. |
| `CompactEveryOperations` | `10000` | Committed operations between automatic WAL compaction triggers per partition. Set to `0` or lower to disable automatic compaction. A pass removes only entries below the partition's last checkpoint, so a deployment that never calls `ReplicateCheckpoint` and never installs a snapshot never compacts. |
| `CompactNumberEntries` | `100` | Max entries the WAL adapter is asked to remove per `CompactLogsOlderThan` call. Values below `1` are treated as `1`. |
| `MaxEntriesPerCompaction` | `5000` | Upper bound on entries removed during one triggered compaction pass before yielding. Values below `CompactNumberEntries` are treated as `CompactNumberEntries`. |
| `CompactionLiveReplicaLagBudget` | `1000000` | Minimum entry depth retained below the checkpoint for a lagging replica. The time window can raise the effective budget. Values at or below `0` disable the hold on that node. |
| `CompactionLiveReplicaLagWindow` | `3 min` | Recent committed history used to raise the live-replica retention budget with the write rate. `TimeSpan.Zero` uses the entry count alone. |
| `CompactionLiveReplicaLagCap` | `10000000` | Maximum entries by which the time window can raise live-replica retention. Values at or below `0` disable the window. |
| `CompactionSilentPeerRetentionWindow` | `2 min` | How long compaction keeps a bounded log tail for a peer that stopped answering, so a short restart can catch up from the log instead of immediately requiring a snapshot. `TimeSpan.Zero` disables the hold. |
| `CompactionDurabilityClampReportInterval` | `60 s` | Rate limit and stall threshold for warnings when `ApplicationDurabilityProvider` clamps compaction. Values at or below `0` keep only streak start and end log lines. |

## Transport Security

`TransportSecurity` is a nested `RaftTransportSecurityOptions` object used by network transports such as REST and gRPC.

| Property | Default | Description |
| --- | ---: | --- |
| `NodeAuthenticationMode` | `Disabled` | Node-to-node authentication mode. Supported values are `Disabled`, `SharedSecret`, and `MutualTls`. **Safety option.** With `Disabled`, peers are not authenticated: anything that can reach the transport can send append and vote requests, which is enough to rewrite committed state. |
| `SharedSecret` | `null` | Shared cluster secret used for signed node-to-node requests when `NodeAuthenticationMode` is `SharedSecret`. |
| `HeaderName` | `X-Kommander-Cluster-Auth` | HTTP header or transport metadata name that carries the request signature. |
| `RequireTls` | `true` | Reject non-TLS network transport requests when authentication requires secure transport. Startup also throws when this is `true` and `HttpScheme` is `http://`. **Safety option.** With `false`, replication traffic may travel in cleartext, so log payloads and any shared secret on the wire are readable by anything on the path. |
| `AllowInsecureCertificateValidation` | `false` | Development-only certificate validation bypass for client transports. Do not enable in production. **Safety option.** With `true`, peer certificates are not validated, so TLS proves nothing about who the peer is. |
| `AllowedClockSkew` | `60 s` | Maximum clock skew allowed when validating signed requests. |
| `TrustedServerCertificateThumbprints` | empty | Optional SHA-256 thumbprint allow-list for peer server certificates used by outbound REST and gRPC clients. |
| `TrustedClientCertificateThumbprints` | empty | SHA-256 thumbprint allow-list for peer client certificates used by incoming `MutualTls` requests. An empty list accepts any certificate that completes the TLS handshake, so an embedded host whose listener does not validate certificates trusts every certificate. `Kommander.Server` refuses to start in `MutualTls` mode with an empty list. |
| `ClientCertificatePath` | `null` | Path to the PKCS#12 client certificate this node presents to peers in `MutualTls` mode. |
| `ClientCertificatePassword` | `null` | Password for `ClientCertificatePath`. Empty is valid for password-less archives. |
| `ClientCertificate` | `null` | Pre-loaded `X509Certificate2` for embedded hosts. Takes precedence over `ClientCertificatePath` and is not bound by the server CLI. |

The configuration still supports `HttpAuthBearerToken` for legacy compatibility. Internally, `GetEffectiveTransportSecurity()` falls back to that bearer token when `TransportSecurity.SharedSecret` is not set and `NodeAuthenticationMode` is not `MutualTls`.

`MutualTls` requires a client certificate and cannot be combined with `AllowInsecureCertificateValidation`. The certificate is loaded once and retained by long-lived REST and gRPC handlers, so certificate rotation requires rolling the trust lists first and restarting nodes with the new certificate.

`GetTransportAuthenticator()` captures the effective security at first use. If you change `TransportSecurity` after that, call `InvalidateTransportAuthenticator()`. There is no automatic invalidation.

## Safety Option Audit

At startup, `RaftManager` calls `RaftConfiguration.GetSafetyOptionDeviations()`. The audit reports valid settings that leave a known safety or liveness fence off or weakened. It does not throw and it does not change configuration values; `Validate()` still owns invalid-value failures.

Each reported deviation includes:

- the option name
- the option kind: `Safety` or `Liveness`
- the current value
- the value that keeps the fence on
- the operational hazard.

Examples include disabled transport authentication, `EnableCheckQuorum = false`, no `ApplicationDurabilityProvider`, disabled backfill, disabled snapshot rescue breakers, an unbounded outbound queue, or a disabled live-replica compaction hold.

Use these startup logs as a deployment audit. A shipped default may be informational, while a setting explicitly weakened by the application should be reviewed before production use.

`RaftSafetyOptionAudit.Classification` assigns every option one of six kinds: `Safety`, `Liveness`, `Performance`, `Deployment`, `Diagnostics`, or `Derived`. Eight options are `Safety`:

| Option | Hazard | Reported at startup |
| --- | --- | --- |
| `TransportSecurity` | `NodeAuthenticationMode = Disabled` leaves peers unauthenticated, so anything that can reach the transport can rewrite committed state. `RequireTls = false` exposes payloads and secrets on the path. `AllowInsecureCertificateValidation = true` means TLS proves nothing about the peer. | Yes, per setting |
| `HttpAuthBearerToken` | Does not turn authentication on, and travels verbatim in a REST header. | No |
| `WalSingleFsyncCommit` | With `true`, the acknowledgement rests on quorum durability of the proposed entry. Combined with `syncWrites: false` or `InMemoryWAL`, a crash can lose an acknowledged write. | No |
| `ApplicationDurabilityProvider` | With `null`, an application that has not durably applied an entry below the checkpoint cannot replay it after a crash. | Yes, as a shipped default |
| `EnableCheckQuorum` | With `false`, an isolated leader keeps accepting writes that can never commit: the two-leader window behind lost acknowledged writes. | Yes |
| `AllowLegacySnapshotSenders` | With `true`, a chunk from a superseded leader cannot be fenced by term. | Yes |
| `LostAcknowledgedEntriesPolicy` | With `AcceptAndLog`, a partition that lost acknowledged entries votes and leads from the shorter log, so a committed entry can be overwritten. | Yes |
| `MaxPreAuthRequestBodyBytes` | Bounds the work an unauthenticated caller can cause. A higher value enlarges it. | No |

## gRPC Transport

| Property | Default | Description |
| --- | ---: | --- |
| `GrpcScheme` | `https://` | URL scheme used when opening channels to peers. Cleartext test clusters can use `http://` when unencrypted HTTP/2 support is enabled by the host. |
| `GrpcChannelsPerNode` | `4` | Number of long-lived channels and matching streaming calls per peer URL. Values below `1` become `1`; values above `64` become `64` and produce a warning. |
| `GrpcEnableMultipleHttp2Connections` | `false` | Lets each channel's handler open more than one HTTP/2 connection to a peer instead of multiplexing every stream over one connection. |
| `GrpcEnableSnapshotCompression` | `false` | Requests gzip encoding for unary snapshot installation and registers the matching server provider. Normal replication streams explicitly remain uncompressed. |
| `GrpcMaxMessageBytes` | `16 MiB` | Max receive size for the gRPC server and max send/receive size for pooled client channels. |
| `GrpcEnableAppendLogsCoalescing` | `false` | Coalesces append-log items that naturally queue behind an in-flight stream write into one `GrpcBatchRequestsRequest`. |
| `GrpcAppendLogsMaxCoalesceBatch` | `256` | Maximum append-log items drained into one coalesced batch frame. The byte cap for the frame is `MaxOutboundBatchBytes`. |
| `MaxOutboundQueueBytesPerPeer` | `64 MiB` | Maximum log-payload bytes queued for one peer in the outbound dispatcher. Over-budget entry-carrying append messages are dropped and retried by heartbeat/backfill; control traffic is not dropped by this budget. |
| `MaxOutboundBatchBytes` | `4 MiB` | Maximum log-payload bytes packed into one outbound transport batch frame. Must not exceed `GrpcMaxMessageBytes`. |

More channels increase per-peer concurrency, but every channel owns a long-lived `SocketsHttpHandler` and TCP/HTTP/2 connection. Increase `GrpcChannelsPerNode` only when measurements show stream saturation. `GrpcEnableMultipleHttp2Connections` can raise concurrency further, with a corresponding increase in connections.

Snapshot compression trades CPU for lower network use during `SendInstallSnapshot`. It does not compress the hot append-log stream.

Append-log coalescing is backpressure-driven. An idle stream sends immediately as a batch of one; Kommander does not add a delay to wait for more work. Under sustained write load, queued append-log items are grouped after the in-flight stream write completes, reducing semaphore acquisitions and HTTP/2 frame churn.

The byte caps prevent one large `BatchRequests` frame from exceeding a peer's gRPC receive limit. Raise `GrpcMaxMessageBytes` on receivers before raising `MaxOutboundBatchBytes` or `MaxBackfillBytesPerRound` on senders. Startup validation rejects a configuration where `MaxOutboundBatchBytes` or `MaxBackfillBytesPerRound` is greater than `GrpcMaxMessageBytes`.

## Partition Scaling

Kommander can run many partitions on a fixed shared executor pool.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableSharedExecutorPool` | `true` | Master switch for the shared partition executor pool. When enabled, active partitions are drained by a bounded pool and fast `CheckLeader` ticks target the hot set instead of every user partition. |
| `PartitionExecutorPoolSize` | `0` | Number of pool worker threads. `0` uses `Environment.ProcessorCount`; values below `0` are clamped to `1`. |
| `CheckLeaderInterval` | `250 ms` | Fast leader-check cadence for the system partition and hot user partitions. |
| `UpdateNodesInterval` | `5000 ms` | Approximate full safety-sweep cadence for checking every partition. |

The pool is fixed for the lifetime of the `RaftManager`; changing its size requires changing configuration and restarting the node. Size it for simultaneously busy partitions and CPU availability, not for the total partition count.

See [Partition Scaling](../operations/partition-scaling.md) for sizing guidance and the relationship with quiescence.

## Queueing And Backpressure

Kommander uses explicit admission control so client traffic and WAL pressure cannot grow without bound.

- `MaxQueuedClientProposalsPerPartition` limits pending client proposals inside a partition executor.
- `MaxWalQueueDepthPerPartition` and `MaxGlobalWalQueueDepth` limit queued WAL writes before scheduler backpressure is raised.
- `MaxWalBatchSize` controls how many WAL write operations may be combined into one flush.
- `MaxWalGroupBatchPartitions` controls how many ready partitions may share one cross-partition WAL write call.

If a client proposal limit is hit, the runtime can reject new work with `RaftOperationStatus.ProposalQueueFull` instead of letting memory usage grow indefinitely.

## Leadership And Reads

| Property | Default | Description |
| --- | ---: | --- |
| `LeadershipBarrierTimeout` | `10 s` | Bounds the promotion barrier for a newly elected leader that inherits prior-term WAL entries. During the barrier, heartbeats can flow, but leadership is not published to applications. |
| `ProposalTimeout` | `10 s` | Bounds how long a write caller waits for a proposal outcome. A timeout does not roll back or cancel a quorum-durable proposal. |
| `WalStallStepDownTimeout` | `3 s` | Bounds how long a leader can keep serving while its own WAL write is not completing. A timeout demotes the leader so callers can re-route to a replica with a healthy disk. |
| `WalStallWarnThreshold` | `500 ms` | Controls local durable-write stall logs and the peer-stall threshold used to pause backfill and snapshot transfer toward a stalled follower. |
| `SelfRepairPeerDownGrace` | `30 s` | Defers promotion-gate destructive self-repair while a voter peer is down. Keep it above normal voter restart time so a short outage does not look like proof that missing log ranges are gone. |
| `LeadershipConfirmationTimeout` | `2 s` | Bounds `ConfirmLeadershipAsync`, including its same-term quorum acknowledgement round and the wait for the local apply frontier to cover the confirmed commit index. |
| `EnableCheckQuorum` | `true` | Makes an active leader step down after losing same-term quorum contact for the configured window. This helps stale leaders fail faster, but linearizable local reads should still use `ConfirmLeadershipAsync`. **Safety option.** With `false`, a leader that has lost contact with its voters does not step down on its own. It keeps accepting writes that can never commit until it learns of a newer term: the two-leader window behind lost acknowledged writes. |
| `CheckQuorumIntervalMultiplier` | `0` | Multiplier applied to `HeartbeatInterval` for the check-quorum step-down window. `0` derives the window from `StartElectionTimeout`, with a floor of two heartbeat intervals. An explicit value must be at least `2` and must keep the window at or below `StartElectionTimeout`, or `Validate()` throws. Read the effective window from `CheckQuorumWindow`. |

The promotion barrier protects newly elected leaders from serving before inherited committed entries have been applied locally. If a clean failover has no inherited tail, leadership publishes immediately. If prior-term entries exist above the local commit frontier, Kommander commits an internal no-op first, drains inherited entries, and only then reports the node as leader.

When quiescence and check-quorum are both enabled, a quiesced leader stays in the hot set long enough for its forced heartbeat probe to run before the check-quorum window expires. That keeps idle partitions from waiting for the slower full safety sweep to discover lost quorum contact.

`ConfirmLeadershipAsync` is the read-side safety API. Use it before serving authoritative local reads from a leader-owned projection. It confirms that the node still has same-term quorum contact and that its local state machine has applied through the commit index observed by that confirmation round.

## WAL Write Batching

`FairWalScheduler` can batch writes in two dimensions:

| Property | Default | Description |
| --- | ---: | --- |
| `MaxWalBatchSize` | `256` | Maximum operations drained from one partition into a single WAL batch. |
| `MaxWalGroupBatchPartitions` | `64` | Maximum ready partitions coalesced into one `IWAL.Write` call. |
| `WalGroupCommitLingerMs` | `0` | Adaptive wait window that lets a WAL worker gather more ready partitions into one sync before writing. |
| `WalSingleFsyncCommit` | `true` | Removes the committed-marker sync from the client-visible `autoCommit` path by acknowledging after propose quorum durability. **Safety option.** With `true`, an `autoCommit` write is acknowledged before the leader's committed marker is on disk, so the acknowledgement rests entirely on quorum durability of the proposed entry. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, that entry is fsynced on a quorum. With `syncWrites: false` or `InMemoryWAL`, a crash can lose the acknowledged write. |
| `FanOutBeforeLocalWrite` | `true` | Overlaps follower replication with the leader's local proposed-entry WAL write. Quorum success still requires the leader's own write, which is an fsync only on a durable adapter with `syncWrites: true`. |
| `ApplicationDurabilityProvider` | `null` | Optional floor reported by the application for the highest committed WAL index durably applied to the application's own storage. **Safety option.** With `null`, the WAL checkpoint alone bounds compaction, and an application that has not durably applied an entry below that checkpoint cannot replay it after a crash. A floor reported too high causes the same loss. |
| `WriteIOThreads` | `4` | Number of scheduler workers. Each worker can process one cross-partition group batch at a time. |
| `SqliteWalShardCount` | `0` | **Obsolete, no effect.** No code reads this option. Use the `shardCount` argument of the `SqliteWAL` constructor. |

For RocksDB, a group batch spanning many partitions is written through one `WriteBatch`, which can reduce fsync pressure significantly in many-partition deployments.

`WalGroupCommitLingerMs` can improve batch density when ready work arrives staggered. Start with a small value such as `2` ms and measure. The linger is adaptive; workers stop waiting when no additional ready partition appears.

`WalSingleFsyncCommit` is enabled by default for auto-commit writes. Kommander acknowledges after the proposed entry is durable on a quorum, then writes the committed marker lazily. Explicit two-phase writes using `autoCommit: false` keep their separate durable commit behavior.

The word durable depends on the adapter. On `RocksDbWAL` or `SqliteWAL` with `syncWrites: true`, it means fsynced on a quorum. With `syncWrites: false`, a crash can lose an acknowledged write. `InMemoryWAL` does no fsync. `WalSingleFsyncCommit` is classified as a safety option, so treat a change to it as a durability decision, not as throughput tuning.

For SQLite, partitions are distributed across a fixed shard pool. The scheduler still submits one cross-partition `IWAL.Write` call, and `SqliteWAL` groups that call by shard before writing. A batch with `P` partitions across `S` SQLite shards costs `S` transactions and fsyncs, not `P`. When `shardCount` is `1`, every partition shares one shard and the whole scheduler group can commit in one SQLite transaction.

`SqliteWalShardCount` is obsolete and has no effect, because no code reads it. The `shardCount` argument of the `SqliteWAL` constructor sets the count. With the default `0`, a new directory uses `Environment.ProcessorCount`. The resolved value is persisted in the directory's metadata database and becomes authoritative. When reopening an existing directory, `0` accepts that persisted value; a nonzero value that differs from it makes the constructor throw `InvalidOperationException`, because changing the count would remap partitions to different database files.

That creates a practical tuning tradeoff:

- fewer SQLite shards improve batching and reduce fsync pressure
- more SQLite shards allow more independent read/write concurrency
- the shard count is fixed for a WAL data directory after initialization because changing it would remap partitions to different database files.

See [WAL Commit Durability](../operations/wal-commit-durability.md) for the single-fsync fast path, group commit linger, crash recovery behavior, and tuning guidance.

## Dynamic Membership

Kommander supports runtime cluster membership management with learners, promotion, gossip dissemination, and SWIM-based failure detection.

| Property | Default | Description |
| --- | ---: | --- |
| `BackfillEnabled` | `true` | Master switch for leader-driven committed-log backfill and snapshot fallback for lagging followers. |
| `BackfillThreshold` | `10` | Follower lag threshold that engages active committed-log backfill. It does not disable idle-tail or restart-regression repairs. |
| `FollowerSaturationBackoff` | `1 s` | Backoff window after a follower reports WAL saturation. |
| `MaxBackfillEntriesPerRound` | `128` | Maximum committed log entries shipped to one stale follower per backfill round. |
| `MaxBackfillBytesPerRound` | `4 MiB` | Maximum payload bytes read and shipped in one backfill round. |
| `BackfillNoProgressPauseCap` | `30 s` | Maximum pause when a follower keeps acknowledging duplicate batches without advancing its commit frontier. |
| `BackfillNoProgressAnchorFallbackShips` | `2` | Fruitless ships before the leader re-anchors at the follower's reported frontier. |
| `BackfillSeededCatchUpGraceCap` | `3 min` | Maximum grace after snapshot seeding before no-progress detection can trigger another snapshot. |
| `SnapshotReceiveSessionTtl` | `30 s` | How long an incomplete snapshot receive session may sit idle before the receiver drops its buffered state. |
| `SnapshotMaxPendingSessions` | `8` | Maximum concurrent snapshot receive sessions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum live bytes used by snapshot receive buffers, including completed buffers still installing. |
| `SnapshotStagingDirectory` | `null` | Node-private directory for snapshot spill files. `null` keeps staging in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Resident staging budget when a spill directory is configured. |
| `AllowLegacySnapshotSenders` | `false` | Accepts snapshot chunks that omit `LeaderTerm`, `LeaderEndpoint`, or `LastIncludedTerm`. Use only during a controlled compatibility window. **Safety option.** With `true`, Kommander accepts chunks that carry no leader term or endpoint, so it cannot fence a chunk from a superseded leader by term. |
| `SnapshotTransferStepTimeout` | `2 min` | Maximum no-progress time for one outbound snapshot transfer step. |
| `SnapshotRescueMaxConsecutiveCycles` | `3` | Consecutive non-converging rescue cycles before the leader trips a breaker. |
| `SnapshotRescueProbeInterval` | `5 min` | Probe cadence while the rescue breaker is tripped. |
| `SnapshotExportRetryCacheMaxBytes` | `64 MiB` | Maximum snapshot export cached in memory for retry. |
| `JoinTimeout` | `60 s` | Deadline for admission and initial cluster assembly during a join. |
| `JoinPromotionStallTimeout` | `5 min` | No-progress deadline while a seed join waits for learner promotion. |
| `LearnerPromotionLag` | `10` | Maximum lag a learner may have on any partition and still be considered caught up enough for promotion. |
| `LearnerPromotionStableWindow` | `3 s` | How long a learner must remain within `LearnerPromotionLag` before promotion to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Diagnostic warning threshold for a placement learner that remains not promotable. |
| `GossipInterval` | `5 s` | Interval between membership gossip rounds. |
| `GossipFanout` | `2` | Random peers contacted per gossip round. `0` disables gossip. |
| `PingInterval` | `1 s` | SWIM ping round interval. Set to `0` or lower to disable the detector. Must stay below `StartElectionTimeout` when quiescence is enabled. |
| `PingTimeout` | `500 ms` | SWIM direct/indirect probe timeout. |
| `IndirectPingFanout` | `2` | Number of relay peers used for indirect SWIM probes. |
| `SuspicionTimeout` | `5 s` | How long a node stays `Suspect` before becoming `Dead`. |
| `DeadMemberEvictionGrace` | `10 min` | How long a node remains `Dead` before the system-partition leader may evict it. The leader probes the endpoint once more before committing removal. |
| `EnableAutoRejoin` | `true` | Lets an evicted-but-running node automatically rejoin through the ordinary learner-to-voter path. Disable only when remote removal is intended to keep the process out while it remains running. |

The built-in in-memory, gRPC, and REST transports all implement direct and indirect SWIM pings. If you disable SWIM by setting `PingInterval` to `0`, also set `EnableQuiescence = false`.

## Snapshot Installation

The snapshot receive path is bounded and term-aware.

| Property | Default | Description |
| --- | ---: | --- |
| `SnapshotReceiveSessionTtl` | `30 s` | Idle timeout for an incomplete snapshot receive session. The sweep is lazy and runs when another snapshot chunk arrives. |
| `SnapshotMaxPendingSessions` | `8` | Maximum number of concurrent receive sessions buffered across all partitions on one node. |
| `SnapshotMaxPendingBytes` | `512 MiB` | Maximum total buffered snapshot bytes. Completed buffers still count while their partition-executor install is running. |
| `SnapshotStagingDirectory` | `null` | Node-private directory used to spill staged snapshots to disk. `null` keeps staging in memory. |
| `SnapshotStagingMemoryBytes` | `64 MiB` | Maximum staged snapshot bytes kept resident when a spill directory is configured. `0` stages every session on disk. |
| `AllowLegacySnapshotSenders` | `false` | Allows peers that omit the snapshot leader-term and boundary-term fields. Keep disabled unless you are rolling through an older wire contract. **Safety option.** With `true`, Kommander accepts chunks that carry no leader term or endpoint, so it cannot fence a chunk from a superseded leader by term. |
| `SnapshotTransferStepTimeout` | `2 min` | Bounds one outbound transfer step: application export, one stream read, one chunk send, or the wait for the follower's install. A step that keeps making progress gets a fresh timeout; a stuck step fails and is retried later. |
| `SnapshotChunkAckTimeout` | `15 s` | Bounds one receiver acknowledgement after the sender transmits a snapshot chunk. The follower's install is not under this bound: the leader asks for its outcome in separate calls, each bounded by this option, for as long as the install reports progress. |
| `ReseedRequestTimeout` | `3 min` | Bounds a follower-initiated forced reseed snapshot. If it expires, the follower releases held applies and can request reseed again. |

The final snapshot chunk is installed on the partition's single-writer executor. That serializes stale-leader rejection, application import, durable checkpoint-boundary writes, and apply-frontier seeding with the rest of the partition state machine.

See [Snapshot Installation](../operations/snapshot-installation.md) for the receive contract and import requirements.

## Thread-Free Embedded Mode

Kommander's browser target frameworks use a thread-free build for hosts that cannot create OS threads, such as single-threaded `browser-wasm`.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableHostPumpedScheduling` | `true` | Runs the partition executor pool, WAL write scheduler, and outbound dispatcher from an async host pump. Leave enabled for browser hosts unless a deterministic harness drives the node itself. |
| `EnableInternalSchedulingThreads` | `false` | The thread-free build refuses internal scheduling threads because `Thread.Start` is unavailable. |
| `EnableSharedExecutorPool` | `true` | Required in the thread-free build. Dedicated partition threads are not available. |

Browser builds leave out server transports, gRPC clients, RocksDB, SQLite, multicast discovery, and certificate-based transport security. Use `InMemoryWAL`, `StaticDiscovery`, and either the REST client or the in-memory transport.

See [Thread-Free Embedded Mode](../guides/thread-free-embedded-mode.md) for build settings and runtime limits.

## Automatic Leader Balancing

The optional leader balancer runs only on the current system-partition leader. It uses fresh gossip reports to balance leader count first and measured partition load second. It transfers leadership through the normal Raft handoff path; it does not move data or change partition ranges.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableLeaderBalancer` | `false` | Enables reports and balancing passes. Configure it consistently on every node. |
| `EnableLoadReports` | `false` | Explicit opt-in for load-report gossip when you want leader hints and remote partition load signals without enabling balancing. |
| `LeaderBalancerReportInterval` | `5 s` | **Obsolete, no effect.** No code reads this option. A node builds and gossips its report once per gossip round, so `GossipInterval` sets the real cadence. |
| `LeaderBalancerInterval` | `30 s` | Controller balancing-pass cadence. |
| `LeaderBalancerReportTtl` | `20 s` | Maximum report age accepted by the controller. Keep it above `GossipInterval`. |
| `CountDeadband` | `1` | Leader-count tolerance used to avoid unnecessary moves. |
| `LoadImbalanceThreshold` | `0.25` | Load-skew threshold for count-neutral swaps. |
| `MinLeaderStabilityMs` | `5000 ms` | Stability gate for newly elected leaders. |
| `MoveCooldown` | `60 s` | Per-partition cooldown after success or timeout. |
| `MaxMovesPerPass` | `4` | Per-pass planning limit. |
| `MaxConcurrentTransfers` | `2` | Cluster-wide in-flight transfer limit. |
| `SuggestionTimeout` | `15 s` | Deadline for confirming a suggestion through fresh reports. |
| `LeaderBalancerOpsWeight` | `1.0` | Throughput contribution to the load score. |
| `LeaderBalancerQueueWeight` | `0.5` | Queue-pressure contribution to the load score. |
| `EnableSlowNodeAvoidance` | `false` | Enables automatic leadership drain from nodes whose WAL commit wait is much worse than their peers. |
| `SlowNodeMultiplier` | `3.0` | Relative threshold against the cluster median WAL commit wait. |
| `SlowNodeFloorMs` | `10 ms` | Absolute latency floor below which a node is never a slow candidate. |
| `SlowNodeMinSamples` | `20` | Minimum recent WAL group-batch observations before classification. |
| `SlowNodeObservationTtl` | `30 s` | Age limit for the commit-wait observation used by the classifier. |
| `SlowNodeEnterPasses` | `3` | Consecutive bad passes before classification. |
| `SlowNodeExitPasses` | `6` | Consecutive clean passes before release. |

See [Automatic Leader Balancing](../operations/leader-balancing.md) for behavior, tuning, metrics, and troubleshooting.

## Replica Placement

Replica placement controls which nodes host each user partition.

| Property | Default | Description |
| --- | ---: | --- |
| `ReplicationFactor` | `0` | Target number of voter replicas per user partition. `0` means full replication across every roster voter. |
| `EnablePlacementRebalancer` | `false` | Master switch for ongoing placement, including conversion of legacy full-replication ranges to explicit replica sets. Initial placement still honors `ReplicationFactor`, and in-flight transitions still complete. |
| `PlacementPassInterval` | `5 s` | Placement-controller cadence on the system-partition leader. This is separate from `LeaderBalancerInterval`. |
| `MaxReplicaMovesPerPass` | `4` | Maximum new add/remove placement moves initiated in one pass. |
| `MaxConcurrentReplicaTransfers` | `1` | Balance-class move budget for ranges with a learner or removing replica. |
| `MaxConcurrentReplicaRepairs` | `3` | Repair-class move budget for under-replicated ranges and decommission evacuation. |
| `DecommissionDrainTimeout` | `2 min` | Drain-first leave timeout before a `Leaving` member rolls back to `Voter`. |
| `ReplicaCountDeadband` | `1` | Replica-count imbalance tolerated before balancing moves are planned. Repairs for under-replicated ranges bypass the deadband. |
| `Zone` | `null` | Optional zone or rack hint for this node. Placement prefers spreading a range's replicas across distinct zones when hints exist. |
| `LearnerPromotionLag` | `10` | Maximum lag a learner replica may have and still be considered caught up. |
| `LearnerPromotionStableWindow` | `3 s` | Stable catch-up window before a learner replica is promoted to voter. |
| `LearnerPromotionStallWarningAfter` | `30 s` | Diagnostic warning threshold for a learner that remains not promotable. |

`ReplicationFactor = 0` keeps the legacy behavior where every committed roster voter hosts every user partition. When RF is greater than `0`, each range records its own replica set in the committed partition map, and quorum is computed over that range's voter replicas.

An existing range can still have an empty replica set after a replication factor starts applying. With `EnablePlacementRebalancer = true`, the controller first records every current roster voter as the explicit replica set without changing quorum, then converges toward the target RF. With the rebalancer disabled, the range remains fully replicated and every joining voter adds another copy. Use `GetPartitionsAwaitingPlacement()` or `raft.placement.ranges_awaiting_initial` to find these ranges.

Prefer odd RF values. RF 4 usually costs more than RF 3 without increasing tolerated failures, because both require a majority and both tolerate one failed replica.

See [Replica Placement](../guides/replica-placement.md) for routing behavior, split/merge interaction, and operational guidance.

## Partition Quiescence

Quiescence suppresses per-partition heartbeat traffic for idle partitions. A leader sends a final quiesce marker, then followers rely on SWIM node liveness until the partition wakes up again.

| Property | Default | Description |
| --- | ---: | --- |
| `EnableQuiescence` | `true` | Enables quiescence for idle partitions. Set to `false` to keep sending per-partition heartbeats on every heartbeat interval. |
| `QuiesceAfter` | `1500 ms` | How long a partition must be idle, with no unresolved proposal and every peer at the committed frontier, before it quiesces. Settled tickets kept for lookup do not extend the wait. |
| `PingInterval` | `1 s` | SWIM probe cadence used by quiesced followers to detect leader-node failure. Must be greater than `0` and lower than `StartElectionTimeout` when quiescence is enabled. |
| `SuspicionTimeout` | `5 s` | Time from `Suspect` to `Dead`. Quiesced failover starts on `Suspect`, not `Dead`. |
| `StartElectionTimeout` | `2000 ms` | Lower election timeout bound. `PingInterval` must be below this while quiescence is enabled. |

## Executor Drain Quanta

The `MaxDrainQuantum*` settings tune how many operations each partition executor drains per wake cycle for each work class:

- control
- replication
- client
- maintenance.

Higher control and replication quanta help Raft protocol traffic stay ahead of client floods. In most deployments, the defaults are the right starting point.

## Timing Notes

These timing behaviors matter for operators and test authors:

- `HeartbeatInterval` and `CheckLeaderInterval` must both stay below `StartElectionTimeout`. Heartbeats are sent from the `CheckLeader` timer pass, so either interval at or above the lower election timeout causes followers to time out before the next heartbeat and leadership churns indefinitely.
- `RecentHeartbeat` must stay below `HeartbeatInterval`. If the de-dup window is equal to or greater than the heartbeat cadence, timer-driven heartbeats can be skipped continuously and follower repair stops making progress.
- `ElectionTimeoutSeed` lets each partition derive its election timeout randomness from a deterministic seed combined with the partition id and the local node id. That makes election behavior reproducible in tests. The node id gives each node its own sequence, so a split vote can still break.
- `RecentHeartbeat` throttles heartbeats per `(node, partition)` pair using monotonic time. That avoids one busy partition suppressing heartbeats for every other partition on the same follower, and avoids HLC clock skew affecting the heartbeat de-dup decision.
