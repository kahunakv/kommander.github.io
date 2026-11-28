# Durable Workflow State

Use Kommander to replicate workflow decisions so a process can recover and continue after crashes.

In this recipe, a workflow is a sequence of named states such as `PaymentAuthorized` and `ShipmentRequested`. Kommander records the transitions between those states so another node can recover the same view after a crash.

## Problem

Long-running workflows often span multiple process lifetimes, for example order fulfillment or a deployment rollout.

If workflow state lives only in memory, a crash loses progress. If several nodes update the same workflow independently, they can make conflicting decisions.

## When This Is a Good Fit

Use this pattern when the important part is agreeing on the workflow's state transitions. For example, a deployment rollout should not move from `CanaryStarted` to `FullRollout` on one node while another node thinks that it waits for approval.

Kommander is not a full workflow engine. Your application schedules the timers and calls the external services. It also decides which transition is allowed next.

## Kommander Pattern

Treat workflow transitions as committed decisions. The leader for a workflow partition appends each transition before the workflow runner moves forward.

The usual flow has four steps.

1. Read the partition term, then load the current workflow state from your projection.
2. Decide the next valid transition.
3. Commit that transition through Kommander, fenced by that term.
4. Let workers perform any follow-up activity after the transition is committed.

The projection can be stale, and Kommander does not check your preconditions. Two safeguards handle this. If this node's term changed after you read the state, the `expectedTerm` fence makes the write fail with `TermMismatch`. The apply step ignores a transition whose `FromState` is not the current state. This means that all replicas make the same decision.

```mermaid
flowchart LR
    Proj[("workflowProjection")] --> Decide["Decide next valid transition"]
    Decide --> Commit["ReplicateLogs WorkflowTransition"]
    Commit --> Apply["OnReplicationReceived: ApplyTransition"]
    Apply --> Proj
    Commit -. "after commit" .-> Work["Workers run follow-up activity"]
    Restart(["Process restart"]) --> Restore["OnLogRestored replays transitions after the last checkpoint"]
    Restore --> Proj
```

```csharp
record WorkflowTransition(
    string WorkflowId,
    string FromState,
    string ToState,
    string Reason
);

int partitionId = raft.GetPrefixPartitionKey($"workflows/{workflowId}");
long term = raft.GetPartitionTerm(partitionId);

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "WorkflowTransition",
    JsonSerializer.SerializeToUtf8Bytes(new WorkflowTransition(
        workflowId,
        "PaymentAuthorized",
        "ShipmentRequested",
        "Inventory reserved"
    )),
    expectedTerm: term,
    cancellationToken: cancellationToken
);

if (result.Status is RaftOperationStatus.ProposalTimeout or RaftOperationStatus.ProposalOutcomeUnknown)
{
    // The transition may still commit. Read the projection again before you retry.
    return;
}

if (!result.Success)
{
    // For example NodeIsNotLeader or TermMismatch. Route to the leader, or decide again.
    return;
}
```

`GetPrefixPartitionKey` hashes `workflows/{workflowId}`, including the workflow ID. This means that workflows spread across partitions. `GetPartitionKey` would hash only `workflows` and send all workflows to one partition.

## Applying State

The callback updates the local workflow projection. On restart, `OnLogRestored` redelivers the transitions after the last checkpoint. Keep the state from older transitions in durable storage. Then the process knows where each workflow stopped after a restart.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    // ApplyTransition ignores a transition whose FromState is not the current state.
    if (log.LogType == "WorkflowTransition")
        workflowProjection.ApplyTransition(log.LogData!);

    return Task.FromResult(true);
};
```

## What Your Application Owns

Kommander stores the ordered transitions. Your application owns the rest.

- The state machine rules and the timers.
- The activity execution and the external calls.
- The retry policy and the compensation logic.

## Notes

- Keep external calls outside the callback. The callback should update state quickly.
- Store enough transition data to resume safely after restart.
- Use idempotency keys when workflow steps call external systems.
- Load the durable projection and apply what `OnLogRestored` redelivers before accepting new work.
