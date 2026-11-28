# Hybrid Logical Clocks

Kommander uses hybrid logical clock timestamps as proposal tickets. A hybrid logical clock, or HLC, combines a physical clock reading with a logical counter. The idea comes from the paper [Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases](https://cse.buffalo.edu/tech-reports/2014-04.pdf).

Machine clocks drift and jump. This means that a wall-clock time can't order events safely across nodes. A pure logical counter orders events, but it isn't linked to real time. An HLC does both. It is close to real time, and it gives a unique order to events with the same physical time.

Read this page when you use manual commit or rollback. Those calls take the HLC ticket of a proposal. Read it also when you want to know why tickets remain in order after a restart. You do not need to manage the clock. You create a `HybridLogicalClock` for the node, and Kommander advances it.

## HLC Properties

Even with NTP, clocks drift and jump. High write concurrency also produces timestamps that are very close together. An HLC has three properties that handle these problems.

- It is close to physical time. This means that timestamps are easy to relate to real time.
- It includes a logical counter. Events that happen at the same physical time are ordered by the counter.
- It can advance when a node receives a timestamp from another node, preserving causal ordering across messages.

In this example, Node 2's wall clock reads `95` while Node 1's reads `100`. The diagram shows timestamps as (physical, logical).

```mermaid
sequenceDiagram
    participant N1 as Node 1 (leader)
    participant N2 as Node 2 (follower)

    Note over N1: local event, clock reads 100, stamp (100, 0)
    N1->>N2: AppendLogs stamped (100, 0)
    Note over N2: receive event, own clock 95, advances to (100, 1)
    N2-->>N1: ack stamped (100, 1)
    Note over N1: receive event, advances to (100, 2)
```

## HLC Shape

Conceptually, an HLC timestamp has three pieces.

| Piece | Purpose |
| --- | --- |
| Physical time | The node's local wall-clock time component. |
| Logical counter | A tie-breaker that advances when physical time is equal or when remote events force the local clock forward. |
| Node id | A final disambiguator used to make timestamps unique across nodes. |

Kommander's `HLCTimestamp` is used as a proposal ticket. It is not the Raft log index, and it does not replace Raft's term or commit rules. It identifies and tracks an in-flight proposal. Raft decides whether that proposal is committed.

## How Kommander Uses HLCs

`RaftReplicationResult.TicketId` contains the HLC timestamp for a proposal. Use this ticket to commit or roll back a proposal manually.

```csharp
RaftReplicationResult proposal = await raft.ReplicateLogs(
    partitionId: 1,
    type: "Reservation",
    data: payload,
    autoCommit: false,
    cancellationToken: cancellationToken
);

if (!proposal.Success)
    throw new InvalidOperationException($"Proposal failed: {proposal.Status}");

await raft.CommitLogs(1, proposal.TicketId);
```

You can also call the clock directly.

```csharp
HybridLogicalClock clock = new();
HLCTimestamp timestamp = clock.SendOrLocalEvent(nodeId: 1);
```

Use the HLC timestamp as an identifier for Kommander proposal control. Use `RaftReplicationResult.LogIndex` when you need the committed position in the partition log.

## Recovery Floor

Durable WAL adapters persist a per-partition HLC floor. The floor is an upper bound on the physical HLC component of timestamps already written to that partition's log.

On restore, Kommander merges that floor into the local hybrid logical clock before the node can mint new proposal timestamps. It also considers the maximum timestamp from entries read during recovery. This prevents a restart from producing a new proposal ticket that sorts behind entries already in the WAL, for example after a wall-clock correction or a compaction.

```mermaid
flowchart LR
    F[("Persisted HLC floor")] --> MAX["Higher of the two"]
    R[("Max timestamp of entries read on restore")] --> MAX
    MAX -->|"merged before minting"| CLK["Node HybridLogicalClock"]
    CLK --> T["New proposal tickets sort after restored entries"]
```

The floor is not a consensus rule, and it does not replace any Raft rule, such as terms or commit checks. It is a timestamp hygiene rule for proposal tickets and for consumers that use HLCs as an operational ordering key.

## Further Reading

- [Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases](https://cse.buffalo.edu/tech-reports/2014-04.pdf), the HLC paper by Kulkarni, Demirbas, Madappa, Avva, and Leone.
- [Logical Physical Clocks PDF mirror](https://cse.buffalo.edu/~demirbas/publications/hlc.pdf), an alternate paper URL from the University at Buffalo.
