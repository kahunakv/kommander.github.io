# Raft In Kommander

[Raft](https://raft.github.io/) is a consensus protocol that helps a cluster maintain a replicated state machine by synchronizing a durable log. A leader receives proposed changes and writes them locally. It replicates them to followers and commits them after a quorum acknowledges the proposal.

Kommander implements this model with partitioned Raft groups. Each partition elects a separate leader. This means that a node can lead one partition and follow another. When workloads can be routed by key, this improves throughput, and the order in each partition is strict.

If you are new to Raft, read "replicated state machine" as "the same sequence of decisions is replayed on the replicas of the partition." With default full replication, these replicas are all the voters. With replica placement enabled, it means the partition's assigned replicas. Your code turns that sequence into useful state.

<ReplicaRing
  center="Partition P (Raft group)"
  client="Application"
  nodes={['Node 1', 'Node 2', 'Node 3']}
  title="An application proposes changes to Node 1, the leader of the Raft group for partition P. The leader replicates each log entry to the followers Node 2 and Node 3."
/>

## One Leader, One Order

Several machines must agree on what happened, and in what order, even when some machines are slow or disconnected. If there is no consensus, two nodes can both believe that they make the next decision, and their state conflicts. Raft elects one leader per partition, and a majority of the voters that host the partition must accept each committed entry.

## Leader Election

Followers monitor leader heartbeats. When no heartbeat arrives within the election timeout, a follower does not start a real election right away.

Kommander starts with a pre-vote round. In that round, the follower asks peers whether they would support an election for `currentTerm + 1`. The term doesn't change yet, and no real vote is recorded. The node becomes a candidate only after the pre-vote reaches quorum. Then it increments the term and requests real votes.

This reduces disruption from stale or partitioned nodes. For example, a node that is isolated or behind on logs can fail pre-vote. The rest of the cluster then doesn't go through unnecessary term changes.

A term is an election era. When a new election happens, the term increases. Terms help nodes reject stale messages from old leaders.

[Leader Election Internals](../internals/leader-election.md) shows the state transitions and the messages of one election.

## Log Replication

The partition leader assigns a log index to each proposal and writes the proposal to its write-ahead log (WAL). It also sends append-log requests to followers. By default the write and the sends overlap. Once the leader's own write is done and a quorum has acknowledged the proposal, the leader can commit it and notify followers. [Write Flow](./overview.md#write-flow) shows the messages.

The log index is the committed position of an entry in the partition's ordered history. If two nodes have committed entry `25`, they should agree on the earlier committed entries that led there.

Followers that fall behind are repaired through bounded log backfill. The live replication path handles followers that are keeping up; the backfill path sends missing committed entries with a log-matching anchor so a follower cannot grow gaps or keep a divergent uncommitted tail. See [Log Backfill And Catch-Up](../guides/log-backfill-and-catch-up.md).

## Safety Details Kommander Handles

The Raft runtime handles several edge cases. This means that your application code can focus on applying committed commands.

- Higher-term votes and append acknowledgements fence old leaders quickly. A node that learns about a newer term steps down and stops publishing its stale leadership.
- Pipelined commits are applied in log order on the leader, even when a later proposal reaches quorum before an earlier one.
- Prior-term entries inherited by a newly elected leader are drained through the promotion barrier, a no-op entry from the new term that must commit first, before leadership is published to applications.
- Unresolved proposed WAL entries are retried or repaired through the Raft/backfill path. This means that followers don't have holes in their logs.
- The hybrid logical clock allocates unique proposal timestamps under concurrent callers, preserving a stable ordering key for tickets and diagnostics.

## Idle Partitions

When partition quiescence is enabled, an idle partition can stop sending per-partition heartbeats after `QuiesceAfter`. The leader sends a quiesce marker. Followers stay quiet while SWIM, the node-level failure detector, shows the leader node as alive. A real write wakes the partition. See [Partition Quiescence](../guides/partition-quiescence.md).

## State Machine Integration

Kommander does not own your domain state. Your application applies committed log entries through `OnReplicationReceived` and rebuilds state during restore through `OnLogRestored`.

## Runtime Model

Each partition has a serial execution boundary, its partition executor, that owns its Raft state. Each kind of work becomes a partition operation, for example a timer tick or a WAL completion. The partition owner processes these operations in order.

Synchronous RocksDB and SQLite work is moved behind fair schedulers. `FairReadScheduler` handles partition-tagged WAL reads, and `FairWalScheduler` handles partition-tagged WAL writes. Blocking storage calls are then off the partition execution path. Per-partition ordering and fairness across partitions are preserved.

## Raft Literature

Start with the primary resources.

- [The Raft website](https://raft.github.io/) collects the paper and other material, for example visualizations and talks.
- [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf) is the original Raft paper by Diego Ongaro and John Ousterhout.
- [The USENIX ATC 2014 paper page](https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro) includes the publication metadata and conference context.
- [Raft Refloated: Do We Have Consensus?](https://www.cl.cam.ac.uk/~ms705/pub/papers/2015-osr-raft.pdf) is a useful critical analysis of the Raft specification and its understandability claims.

For implementation context, read production libraries after the paper.

- [etcd-io/raft](https://github.com/etcd-io/raft) is a widely used Go Raft library.
- [HashiCorp Raft](https://github.com/hashicorp/raft) is another widely used library implementation.
- [Consul's consensus documentation](https://developer.hashicorp.com/consul/docs/concept/consensus) explains how a production system applies Raft operationally.
