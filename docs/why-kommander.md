---
sidebar_position: 2
---

# Why Kommander?

Kommander is for .NET applications that need several processes to agree on important decisions and continue safely when a node fails.

It provides a production-oriented Raft runtime as an embeddable library. Your service keeps its API, data model, authorization, and business logic while Kommander handles leader election, ordered replication, quorum commits, durable recovery, and cluster coordination.

## Consistent Decisions Across Nodes

Running the same service on several machines does not automatically make its decisions consistent. Two nodes can accept conflicting updates, a process can fail after writing only part of a change, or a network partition can leave both sides believing they should proceed.

Kommander gives those nodes one agreed order of changes. For each partition:

1. one node acts as leader
2. the leader proposes an application command
3. a quorum of replicas stores the command, durably with a durable WAL adapter and `syncWrites` on (the default)
4. every replica applies committed commands in the same order
5. another node can become leader when the current leader is unavailable.

## Consensus Inside Your Process

Many consensus systems are complete databases or separate infrastructure services. Kommander runs inside your .NET process.

This model fits when:

- your domain state and API already belong in an existing service
- you need an ordered replicated command stream rather than a predefined database model
- leader-aware work should run beside your application code
- deploying and operating another standalone coordination service would add unnecessary complexity
- tests should exercise the same consensus APIs with in-memory adapters.

You construct `RaftManager`, choose its adapters, subscribe to committed-log callbacks, and decide how each command changes your application state.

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
  title="Your API, your state machine, and your leader-aware workers call into a RaftManager that runs inside your own .NET process. The RaftManager uses the adapters you choose: IWAL for durable log storage, ICommunication for node-to-node transport, and IDiscovery for finding peers."
/>

## What You Get

### Raft Consensus

Kommander implements per-partition leader election, pre-vote, quorum-based log replication, commit tracking, follower catch-up, leadership transfer, and durable restart recovery.

You do not have to implement election timers, term handling, vote rules, log matching, stale-leader rejection, or quorum tracking in application code.

### Independent Partitions

Each user partition has its own Raft group and leader. Different nodes can lead different partitions, allowing independent workloads to make progress without sending every decision through one cluster-wide leader.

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

By default, every user partition is replicated to every committed voter. For larger clusters, `ReplicationFactor` lets each user partition use a fixed-size replica set, so storage, heartbeats, and quorum width do not have to grow with the total cluster size.

### Pluggable Storage And Transport

Choose the components that fit your deployment:

| Concern | Built-in choices |
| --- | --- |
| Durable WAL | RocksDB, SQLite, or external Solarium adapter |
| Test WAL | In-memory |
| Network transport | gRPC or REST/JSON |
| Test transport | In-memory |
| Discovery | Static, dynamic, or multicast |

The consensus API is the same for every combination of adapters.

### Runtime Cluster Changes

After the first deployment, you can:

- add nodes as non-voting learners and promote them after catch-up
- remove members through a committed cluster roster
- detect node failure through SWIM-style probing
- create, split, merge, and remove user partitions
- place user partition replicas by replication factor
- fence stale routing decisions with partition generations
- redistribute partition leaders by count and measured load
- drain leadership away from nodes with unusually slow WAL commit latency.

### Storage Efficiency And Backpressure

Fair schedulers keep one busy partition from monopolizing synchronous WAL work. Cross-partition group commit can combine writes into fewer storage flushes, while admission limits prevent client and WAL queues from growing without bound.

Checkpoints and bounded compaction keep old recoverable history under control. Partition quiescence reduces heartbeat traffic when a cluster has many idle partitions.

The optional leader balancer can also move leadership away from a node whose WAL commit latency is much worse than its peers. That does not evict the node or remove its replicas; it reduces leader-side write pressure while operators investigate the storage path.

### Security And Diagnostics

The network transports support TLS-aware configuration, shared-secret request authentication, replay protection, and mutual TLS for per-node transport identity. gRPC and REST deployments can use client certificates and SHA-256 thumbprint pinning when cluster nodes need to authenticate each other during the TLS handshake.

Metrics and structured logs expose partition queue depth, WAL queue depth and batching, operation latency by class, stale completions, heartbeat and election delay, leader-balancer behavior, and admission rejections. Use them to explain slow or degraded behavior during load tests and production incidents.

### Testing Without A Separate Cluster

In-memory discovery, communication, and WAL adapters let tests run several nodes in one process. Deterministic election seeds, virtual-time simulation tools, stable-leader waiting, and fault-injection hooks help reproduce timing-sensitive behavior.

### Jepsen Fault Testing

Kommander is also exercised by a [Jepsen test suite](https://github.com/kahunakv/kommander-jepsen) that embeds the library in a small ASP.NET harness and checks behavior under distributed-system faults.

The suite runs against a five-node cluster and includes:

- a linearizable compare-and-set register workload checked with Knossos
- a log-append workload that checks replica agreement, acknowledged-entry durability, uniqueness, exactly-once apply, and monotonic application
- nemeses for network partitions, process kills, pauses, membership leave/join churn, and clock skew
- gRPC as the default transport path, with REST available as a transport option.

A green run shows that these workloads found no stale reads, lost acknowledged entries, divergent logs, duplicate application, or ordering anomalies under that run's fault schedule. It is not a proof of correctness.

The suite has found real defects, including two different entries committed at one log index. The project fixed that one. A related finding, an acknowledged append missing from every replica, has not recurred since that fix, and its root cause is probably the same defect but is not proven. [FINDINGS.md](https://github.com/kahunakv/kommander-jepsen/blob/main/FINDINGS.md) records each finding and its status.

## What Your Application Still Owns

Kommander is not a finished database. It does not define:

- your public API
- your command and serialization format
- your domain schema or indexes
- authorization rules
- how committed commands update application state
- how clients find or route to the current partition leader
- how application state moves when a partition is split or merged.

This boundary gives you flexibility, and it makes Kommander an architectural choice: you build a replicated state machine with the library.

## Good Fits

Kommander fits these workloads:

- replicated control planes
- partitioned metadata and routing services
- durable workflow or job coordination
- leader-owned schedulers and workers
- cluster configuration and placement decisions
- embedded coordination inside an ASP.NET Core service.

For example, a deployment controller can replicate rollout commands, a scheduler can elect one owner per queue partition, or a metadata service can keep tenant placement decisions ordered across nodes.

## When Not To Choose It

Use a different solution when:

- one process is sufficient and quorum availability adds no value
- eventual consistency is acceptable and higher write availability is more important than one agreed order
- you need a ready-made SQL, key/value, cache, queue, or lock-service API
- your workload cannot be represented as deterministic commands applied in order
- you do not want the application to own state-machine and leader-routing behavior
- operating a quorum of nodes is not justified by the failure model.

A managed database or established coordination service is often the better choice when its data model already matches the application. Kommander is most useful when the domain model must remain yours and consensus needs to live inside the service.

## Practical Tradeoffs

Consensus improves safety, but it has costs:

- a write needs quorum, so latency includes storage and network round trips
- a minority partition cannot safely commit new work
- durable state-machine behavior must be deterministic and replayable
- membership, timeouts, storage, security, and monitoring need production configuration
- partitioning increases throughput only when work can be divided cleanly.

Kommander gives mechanisms and diagnostics for these costs. Your design must still account for them.

## License And Status

Kommander uses the MIT license. It can be used, modified, and distributed in commercial or internal applications without a copyleft requirement, subject to the license notice and terms.

Kommander is designed for production-oriented embedded coordination. Evaluate configuration, storage, security, monitoring, and operational behavior against your production requirements before adoption.

Three kinds of evidence back the consensus path, and each covers a limited scope. Jepsen tests a real five-node cluster under injected faults. Deterministic simulation runs real three-node clusters in one process, with simulated time, network, and disk. TLA+ models in the repository's `formal/` folder cover the commit and durability path of a small configuration. None of them is a proof that your deployment is correct.

## Used By

Kommander is used by:

- [CamusDB](https://camusdb.github.io/)
- [Kahuna](https://kahunakv.github.io/)

## Where To Go Next

- New to consensus: read [Kommander](./intro.md)
- Ready to try it: follow [Getting Started](./getting-started.md)
- Evaluating the design: read the [Architecture Overview](./architecture/overview.md)
- Looking for concrete applications: browse the [Recipes](./recipes.md)
- Planning production settings: review [Configuration](./reference/configuration.md) and [Metrics And Diagnostics](./internals/metrics-and-diagnostics.md)
