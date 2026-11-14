# Leader-Owned Workers

Use Kommander when a shard of work should have one active coordinator at a time, and another node should take over after a failure.

Kommander guarantees that only one coordinator can commit decisions. It cannot guarantee that only one coordinator is running. A former leader that a network failure cut off believes that it still leads until it hears otherwise, so it can keep acting locally for a short time. It cannot commit, so fence its work as this recipe shows.

In this recipe, a "coordinator" is a loop that decides what should happen next. It might assign queue work, start a polling cycle, or schedule the next batch. The current Raft leader runs the coordinator, and another node takes over when leadership changes.

## Problem

Many systems need background workers that should not run everywhere at once:

- polling an external API for one customer
- assigning queue partitions
- scheduling jobs for a tenant
- refreshing derived data for a resource group.

Running the worker on every node can duplicate work. Running it on one fixed node creates a single point of failure.

## When This Is a Good Fit

Use this pattern when work can be divided into stable shards, such as a tenant, account, queue, region, or resource group. Each shard maps to one Kommander partition, and the leader for that partition is the node that coordinates that shard.

This is especially useful when duplicate coordination would be expensive or confusing, but temporary failover is acceptable. For example, if node-a crashes, node-b can become leader and continue after reading the committed decisions.

## Kommander Pattern

Map each work shard to a Kommander partition. Only the leader for that partition runs the coordinator loop.

The loop usually looks like this:

1. Pick the shard you want to coordinate.
2. Find the partition for that shard.
3. Check whether this node is currently the leader.
4. Commit a small command that records the decision.
5. Let application code perform the actual work after the decision is committed.

```csharp
int partitionId = raft.GetPrefixPartitionKey("tenant-42");

if (!await raft.AmILeader(partitionId, cancellationToken))
    return;

// A node that stepped down and led again in a newer term refuses this write.
long term = raft.GetPartitionTerm(partitionId);

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "WorkerTick",
    JsonSerializer.SerializeToUtf8Bytes(new WorkerTick("tenant-42")),
    expectedTerm: term,
    cancellationToken: cancellationToken
);
```

Start and stop the loop from the leadership events, so that only the current leader runs it. Keep these handlers quick, because they run on the partition's executor:

```csharp
raft.OnLeaderChanged += (partitionId, leader) =>
{
    if (leader == raft.GetLocalEndpoint())
        coordinators.Start(partitionId, raft.GetPartitionTerm(partitionId));

    return Task.FromResult(true);
};

raft.OnLeadershipLost += (partitionId, term) =>
{
    coordinators.Stop(partitionId);
    return Task.CompletedTask;
};
```

## Applying State

Use `OnReplicationReceived` to record that a worker decision was committed. The callback should update your local state machine, not perform unbounded external side effects inline.

For example, a callback can mark that tenant `tenant-42` is ready for a polling cycle. The callback runs on every replica of the partition, so every replica marks the tenant as ready. Run the worker that notices this state only on the leader, or you recreate the duplicate work that this recipe prevents. The worker then calls the external API with an idempotency key.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    if (log.LogType == "WorkerTick")
        workerState.ApplyTick(log.LogData!);

    return Task.FromResult(true);
};
```

```mermaid
sequenceDiagram
    participant C as Coordinator (node-a)
    participant K as Kommander partition
    participant S as workerState
    participant W as Worker
    participant X as External API
    C->>K: AmILeader(partitionId)
    K-->>C: true
    C->>K: ReplicateLogs WorkerTick
    K-->>C: Committed
    K-)S: OnReplicationReceived, ApplyTick on every replica
    W->>K: AmILeader(partitionId)
    K-->>W: true
    W->>S: Is tenant-42 ready?
    S-->>W: Ready
    W->>X: Poll with idempotency key
    Note over C,K: If node-a fails, node-b becomes leader and continues from committed state
```

## What Your Application Owns

Kommander decides which commands are committed and in what order. Your application still owns the worker implementation, retry policy, side-effect idempotency, rate limits, and any business rules about what work should happen next.

## Notes

- Recheck leadership before each coordination cycle. `AmILeader` reports local belief. Before an action that a stale leader must not take, call `ConfirmLeadershipAsync`, which checks with a quorum.
- A confirmation cannot stop a worker that pauses right after it. If an external system must reject a stale worker, send the term with each request and let that system refuse an older term.
- Make side effects idempotent because a leader can fail after committing a decision but before completing external work.
- Keep work partition keys stable so leadership maps predictably.
