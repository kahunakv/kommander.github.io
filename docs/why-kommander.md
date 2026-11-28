---
sidebar_position: 2
---

# Why Kommander?

Kommander is for .NET applications that need several processes to agree on important decisions and continue safely when a node fails.

It provides a production-oriented Raft runtime as an embeddable library. Kommander handles the consensus work, such as leader election and durable recovery. Your service owns its API and its business logic.

## Consistent Decisions Across Nodes

Running the same service on several machines does not automatically make its decisions consistent. Two nodes can accept conflicting updates, a process can fail after writing only part of a change, or a network partition can leave both sides believing they should proceed.

Kommander gives those nodes one agreed order of changes for each partition.

1. One node acts as leader.
2. The leader proposes an application command.
3. A quorum of replicas stores the command. With a durable WAL adapter and `syncWrites` on (the default), the quorum stores it durably.
4. The replicas apply committed commands in the same order.
5. Another node can become leader when the current leader is unavailable.

## Consensus In Your Process

Many consensus systems are complete databases or separate infrastructure services. Kommander is a library in your .NET process.

This model fits a service that already owns its domain state and its API. You get an ordered stream of replicated commands, and you define the data model. Leader-aware work can be part of your application code, and you don't operate a separate coordination service. Tests use the same consensus APIs with in-memory adapters.

Your code creates the `RaftManager` and chooses its adapters. It also decides how each committed command changes your application state.

<ArchDiagram
  group="Kommander, embedded in your process"
  sources={[
    {label: 'Your API', icon: 'user'},
    {label: 'Your state machine', icon: 'chip'},
    {label: 'Leader-aware workers', icon: 'server'},
  ]}
  hub={{label: 'RaftManager', icon: 'layers'}}
  targets={[
    {label: 'IWAL', sub: 'RocksDB, SQLite, Solarium, in-memory', icon: 'database'},
    {label: 'ICommunication', sub: 'gRPC, REST, in-memory', icon: 'server'},
    {label: 'IDiscovery', sub: 'Static, dynamic, multicast', icon: 'chip'},
  ]}
  title="Your API, your state machine, and your leader-aware workers call a RaftManager in your own .NET process. The RaftManager uses three adapters that you choose. IWAL stores the log durably. ICommunication carries the traffic between nodes. IDiscovery finds peers."
/>

## What You Get

### Raft Consensus

Kommander implements Raft for each partition, from leader election and pre-vote to follower catch-up and leadership transfer. It also recovers each partition from the WAL after a restart.

Your application code doesn't implement election timers or quorum tracking.

### Independent Partitions

Each user partition is a separate Raft group with a separate leader. Different nodes can lead different partitions. This means that independent workloads can make progress at the same time, and their decisions don't all go through one cluster-wide leader.

```mermaid
flowchart LR
    subgraph N1["Node 1"]
        direction TB
        N1P1["Partition 1<br/>leader"]:::leader
        N1P2["Partition 2<br/>follower"]
        N1P3["Partition 3<br/>follower"]
    end
    subgraph N2["Node 2"]
        direction TB
        N2P1["Partition 1<br/>follower"]
        N2P2["Partition 2<br/>leader"]:::leader
        N2P3["Partition 3<br/>follower"]
    end
    subgraph N3["Node 3"]
        direction TB
        N3P1["Partition 1<br/>follower"]
        N3P2["Partition 2<br/>follower"]
        N3P3["Partition 3<br/>leader"]:::leader
    end
    N1 ~~~ N2 ~~~ N3
```

Partition `0` is reserved for Kommander's system state. Application partitions start at `1`.

By default, user partitions are replicated to all committed voters. For larger clusters, `ReplicationFactor` gives each user partition a fixed-size replica set. This means that the storage and heartbeat traffic of a partition don't grow with the total cluster size, and its quorum doesn't either.

### Pluggable Storage And Transport

Each deployment picks its components from these adapters.

| Concern | Built-in choices |
| --- | --- |
| Durable WAL | RocksDB or SQLite |
| External WAL | An `IWAL` implementation such as the Solarium adapter |
| Test WAL | In-memory |
| Network transport | gRPC or REST/JSON |
| Test transport | In-memory |
| Discovery | Static, dynamic, multicast |

The consensus API doesn't change when you change adapters.

### Runtime Cluster Changes

After the first deployment, you can do these things without a restart.

- Add nodes as non-voting learners, and promote them after catch-up.
- Remove members through a committed cluster roster.
- Detect node failure through SWIM-style probing.
- Create and remove user partitions.
- Split and merge user partitions.
- Place user partition replicas by replication factor.
- Fence stale routing decisions with partition generations.
- Redistribute partition leaders by count and measured load.
- Drain leadership away from nodes with unusually slow WAL commit latency.

### Storage Efficiency And Backpressure

Fair schedulers keep one busy partition from monopolizing synchronous WAL work. Cross-partition group commit can combine writes into fewer storage flushes. Admission limits put a bound on the size of the client and WAL queues.

Checkpoints and bounded compaction keep old recoverable history under control. Partition quiescence reduces heartbeat traffic when a cluster has many idle partitions.

The optional leader balancer can also move leadership away from a node whose WAL commit latency is much worse than its peers. That does not evict the node or remove its replicas; it reduces leader-side write pressure while operators investigate the storage path.

### Security And Diagnostics

The network transports support TLS and shared-secret request authentication with replay protection. For a per-node transport identity, use mutual TLS. gRPC and REST deployments can use client certificates and SHA-256 thumbprint pinning when nodes must authenticate each other during the TLS handshake.

Metrics and structured logs show the state of the runtime, for example the queue depth of each partition and the latency of each operation class. Use them to explain slow or degraded behavior during load tests and production incidents.

### Fast Tests In One Process

The in-memory adapters let a test run several nodes in one process. Tools such as deterministic election seeds and virtual-time simulation help reproduce timing-sensitive behavior.

### Jepsen Fault Testing

Kommander is also tested by a [Jepsen test suite](https://github.com/kahunakv/kommander-jepsen). The suite embeds the library in a small ASP.NET harness and checks its behavior under distributed-system faults. It tests a five-node cluster. Its default transport is gRPC, and REST is available as a transport option.

- A register workload checks a linearizable compare-and-set register with Knossos.
- A log-append workload checks replica agreement, acknowledged-entry durability, uniqueness, exactly-once apply, and monotonic application.
- Nemeses (fault injectors) cause network partitions, process kills, pauses, membership leave/join churn, and clock skew.

A green run means that the checkers found none of the anomalies that they look for under that run's fault schedule, for example a stale read or a lost acknowledged entry. A green run is not a proof of correctness.

The suite has found real defects, including two different entries committed at one log index. The project fixed that one. A related finding, an acknowledged append missing from all replicas, has not recurred since that fix. Its root cause is probably the same defect, but this is not proven. [FINDINGS.md](https://github.com/kahunakv/kommander-jepsen/blob/main/FINDINGS.md) records each finding and its status.

## What Your Application Owns

Kommander is not a finished database, and it leaves these parts to your application.

- Your public API.
- Your command and serialization format.
- Your domain schema or indexes.
- Authorization rules.
- How committed commands update application state.
- How clients find or route to the current partition leader.
- How application state moves when a partition is split or merged.

This boundary gives you flexibility, and it makes Kommander an architectural choice: you build a replicated state machine with the library.

## Good Fits

- Replicated control planes.
- Partitioned metadata and routing services.
- Durable workflow or job coordination.
- Leader-owned schedulers and workers.
- Cluster configuration and placement decisions.
- Embedded coordination in an ASP.NET Core service.

For example, a deployment controller can replicate rollout commands, a scheduler can elect one owner per queue partition, or a metadata service can keep tenant placement decisions ordered across nodes.

## When Not To Choose It

Another solution is a better choice when one of these conditions is true.

- One process is sufficient, and quorum availability adds no value.
- Eventual consistency is acceptable, and higher write availability matters more than one agreed order.
- You need a ready-made API, for example SQL or a lock service.
- Your workload can't be represented as deterministic commands applied in order.
- You don't want the application to own the state machine and the routing to the leader.
- The failure model doesn't justify the cost of a quorum of nodes.

A managed database or established coordination service is often the better choice when its data model already matches the application. Kommander is most useful when the domain model must remain yours and consensus needs to live in the service.

## Practical Tradeoffs

Consensus improves safety, but it has costs.

- A write needs a quorum. This means that its latency includes storage and network round trips.
- The minority side of a network partition can't commit new work.
- Durable state-machine behavior must be deterministic and replayable.
- A production deployment needs careful configuration, for example of timeouts and storage.
- Partitioning doesn't increase throughput if the work can't be divided cleanly.

Kommander gives mechanisms and diagnostics for these costs. However, your design must account for them.

## License And Status

Kommander uses the MIT license, which is not a copyleft license. You can use and modify Kommander in commercial or internal applications and distribute it, subject to the license notice and terms.

Kommander is designed for production-oriented embedded coordination. Before adoption, you should test your configuration and operational behavior against your production requirements.

Three kinds of evidence back the consensus path, and each covers a limited scope. Jepsen tests a real five-node cluster under injected faults. Deterministic simulation tests real three-node clusters in one process, with a simulated clock, network, and disk. TLA+ models in the repository's `formal/` folder cover the commit and durability path of a small configuration. None of them is a proof that your deployment is correct.

## Used By

- [CamusDB](https://camusdb.github.io/)
- [Kahuna](https://kahunakv.github.io/)

## Where To Go Next

- New to consensus: read [Kommander](./intro.md)
- Ready to try it: follow [Getting Started](./getting-started.md)
- Evaluating the design: read the [Architecture Overview](./architecture/overview.md)
- Looking for concrete applications: browse the [Recipes](./recipes.md)
- Planning production settings: review [Configuration](./reference/configuration.md) and [Metrics And Diagnostics](./internals/metrics-and-diagnostics.md)
