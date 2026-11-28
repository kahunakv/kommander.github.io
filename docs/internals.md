# Internals

This section explains the runtime below the public API. Read it before you operate or debug a cluster, or before you contribute to Kommander.

Kommander is organized around one core rule.

> A partition's mutable Raft state has one owner at a time.

The current implementation follows this rule with explicit components, such as partition executors and fair WAL schedulers. Other threads don't update Raft state directly.

## Where To Go Next

| Read this | When you want to know |
| --- | --- |
| [Runtime](internals/runtime.md) | What `JoinCluster` starts, the order `LeaveCluster` stops it, and who owns which resource. |
| [Scheduler Internals](internals/scheduler.md) | How a partition executor drains its work, and how WAL work is batched and kept fair. |
| [Backpressure And Admission Control](internals/backpressure-and-admission-control.md) | What happens under overload and what your callers see. |
| [WAL Internals](internals/wal.md) | How a node recovers after a restart, and the write paths for leaders and followers. |
| [Leader Election Internals](internals/leader-election.md) | Why a node did or did not become leader. |
| [Leadership Control](operations/leadership-control.md) | How to wait for a leader or confirm leadership, and how to move it in a test. |
| [Log Backfill And Catch-Up](guides/log-backfill-and-catch-up.md) | How a follower that fell behind is repaired. |
| [Transport Batching](operations/transport-batching.md) | How Raft messages share a transport request, and the limits on a batch. |
| [Partitions And Splitting](internals/partitions-and-splitting.md) | How a key maps to a partition, and what a split does. |
| [Compaction Internals](internals/compaction.md) | Why the WAL is growing, and what compaction can remove. |
| [Metrics And Diagnostics](internals/metrics-and-diagnostics.md) | The metrics and logs of the runtime. |
| [Testing](operations/testing.md) and [Deterministic Testing](operations/deterministic-testing.md) | How to run the test suite and replay a failing simulation. |

## Main Components

The component table is in [Main Components](architecture/overview.md#main-components) of the Architecture Overview.

## Request Flow

A typical application write takes nine steps.

1. The caller invokes `IRaft.ReplicateLogs`.
2. `RaftManager` finds the target `RaftPartition`.
3. `RaftPartition` checks that the local node is the partition leader.
4. The partition posts a client operation to `RaftPartitionExecutor`.
5. `RaftPartitionStateMachine` creates a proposal and asks `RaftWriteAhead` to queue the write on `FairWalScheduler`.
6. By default (`FanOutBeforeLocalWrite = true`), the leader sends append-log messages to followers as soon as the write is queued. This means that the local write and the fan-out overlap.
7. `FairWalScheduler` writes to the configured `IWAL` adapter, and the completion is posted back to the same partition executor.
8. The proposal reaches quorum only when the leader's own write is done and enough followers have acknowledged. It is then committed or left for manual commit, depending on `autoCommit`.
9. Committed entries reach the application through `OnReplicationReceived`.

With `FanOutBeforeLocalWrite = false`, step 6 comes after step 7. Promotion barriers and checkpoints always use that serial order. See [Leader Write Path](internals/wal.md#leader-write-path).

```mermaid
sequenceDiagram
    participant C as Caller
    participant M as RaftManager
    participant P as RaftPartition
    participant E as RaftPartitionExecutor
    participant S as State machine + RaftWriteAhead
    participant W as FairWalScheduler + IWAL
    participant F as Followers
    participant A as OnReplicationReceived

    C->>M: IRaft.ReplicateLogs
    M->>P: route to target partition
    Note over P: local node must lead the partition
    P->>E: post client operation
    E->>S: run proposal
    par local write
        S->>W: persist proposed entries
        W-->>E: WAL completion
    and fan-out
        S->>F: AppendLogs
        F-->>E: append acks
    end
    Note over S: quorum reached (leader write included)
    alt autoCommit true
        S->>W: committed marker
        S-->>C: committed result
    else autoCommit false
        S-->>C: result with TicketId for CommitLogs or RollbackLogs
    end
    S-)A: committed entries
```

Each input to a partition becomes a partition operation, for example a network message or a storage completion. Inputs do not mutate the partition state from random threads.

<ArchDiagram
  group="One partition"
  sources={[
    {label: 'Client calls', icon: 'user'},
    {label: 'Transport messages', icon: 'server'},
    {label: 'Timer ticks', icon: 'chip'},
    {label: 'WAL completions', icon: 'log'},
  ]}
  hub={{label: 'Partition executor', icon: 'layers'}}
  targets={[
    {label: 'RaftWriteAhead', sub: '(fair read and WAL schedulers, then IWAL)', icon: 'database'},
    {label: 'RaftTransportDispatcher', sub: '(outbound protocol messages)', icon: 'server'},
  ]}
  title="Four kinds of input enter the single partition executor: client calls, transport messages, timer ticks, and WAL completions. Only the executor mutates partition state. It hands storage work to RaftWriteAhead and outbound messages to RaftTransportDispatcher."
/>

