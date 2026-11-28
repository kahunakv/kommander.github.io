# Idempotent Job Processing

Use Kommander to make job state transitions explicit before workers perform side effects.

In this recipe, Kommander records the job lifecycle. This means that the nodes agree on the state of each job, for example that it moved from pending to started. Your workers run the jobs.

## Problem

Distributed workers can crash at awkward times.

- After claiming a job but before persisting ownership.
- After calling an external API but before marking the job complete.
- After timing out while another node takes over.

If there is no replicated decision log, nodes may disagree about the state of a job.

## When This Is a Good Fit

Use this pattern when work can be retried, but duplicate side effects would be harmful. Examples are charging a customer and sending a notification.

The key idea is to separate "record the intent" from "do the side effect". First commit that the job started. Then perform the external work with an idempotency key. Finally commit whether the job completed or failed.

```mermaid
sequenceDiagram
    participant W as Worker
    participant K as Kommander
    participant J as jobState projection
    participant X as External system
    W->>J: Check committed job state
    W->>K: ReplicateLogs JobStarted
    K-->>W: Success
    K-)J: OnReplicationReceived, ApplyStarted keeps the first claim
    W->>J: Did my claim win?
    J-->>W: Yes
    W->>X: Side effect with idempotency key
    X-->>W: Result
    alt side effect succeeded
        W->>K: ReplicateLogs JobCompleted
        K-)J: ApplyCompleted
    else side effect failed
        W->>K: ReplicateLogs JobFailed
        K-)J: ApplyFailed
    end
```

## Kommander Pattern

Replicate job state transitions as commands. Workers consult the committed state before doing work.

That check alone cannot stop two workers from both claiming a job. Both can read `pending`, and both `JobStarted` commands can commit. This means that `Success` does not prove that this worker won. Let the apply step keep the first claim for each job, and start work only after you read that result.

An idempotency key is a stable identifier that lets an external system recognize a repeated request. For example, `charge/order-123/payment-1` tells a payment provider that each retry is the same logical charge.

```csharp
record JobStarted(string JobId, string WorkerId, DateTimeOffset StartedAt);

int partitionId = raft.GetPrefixPartitionKey($"jobs/{jobId}");

RaftReplicationResult result = await raft.ReplicateLogs(
    partitionId,
    "JobStarted",
    JsonSerializer.SerializeToUtf8Bytes(new JobStarted(
        jobId,
        workerId,
        DateTimeOffset.UtcNow
    )),
    cancellationToken: cancellationToken
);

// ProposalTimeout and ProposalOutcomeUnknown can still commit. Do not start work.
// Your recovery pass finds a job that is marked started but has no running worker.
if (!result.Success)
    return;

// Wait until this replica has applied everything committed so far, including the claim.
if (!await raft.ConfirmLocalApplicationAsync(partitionId, cancellationToken))
    return;

if (jobState.OwnerOf(jobId) != workerId)
    return;

await RunJobWithIdempotencyKey(jobId, cancellationToken);
```

`GetPrefixPartitionKey` hashes `jobs/{jobId}`, including the job ID. This means that jobs spread across partitions. `GetPartitionKey` would hash only `jobs` and send all jobs to one partition.

## Applying State

Each committed job event updates your local job projection. Workers check that projection before they start or retry a job.

```csharp
raft.OnReplicationReceived += (partitionId, log) =>
{
    switch (log.LogType)
    {
        case "JobStarted":
            // Keeps the first claim for a job and ignores later ones.
            jobState.ApplyStarted(log.LogData!);
            break;
        case "JobCompleted":
            jobState.ApplyCompleted(log.LogData!);
            break;
        case "JobFailed":
            jobState.ApplyFailed(log.LogData!);
            break;
    }

    return Task.FromResult(true);
};
```

## What Your Application Owns

Kommander orders the job transitions. Your application owns the rest.

- The job queue and the dead-letter handling.
- The timeout policy and the retry limits.
- The idempotency keys and the side effects.

## Notes

- External side effects need idempotency keys.
- Commit the intent before performing the side effect.
- Commit the result after the side effect completes.
- On recovery, inspect the committed job state and decide whether timed-out work should be retried. An indeterminate write can leave a job in the started state, and no worker then processes it.
