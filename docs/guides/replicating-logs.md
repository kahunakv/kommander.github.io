# Replicating Logs

Replication is how your service makes a decision durable on more than one node. Your code proposes a command on the partition leader. Kommander stores the command on a quorum of replicas and only then reports success. Every replica of the partition then receives the committed commands in the same order. With a durable WAL adapter and `syncWrites` on, the default for `RocksDbWAL` and `SqliteWAL`, a leader failure after the commit does not lose the command. `InMemoryWAL` does no fsync, and a durable adapter with `syncWrites: false` can lose acknowledged writes in a crash.

This page covers `ReplicateLogs`, the main write API of Kommander, and the result that it returns.

A leader replicates the application payloads as ordered log entries. The `type` field is a string that the application defines. Your state machine uses it to interpret `LogData`.

Partition `0` is reserved for the system partition of Kommander. Use partition `1` or a higher number for application replication.

`ReplicateLogs` asks the cluster to remember a decision. The call is successful only after Raft accepts the proposal by its quorum rules. Each node then receives the committed entry through `OnReplicationReceived`.

Kommander does not examine the payload. Most applications serialize a command object to JSON, MessagePack, Protobuf, or another format. They then use `type` as the name of the command.

## Single Entry

```csharp
RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId: 1,
    type: "OrderCreated",
    data: payload,
    cancellationToken: cancellationToken
);
```

## Multiple Entries

```csharp
RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId: 1,
    type: "OrderEvent",
    logs: new[] { createdPayload, paidPayload, shippedPayload },
    cancellationToken: cancellationToken
);
```

Use this overload when all the entries share one application `type`.

Use [`ReplicateEntries`](./heterogeneous-write-coalescing.md) if one burst contains different entry types or different generation fences. That method accepts a type for each entry. It returns a result for each entry. It still coalesces the work into fewer proposals.

## Result

| Property | Description |
| --- | --- |
| `Success` | `true` when the operation completed correctly. |
| `Status` | The detailed `RaftOperationStatus`. |
| `TicketId` | The timestamp from the hybrid logical clock that identifies the proposal. |
| `LogIndex` | The last log index that the runtime assigned to the proposal. |

Examine `Success` and `Status` in your first integration. Use `TicketId` when you disable the auto-commit and must commit or roll back manually. Use `LogIndex` when your application tracks the committed order position.

Treat `ProposalOutcomeUnknown` and `ProposalTimeout` as indeterminate outcomes. The proposal may already exist in the log and may still commit under a later leader. Do not assume the write failed. Use an idempotency key in your application command, or read the replicated state before retrying a non-idempotent operation.

A `cancellationToken` that fires while the call waits for the outcome is indeterminate in the same way. The call throws `OperationCanceledException`, but the proposal stays in the log and can still commit.

`NodeIsNotLeader` from `ReplicateLogs` is a definite rejection. Nothing was appended, so you can safely route the request to the leader and retry.

`ProposalTimeout` is controlled by `RaftConfiguration.ProposalTimeout`, which defaults to `10 s`. It bounds how long the caller waits; it does not cancel the proposal inside Raft. A write can time out for the caller after it became durable on a quorum but before the original leader delivered the reply.

## Manual Commit And Rollback

`ReplicateLogs` commits automatically by default. Set `autoCommit: false` to stop after the quorum proposal completes. Then commit or roll back explicitly:

```csharp
RaftReplicationResult proposal = await raft.ReplicateLogs(
    partitionId: 1,
    type: "PaymentReserved",
    data: payload,
    autoCommit: false,
    cancellationToken: cancellationToken
);

if (proposal.Success)
{
    (bool committed, RaftOperationStatus status, long commitLogId) =
        await raft.CommitLogs(1, proposal.TicketId);
}
```

:::warning A planned rollback can fail
A proposal that a quorum stored can outlive its leader. If the leader changes before you commit or roll back, the new leader can inherit the entry and commit it. Your state machine must handle a command that you meant to roll back.
:::

A generation fence protects a partition from a write with an old generation number. Pass `expectedGeneration` explicitly if you use a generation fence with elastic partitions. Prefer named arguments. The order of the optional parameters then stays clear:

```csharp
RaftReplicationResult proposal = await raft.ReplicateLogs(
    partitionId: 1,
    type: "PaymentReserved",
    data: payload,
    autoCommit: false,
    expectedGeneration: generation,
    cancellationToken: cancellationToken
);
```

A rollback uses the same ticket:

```csharp
(bool rolledBack, RaftOperationStatus status, long rollbackLogId) =
    await raft.RollbackLogs(1, proposal.TicketId);
```

The two commit modes follow this flow:

```mermaid
sequenceDiagram
    participant App as Application
    participant L as Partition leader
    participant F as Follower replicas
    App->>L: ReplicateLogs(partitionId, type, data)
    L->>F: Append proposed entries
    F-->>L: Acknowledge
    Note over L: Quorum stores the proposal
    alt autoCommit true (default)
        L-)F: Commit
        L-->>App: RaftReplicationResult
    else autoCommit false
        L-->>App: RaftReplicationResult with TicketId
        App->>L: CommitLogs or RollbackLogs(partitionId, TicketId)
        L-)F: Commit or roll back
        L-->>App: Status and log id
    end
    Note over L,F: Every replica delivers committed entries to OnReplicationReceived
```

## Checkpoints

A checkpoint shortens restart replay and lets compaction remove older log entries. A restart then redelivers only the entries after the checkpoint, so your state below it must be durable first. See [Checkpointing And Recovery](checkpointing-and-recovery.md).

Replicate a checkpoint for a user partition:

```csharp
RaftReplicationResult checkpoint = await raft.ReplicateCheckpoint(1, cancellationToken);
```

Internally, a checkpoint entry uses `RaftLogType.ProposedCheckpoint`, `CommittedCheckpoint`, or `RolledBackCheckpoint`.

## Leadership

Only the partition leader can accept a proposal:

```csharp
bool quick = await raft.AmILeaderQuick(1);
bool leader = await raft.AmILeader(1, cancellationToken);
string endpoint = await raft.WaitForLeader(1, cancellationToken);
```

`AmILeaderQuick` examines the cached partition state. `AmILeader` waits for a maximum of the internal leadership timeout. `WaitForLeader` returns the endpoint of the elected leader, or it throws a `RaftException`.

`AmILeader` and `AmILeaderQuick` report what the local node believes. A leader cut off from its peers keeps answering `true` until it hears about a newer term. This is safe for writes, because `ReplicateLogs` still needs a quorum, and a follower answers `NodeIsNotLeader`. It is not safe for reads: before a read that must see every committed write, wait for a `true` result from `ConfirmLeadershipAsync`.

Do not write to the WAL directly if the local node is not the leader. Route the request to the leader, or retry later. Raft safety depends on writes through the partition leader.
