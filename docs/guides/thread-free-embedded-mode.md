# Thread-Free Embedded Mode

Kommander can run in hosts that cannot create OS threads. The main target is single-threaded .NET WebAssembly, such as a browser tab or a Node.js-hosted `browser-wasm` app with `WasmEnableThreads` disabled.

In this mode, Kommander uses an async host pump, and it creates no internal worker threads. The pump drives the partition executors and the WAL writes from the ambient scheduler. It also dispatches outbound transport work. In a browser, that scheduler is the browser event loop.

## When To Use It

Use the thread-free build when your application embeds Kommander in a runtime where `Thread.Start` and blocking waits are unavailable or unsafe.

Good fits are browser demos or admin tools that need a local Kommander node, and WebAssembly smoke tests. Single-threaded embedded hosts and deterministic harnesses that want explicit control over scheduling also fit.

For ordinary server-side .NET deployments, use the normal target framework. The normal build has the parts that the browser build leaves out, for example the gRPC transport and the RocksDB and SQLite adapters.

## Target Frameworks

The Kommander package includes two browser target frameworks, `net8.0-browser` and `net10.0-browser`.

Those targets define `KOMMANDER_THREAD_FREE`. A WebAssembly project must target a `-browser` framework to get the thread-free assembly.

```xml
<Project Sdk="Microsoft.NET.Sdk.WebAssembly">
  <PropertyGroup>
    <TargetFramework>net10.0-browser</TargetFramework>
    <RuntimeIdentifier>browser-wasm</RuntimeIdentifier>
    <WasmEnableThreads>false</WasmEnableThreads>
    <JsonSerializerIsReflectionEnabledByDefault>true</JsonSerializerIsReflectionEnabledByDefault>
  </PropertyGroup>
</Project>
```

Use `net10.0-browser`. If a WebAssembly app targets `net10.0`, it selects the normal assembly and can fail when the runtime reaches thread creation or server-transport dependencies.

Also enable reflection-based JSON, unless your host supplies compatible source-generated metadata for the system state that Kommander serializes.

## Scheduling Model

The thread-free build uses three scheduler settings.

| Setting | Thread-free value | Why |
| --- | ---: | --- |
| `EnableInternalSchedulingThreads` | `false` | The build cannot create worker threads. |
| `EnableHostPumpedScheduling` | `true` | The async host pump drives the node. |
| `EnableSharedExecutorPool` | `true` | This is the default in all builds. Dedicated partition threads are not available, and this build requires the shared pool. |

The host pump does repeated non-blocking passes. A pass drains ready partition work and writes pending WAL batches. Then it flushes outbound transport work. When there is no work, it backs off briefly and wakes again when new work arrives.

```mermaid
flowchart TD
    subgraph sched["Ambient scheduler, such as the browser event loop"]
        direction TB
        pass(["Pump pass"]) --> drain["Start drains for ready partition executors"]
        drain --> wal["Write pending WAL batches"]
        wal --> flush["Flush outbound transport work"]
        flush --> moved{"Did any work move?"}
        moved -->|Yes| pass
        moved -->|No| idle["Back off briefly"]
        idle -->|"New work or timeout"| pass
    end
```

Leave `EnableHostPumpedScheduling` enabled unless another driver explicitly pumps the node. If both internal threads and the host pump are disabled, the node can't make progress.

## Available Components

The browser targets include only the parts that need no OS threads and no unsupported native dependencies.

| Area | Browser/thread-free build |
| --- | --- |
| WAL | `InMemoryWAL` |
| Discovery | `StaticDiscovery` and programmatic discovery |
| Client transport | REST client and in-memory transport |
| Server transport | Not included |
| gRPC client | Not included |
| Durable WALs | RocksDB and SQLite adapters are not included |
| Multicast discovery | Not included |
| Certificate-based transport security | Not supported in the browser build |

The browser build doesn't include a server transport. This means that it can't accept inbound peer RPCs. The source tree's WebAssembly smoke test covers a single-node cluster only.

The browser performs TLS itself. Configure `TransportSecurity.NodeAuthenticationMode` as `Disabled` or `SharedSecret`. In the browser build, `RaftConfiguration` validation doesn't allow these certificate-based settings.

- `NodeAuthenticationMode.MutualTls`.
- A client certificate or a client certificate path.
- Pinned server thumbprints.
- `AllowInsecureCertificateValidation`.

## Storage And Durability

Use `InMemoryWAL` in browser hosts. RocksDB and SQLite require native libraries and file-system behavior that the browser target does not include.

Because `InMemoryWAL` is volatile, browser-hosted nodes are best for demos and tests, or for workloads where another system owns the durable state. Do not treat a browser tab with `InMemoryWAL` as crash-durable storage.

## Shutdown

Prefer `LeaveCluster` for shutdown.

```csharp
await raft.LeaveCluster(dispose: true, cancellationToken);
```

`LeaveCluster(dispose: true)` can await outstanding drains. A direct synchronous `Dispose` cannot block in the thread-free build. If a drain cannot finish immediately, `Dispose` logs a warning and continues the disposal.

## Testing

The source tree includes two checks for this mode. The first check is a test filter.

```shell
dotnet test Kommander.Tests/Kommander.Tests.csproj -p:KommanderThreadFree=true \
  --filter "FullyQualifiedName~TestHostPumpedScheduling"
```

The second check is the WebAssembly smoke script.

```shell
scripts/run-wasm-smoke.sh
```

The WebAssembly smoke app builds the browser target. In Node.js, it starts a single-node cluster and commits proposals. Then it leaves the cluster. It catches problems that a normal .NET test may hide, for example thread starts or blocking waits.

## Related Reading

- [Configuration](../reference/configuration.md)
- [Adapters](../reference/adapters.md)
- [Deterministic Testing](../operations/deterministic-testing.md)
