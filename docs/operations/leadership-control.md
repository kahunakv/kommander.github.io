# Leadership Control

Use the APIs on this page when your code must know which node leads a partition, or when a test must move leadership at a known moment.

The APIs fall into two groups.

- **Leader waiting.** `WaitForLeader` and `WaitForLeaderStableAsync` wait until a partition has a leader. Call them at startup or after a failover, before you route requests to the leader. They stop your service from acting on a leader before leadership settles.
- **Leadership movement.** `StepDownAsync`, `TransferLeadershipAsync`, and the heartbeat hooks are test hooks. Use them in deterministic tests and controlled experiments to cause a failover on purpose. They are not normal application APIs.

To spread leaders across the nodes of a production cluster, do not call `TransferLeadershipAsync` from your own code. Enable the [leader balancer](leader-balancing.md) instead. It moves leadership in small steps.

## Leader Belief Versus Confirmed Leadership

These four calls report what this node believes.

- `WaitForLeader`
- `WaitForLeaderStableAsync`
- `AmILeader`
- `AmILeaderQuick`

A leader cut off from a quorum believes that it leads until it receives a message with a higher term. Use these calls to route requests. They can't tell you whether local data is current.

Before you serve an authoritative read from local state, call `ConfirmLeadershipAsync`.

```csharp
if (!await raft.ConfirmLeadershipAsync(partitionId, cancellationToken))
    throw new InvalidOperationException("Leadership could not be confirmed; retry or redirect.");

OrderView order = localProjection.Get(orderId);
```

It confirms leadership with a same-term quorum acknowledgement round and waits until the local state has applied the commit index it observed. A read is linearizable only after a `true` result. A `false` result means retry or redirect.

## Stable Leader Waiting

`WaitForLeaderStableAsync` waits until the same non-empty leader endpoint has remained stable for a minimum duration.

Prefer the overload with an overall timeout.

```csharp
string stableLeader = await raft.WaitForLeaderStableAsync(
    partitionId: 1,
    minStableFor: TimeSpan.FromMilliseconds(500),
    timeout: TimeSpan.FromSeconds(10),
    cancellationToken: cancellationToken
);
```

This is useful when you do not want to react to a flapping leader during startup or failover. If the leader is not stable within `timeout`, the call throws `TimeoutException`.

In the overload that omits `timeout`, `minStableFor` is only a stability window and doesn't set a deadline. It waits until the window is satisfied or the cancellation token is cancelled. If leadership churns and the token is unbounded, that wait can be unbounded too.

Both overloads throw `RaftNodeNotReadyException` before the node has finished initializing.

## Restore-Aware Leader Waiting

`WaitForLeader` waits for partition restore to complete before it starts its fixed 10 s leader-election polling budget. If no leader is decided in that budget, it throws a `RaftException`. Before the node has finished initializing, it throws `RaftNodeNotReadyException`, which you can retry.

That distinction matters for large durable WALs. A slow replay should not look like a failed election. Bound the call, including the restore, with your cancellation token.

```csharp
using CancellationTokenSource timeout = new(TimeSpan.FromSeconds(30));
string leader = await raft.WaitForLeader(1, timeout.Token);
```

If restore fails, `WaitForLeader` throws a `RaftException` whose inner exception is the restore failure.

## Step Down

`StepDownAsync` asks the local leader to step down while keeping the node online as a follower.

```csharp
RaftOperationStatus status = await raft.StepDownAsync(
    partitionId: 1,
    cancellationToken: cancellationToken
);
```

The runtime can notify other nodes with a step-down notice so a new election can start promptly.

## Leadership Transfer

`TransferLeadershipAsync` asks the local leader to hand leadership to a specific follower.

```csharp
RaftOperationStatus status = await raft.TransferLeadershipAsync(
    partitionId: 1,
    targetEndpoint: "node-b:2070",
    cancellationToken: cancellationToken
);
```

The target no longer has to be perfectly caught up when the call starts. If it is behind, the leader pauses new proposal admission for that partition and continues to replicate to the target. It hands over as soon as the target reaches the leader's last log index. That catch-up wait is bounded by one election timeout.

The call has six important outcomes.

- `Success` means the target was observed as the new leader
- `Pending` means the handoff was sent, but the successor was not confirmed within the settle window
- `TargetNotCaughtUp` means the target did not reach the leader's last index before the bounded wait expired. The original leader then resumed serving
- `NodeIsNotLeader` means the local node was not the partition leader before it could accept the transfer request
- `LeaderAlreadyElected` means the target is the local node
- `Errored` means the target is empty or not a peer, or a transfer to a different target is already pending.

While the handoff is pending, proposals are answered `NodeIsNotLeader` only after the leader change is published. If the target fails to catch up, the parked proposals are re-admitted in order.

```mermaid
sequenceDiagram
    participant C as Caller
    participant L as Leader
    participant T as Target follower
    C->>L: TransferLeadershipAsync(partitionId, targetEndpoint)
    alt local node is not the leader
        L-->>C: NodeIsNotLeader
    else local node leads the partition
        opt target is behind the last log index
            Note over L: pause proposal admission
            L->>T: keep replicating
            T-->>L: append acknowledgements
        end
        alt target reaches the last index within one election timeout
            Note over L: step down, publish the leader change
            Note over L: parked proposals answered NodeIsNotLeader
            L->>T: hand over leadership
            Note over T: campaigns in the next term
            L-->>C: Success, or Pending if not confirmed in the settle window
        else wait expires
            Note over L: resume serving, re-admit parked proposals in order
            L-->>C: TargetNotCaughtUp
        end
    end
```

## Heartbeat Suspension

Two additional hooks exist for fault-injection tests, `SuspendHeartbeatsAsync` and `ResumeHeartbeatsAsync`. These let tests pause and resume periodic outbound heartbeats for a partition. Other Raft traffic continues.

## Scope

The four hooks on this page are exposed on `IRaft`, but the codebase marks them as advanced test hooks. Treat them as tools for deterministic tests and controlled experiments. They are not normal application write APIs.
