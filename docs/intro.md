---
sidebar_position: 1
---

# Kommander

Kommander is an open-source distributed consensus library for C#/.NET. It helps several running processes agree on the same ordered stream of changes, even when a node restarts or loses its network connection.

Kommander implements [Raft](https://raft.github.io/), a consensus algorithm. You can think of it as a shared notebook for important decisions.

1. One node is allowed to write the next line for a partition.
2. A majority of that partition's replicas copy that line.
3. After the majority has it, the line is committed.
4. The nodes read committed lines in the same order and update their local state.

```mermaid
sequenceDiagram
    participant App as Your service
    participant L as Leader (Node 1)
    participant F1 as Follower (Node 2)
    participant F2 as Follower (Node 3)
    App->>L: Propose the next line
    L->>F1: Copy the line
    L->>F2: Copy the line
    F1-->>L: Stored
    Note over L,F1: Majority (2 of 3) has the line, so it is committed
    L-->>App: Committed
    F2-->>L: Stored
    Note over L,F2: Every node applies committed lines in the same order
```

Your application decides what the lines mean. A line might mean "job 123 started", "tenant 42 moved to node A", or "workflow abc advanced to the next step".

## Basic Terms

| Term | Meaning |
| --- | --- |
| Node | One running process that participates in the cluster. |
| Partition | An independent stream of decisions. Different partitions can have different leaders. |
| Leader | The node currently allowed to propose new decisions for a partition. |
| Follower | A node that receives and stores decisions from the leader. |
| Quorum | A majority of a partition's voting replicas. Kommander waits for quorum before treating a proposal as committed. |
| Log | The ordered list of decisions for a partition. |
| State machine | Your application code that applies committed log entries to local state. |
| WAL | Write-ahead log. Durable storage used to remember Raft log entries across restarts. |

## What You Can Build

Use Kommander when one server is not enough, and independent decisions on each server would conflict.

- Replicated state machines where the replicas apply the same commands in the same order.
- Highly available control planes where another node can continue after the leader fails.
- Partitioned metadata services, for example for tenants or jobs.
- Leader-aware workers where one node at a time can commit decisions for a partition. However, a former leader can act locally until it learns of the new leader. This means that side effects need [fencing](./recipes/leader-owned-workers.md).
- Durable coordination layers embedded in your own .NET service.
- Local simulations and tests of distributed behavior, with several nodes in one process.

## What A Quorum Prevents

A process can pause, a network call can time out, a node can restart after it writes data locally, or two machines can disagree about which one leads.

Raft commits a change only after a quorum of replicas stores it. A leader that cannot reach a quorum cannot commit new work. A leader that reaches a quorum commits changes in one agreed order. Two nodes therefore cannot commit conflicting versions of the same state.

## How A Service Uses Kommander

Kommander supplies the consensus mechanics, such as leader election and log replication. Your code supplies the domain state machine.

A typical service sets up Kommander in six steps.

1. Start one `RaftManager` per process.
2. Configure how nodes discover each other.
3. Choose a write-ahead log implementation, for example RocksDB for durable storage or in-memory storage for tests.
4. Choose a transport, for example gRPC between servers or in-memory communication for tests.
5. Subscribe to callbacks that restore and apply committed log entries.
6. Propose changes through `ReplicateLogs` when the local node is leader for a partition.

The most important callback is `OnReplicationReceived`. That is where your service receives a committed log entry and updates its state.

## What Your Application Owns

Kommander is a library. It is not a finished database, key/value store, lock service, sequencer, cache, or scripting engine. Kommander owns the consensus mechanics, and your application owns the rest.

| Kommander owns | Your application owns |
| --- | --- |
| Leader election and log replication | The API and the data model |
| Commit tracking and recovery | The serialization format and the business rules |
| Storage of the Raft log in the WAL | Authorization and state transitions |

## What Kommander Provides

- Per-partition Raft leader election.
- Quorum-based log replication.
- Optional per-partition replica placement through `ReplicationFactor`.
- Automatic commit or explicit commit and rollback.
- Hybrid logical clock proposal tickets.
- Runtime membership changes.
- Partition splits and merges.
- Checkpoints and snapshot installation.
- Node authentication with shared secrets or mutual TLS.
- Metrics and structured logs.
- Event callbacks, for example `OnReplicationReceived` and `OnLeaderChanged`.
- ASP.NET Core route extensions for Raft endpoints.

The adapters are pluggable. Each deployment picks one adapter of each type.

| Adapter type | Built-in options |
| --- | --- |
| WAL | RocksDB, SQLite, in-memory. External `IWAL` implementations such as [SolariumWAL](./operations/solarium-wal.md) also work. |
| Communication | gRPC, REST/JSON, in-memory |
| Discovery | Static, dynamic, multicast |

Kommander targets .NET 8 and .NET 10 (`net8.0`, `net10.0`). It also has browser targets (`net8.0-browser`, `net10.0-browser`) for [thread-free embedded mode](./guides/thread-free-embedded-mode.md).

## When To Use It

Use Kommander when you build a replicated service and want the consensus core separate from your domain storage and your command format. [Why Kommander?](./why-kommander.md) lists good fits and the cases where another tool is the better choice.

:::warning
Kommander is a production-oriented consensus library. As with any quorum-based storage component, you should test your configuration and failure behavior against your workload before rollout.
:::
