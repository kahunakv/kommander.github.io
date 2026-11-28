# Backpressure And Admission Control

Kommander uses several layers of backpressure and admission control to keep one hot partition or a burst of client traffic from overwhelming the runtime. Raft correctness work goes first, and lower-priority work gets bounded memory.

## Where Kommander Limits Work

If there were no admission control, a leader could accept more client proposals than its partition executor or WAL scheduler can safely drain. Memory use would then have no upper bound. The extra work could also delay the control-plane work that Raft needs to stay healthy, for example heartbeats and vote handling.

Kommander limits work in four places.

1. The partition executor admission gate for client proposals.
2. The WAL write scheduler queue limits.
3. The read scheduler queue limits.
4. The outbound per-peer transport byte budget.

## Layer 1: Client Proposal Admission

The first gate is in `RaftPartitionExecutor`.

Each partition executor has four work classes.

- control
- replication
- client
- maintenance

Only the client queue is admission-limited. The other three classes remain structurally separate. This means that client traffic can't starve Raft protocol traffic.

The main configuration knob is `MaxQueuedClientProposalsPerPartition`.

When a client-class operation enters the executor, the executor atomically reserves a client slot. If the post-increment depth exceeds the configured limit, the slot is released immediately and the request is rejected with `RaftOperationStatus.ProposalQueueFull`.

The gate covers more than `ReplicateLogs`. It also covers commits, rollbacks, checkpoints, ticket and state reads that reach the executor, and `ConfirmLeadershipAsync`.

That means Kommander prefers fast rejection over silent queue growth.

## How Rejection Surfaces

Proposals and checkpoints report overload as a status. Commit and rollback calls report it as an exception.

| Where the pressure is | What the caller sees |
| --- | --- |
| Client queue full | `RaftOperationStatus.ProposalQueueFull` in the result. The call doesn't throw. `ConfirmLeadershipAsync` returns `false`. |
| WAL scheduler queue full | `ReplicateLogs`, `ReplicateEntries`, and `ReplicateCheckpoint` return `RaftOperationStatus.ProposalQueueFull`. `CommitLogs` and `RollbackLogs` throw `BackpressureExceededException` (`Kommander.WAL.IO`). |

```csharp
RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId, "OrderCreated", payload, cancellationToken: cancellationToken);

if (result.Status == RaftOperationStatus.ProposalQueueFull)
{
    // Not accepted. Back off, then retry.
}
```

Both signal a temporary overload of the partition. The expected response is to back off and retry after a delay.

`ProposalQueueFull` is a definite refusal from both gates. Kommander didn't append anything for that call. This means that a retry can't duplicate the entry. The executor drains proposals in batches, and a refusal reaches only the caller of that proposal. The other proposals in the batch continue, and their callers wait for their own outcome.

## Layer 2: WAL Scheduler Backpressure

Passing the executor admission gate does not guarantee the proposal can be persisted immediately. WAL work is handled by `FairWalScheduler`, which has separate bounded queues.

Four settings control this scheduler.

- `MaxWalQueueDepthPerPartition`
- `MaxGlobalWalQueueDepth`
- `MaxWalBatchSize`
- `MaxWalGroupBatchPartitions`

`FairWalScheduler` has six behaviors.

- A per-partition pending-write depth limit.
- An optional global pending-write depth limit across all partitions.
- FIFO write order within each partition.
- Fair rotation across active partitions.
- Batching of compatible writes up to `MaxWalBatchSize` per partition.
- Cross-partition group commits across up to `MaxWalGroupBatchPartitions` ready partitions.

If the scheduler cannot accept more write work, it throws `BackpressureExceededException`. On a leader's proposal path, Kommander turns that exception into `ProposalQueueFull`. See [How Rejection Surfaces](#how-rejection-surfaces).

The Raft state machine and WAL code are written to treat that as a real admission failure. Mutable proposal state is snapshotted before WAL enqueue. If the enqueue fails, the code restores the original log metadata. No half-mutated state remains in memory.

A follower's WAL queue can fill too. The follower does not throw. It answers the append with `FollowerWalSaturated`. The leader then pauses backfill to that peer for `FollowerSaturationBackoff` (default 1 s), and it doesn't change the replication position of that peer. This gives the queue time to drain. Callers do not receive this status.

## Layer 3: Read Scheduler Backpressure

`FairReadScheduler` also has bounded per-partition queues.

If too many reads are already queued for one partition, the scheduler throws `ReadBackpressureExceededException`.

This is currently an internal scheduler guard. `RaftConfiguration` doesn't have a field for it. The scheduler uses a built-in per-partition default limit.

Reads also use bounded resources. Examples are restore reads and range reads. This means that the read queue has a limit too.

## Layer 4: Outbound Transport Budget

The outbound dispatcher has a queue for each peer. `MaxOutboundQueueBytesPerPeer` bounds the log-payload bytes that can wait in that queue.

When one peer stops draining, Kommander does not let the leader retain an unbounded amount of entry-carrying `AppendLogs` traffic for that peer. It drops over-budget entry-carrying appends. After the queue recovers, the heartbeat and backfill retries resend the entries that the follower needs.

Control traffic and empty heartbeats are not dropped. This means that the budget protects memory, and the liveness messages that Raft needs to recover continue to flow.

## Fairness And Drain Quanta

Admission control works together with weighted draining in `RaftPartitionExecutor`.

The executor drains the four classes in priority order, highest first.

1. control
2. replication
3. client
4. maintenance.

Configuration fields let you tune how many operations each class drains per wake cycle.

- `MaxDrainQuantumControl`
- `MaxDrainQuantumReplication`
- `MaxDrainQuantumClient`
- `MaxDrainQuantumMaintenance`

These settings do not replace admission control. They control how accepted work is scheduled after it is already in the executor.

In practice, the priority order and the quanta have three effects.

- Higher control and replication quanta help heartbeats and append processing stay ahead of client floods.
- A lower client quantum helps prevent proposal bursts from delaying follower catch-up.
- Maintenance has the lowest priority. This lets normal consensus traffic continue to move.

## Typical Flow Under Load

When a partition gets hot, Kommander pushes back in four stages.

1. If too many client proposals are already waiting in the partition executor, new proposals are rejected with `ProposalQueueFull`.
2. If proposals reach the WAL path but the WAL scheduler is saturated, the caller gets `ProposalQueueFull`. Kommander also restores the proposal state.
3. If the system is doing too much synchronous WAL read work for one partition, the read scheduler can reject more reads for that partition.
4. If one peer cannot drain outbound replication traffic, the dispatcher drops over-budget entry-carrying appends and retries them later.

```mermaid
flowchart LR
    C(["ReplicateLogs"]) --> G1{"Client queue over MaxQueuedClientProposalsPerPartition?"}
    G1 -->|yes| R1["Reject: ProposalQueueFull"]
    G1 -->|no| EX["Partition executor"]
    EX --> G2{"FairWalScheduler queue full?"}
    G2 -->|yes| R2["Reject: ProposalQueueFull, proposal state restored"]
    G2 -->|no| WAL[("IWAL write")]
    EX --> G4{"Peer queue over MaxOutboundQueueBytesPerPeer?"}
    G4 -->|yes| R4["Drop entry-carrying AppendLogs, heartbeat or backfill resends later"]
    G4 -->|no| PEER(["Peer"])
    RD(["Restore, range reads, compaction reads"]) --> G3{"FairReadScheduler partition queue full?"}
    G3 -->|yes| R3["ReadBackpressureExceededException"]
    G3 -->|no| WALR[("IWAL read")]
```

This layered design is deliberate. It stops overload near the source when possible. If the earlier gates are not enough, the later gates protect the deeper subsystems.

## Operational Guidance

- Leave the defaults in place unless you have measured a real problem.
- Treat `ProposalQueueFull` from a proposal, and `BackpressureExceededException` from `CommitLogs` or `RollbackLogs`, as normal overload signals. Retry with backoff.
- Do not disable queue limits casually. Setting proposal or WAL depth limits to unbounded values removes an important safety valve.
- Keep `MaxOutboundQueueBytesPerPeer` positive unless a controlled test intentionally needs the older unbounded dispatcher behavior.
- If you increase queue depths, verify that heartbeat latency and election behavior remain healthy under load.

## Related Settings

For the tunable fields, see [Configuration](../reference/configuration.md).

For scheduler structure, see [Scheduler Internals](scheduler.md).
