# Transport Batching

Transport batching reduces the network cost of Raft traffic. Kommander puts many small Raft messages for one peer into a single transport request. The nodes then send fewer requests and spend less time on the overhead of each message. The gain is largest under a heavy write load.

Batching is automatic. Application code does not call `BatchRequests`, and you do not need to configure it. Read this page in one of these three cases.

- You write a custom transport adapter, and it must implement `BatchRequests`.
- You must limit the memory that a leader uses for a slow peer. See [Per-Peer Outbound Budget](#per-peer-outbound-budget).
- You run a write-heavy cluster on gRPC and want fewer stream writes. See [gRPC Append-Log Coalescing](#grpc-append-log-coalescing). This option is off by default.

## What Gets Batched

Four kinds of transport traffic are batched.

- append-log traffic
- append completions
- vote and handshake traffic
- control-plane messages such as step-down notices and leadership-transfer requests.

<ArchDiagram
  group="Outbound path to one peer"
  sources={[{label: 'Append-log traffic', icon: 'log'}, {label: 'Append completions', icon: 'log'}, {label: 'Votes and handshakes', icon: 'lock'}, {label: 'Control-plane messages', icon: 'server'}]}
  hub={{label: 'BatchRequests', icon: 'layers'}}
  targets={[{label: 'Peer node', sub: '(one transport request)', icon: 'server'}]}
  title="BatchRequests combines the four kinds of Raft traffic for one peer into a single transport request to that peer."
/>

This reduces per-message overhead and gives transports one place to send mixed Raft traffic efficiently.

Each frame has two limits: up to 64 requests, and up to `MaxOutboundBatchBytes` of log payload (default 4 MiB). A request that does not fit starts the next frame, and order per peer is kept. A single request larger than the byte limit is sent alone. This means that an oversized entry can't stall its partition. On gRPC, the receiver's `GrpcMaxMessageBytes` (default 16 MiB) is then the real ceiling. Creating a `RaftManager` fails if `MaxOutboundBatchBytes` is larger than `GrpcMaxMessageBytes`.

## Transport Adapters

The communication contract includes `BatchRequests`.

```csharp
Task<BatchRequestsResponse> BatchRequests(
    RaftManager manager,
    RaftNode node,
    BatchRequestsRequest request
);
```

The current adapters use that contract in different ways.

- `GrpcCommunication`: streaming batch requests.
- `RestCommunication`: HTTP JSON batch endpoint.
- `InMemoryCommunication`: in-process batch dispatch for tests and simulations.

## Internal Traffic And Pooling

Internal Raft traffic shares this batching path, which reduces transport churn under load.

The gRPC transport pools short-lived batch request objects and item lists used by this path. That pooling does not change wire behavior or configuration. It reduces allocation pressure when the cluster is sending many small Raft control and replication messages.

## Per-Peer Outbound Budget

Each peer has an outbound dispatcher queue between the Raft state machine and the transport. `MaxOutboundQueueBytesPerPeer` bounds the total log-payload bytes that can sit queued for one peer.

When the budget is exceeded, Kommander drops additional entry-carrying `AppendLogs` messages for that peer. This puts a bound on the queued log payload for that peer. This is safe because append traffic is retried by the heartbeat and backfill paths after the queue drains. Other messages, for example votes and empty heartbeats, are not dropped by this byte budget.

```mermaid
flowchart TD
    M(["Outbound message for a peer"]) --> K{"Entry-carrying AppendLogs?"}
    K -- no --> Q["Queue for the peer"]
    K -- yes --> B{"Queued log bytes over MaxOutboundQueueBytesPerPeer?"}
    B -- no --> Q
    B -- yes --> X["Drop the message"]
    X -.-> H["Heartbeat and backfill resend it after the queue drains"]
    Q --> T["BatchRequests to the peer"]
```

| Property | Default | Description |
| --- | ---: | --- |
| `MaxOutboundQueueBytesPerPeer` | `64 MiB` | Maximum queued log-payload bytes for one outbound peer. Values at or below `0` remove the bound and are not recommended. |

A rising outbound queue usually means that the peer is paused or unreachable. It can also mean that the peer doesn't drain its transport fast enough. The byte budget protects the leader's memory while preserving the normal retry path.

## gRPC Append-Log Coalescing

The gRPC transport can also coalesce append-log stream writes.

When `GrpcEnableAppendLogsCoalescing = true`, Kommander watches each outbound append-log stream. If a write to that stream is already in flight, later append-log items queue behind it. When the stream becomes available, the flusher drains up to `GrpcAppendLogsMaxCoalesceBatch` queued items into one `GrpcBatchRequestsRequest`.

This is driven by natural backpressure. Kommander does not delay an idle stream to wait for a larger batch. A single isolated append is sent immediately as a batch of one.

| Property | Default | Description |
| --- | ---: | --- |
| `GrpcEnableAppendLogsCoalescing` | `false` | Enables per-stream append-log coalescing for gRPC transport. |
| `GrpcAppendLogsMaxCoalesceBatch` | `256` | Maximum append-log items included in one coalesced gRPC batch frame. This is an item count. `MaxOutboundBatchBytes` sets the byte limit. |
| `MaxOutboundBatchBytes` | `4 MiB` | Maximum log-payload bytes in one frame, including a coalesced frame. Values at or below `0` remove the byte limit. |
| `GrpcMaxMessageBytes` | `16 MiB` | Maximum gRPC message size. The sender's `MaxOutboundBatchBytes` must stay below the receiver's limit. |

Enable this for write-heavy clusters where per-peer gRPC stream writes or HTTP/2 frame overhead show up in profiling. `MaxOutboundBatchBytes` limits the size of a coalesced batch. The batch then fits under the receiver's maximum message size. For large log entries, tune `MaxOutboundBatchBytes`. `GrpcAppendLogsMaxCoalesceBatch` is an item count, and it doesn't control the size.
