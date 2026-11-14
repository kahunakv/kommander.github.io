# Idempotent Job Processing

Use Kommander to make job state transitions explicit before workers perform side effects.

In this recipe, Kommander records the job lifecycle, so every node agrees that a job moved from pending to started, completed, or failed. Your workers run the jobs.

## Problem

Distributed workers can crash at awkward times:

- after claiming a job but before persisting ownership
- after calling an external API but before marking the job complete
- after timing out while another node takes over.

Without a replicated decision log, nodes may disagree about whether a job is pending, running, completed, or failed.

## When This Is a Good Fit

Use this pattern when work can be retried, but duplicate side effects would be harmful. Examples include sending notifications, charging a customer, indexing a document, or importing a batch of data.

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

That check alone cannot stop two workers from both claiming a job. Both can read `pending`, and both `JobStarted` commands can commit, so `Success` does not mean this worker won. Let the apply step keep the first claim for each job, and start work only after you read that result.

An idempotency key is a stable identifier that lets an external system recognize a repeated request. For example, `charge/order-123/payment-1` tells a payment provider that retries are the same logical charge, not new charges.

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

`GetPrefixPartitionKey` hashes the whole key, so jobs spread across partitions. `GetPartitionKey` would hash only `jobs`, which sends every job to one partition.

## Applying State

Each committed job event updates your local job projection. That projection is what workers check before deciding whether to start, retry, or skip a job.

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

Kommander orders the job transitions. Your application owns the job queue, timeout policy, retry limits, dead-letter handling, idempotency keys, and the actual side effects.

## Notes

- External side effects still need idempotency keys.
- Commit the intent before performing the side effect.
- Commit the result after the side effect completes.
- On recovery, inspect the committed job state and decide whether timed-out work should be retried. An indeterminate write can leave a job marked started with no worker.
