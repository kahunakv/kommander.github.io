# Testing

This page is for contributors. Run the Kommander test suite when you change Kommander itself, when you review a pull request, or when you want to reproduce a bug report against the source. The suite checks Raft safety rules and failure scenarios on real in-process clusters. It also tests the schedulers and the WAL adapters.

You do not need this suite to test your own application. Run your nodes in one process with `InMemoryWAL` and `InMemoryCommunication` instead. For the simulation and chaos tools, read [Deterministic Testing](deterministic-testing.md).

Build Kommander from the source repository.

```shell
dotnet build Kommander.sln
```

Then run the tests.

```shell
dotnet test Kommander.Tests/Kommander.Tests.csproj
```

These commands run focused slices of the suite.

```shell
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~TestSmallDictionary
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter "FullyQualifiedName~TestThreeNodeCluster.TestJoinClusterAndProposeReplicateLogs"
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter "FullyQualifiedName~TestThreeNodeCluster.TestJoinClusterAndMultiReplicateLogs"
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~Kommander.Tests.RaftSafety
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~Kommander.Tests.Scheduler
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~Kommander.Tests.Scheduling
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~Kommander.Tests.Simulation
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter FullyQualifiedName~Kommander.Tests.WAL
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter Category=ChaosSmoke
```

For fast local simulations, use `InMemoryWAL` with `InMemoryCommunication`.

The test suite has seven main areas.

| Namespace | What it covers |
| --- | --- |
| `Kommander.Tests.Simulation` | A deterministic simulation runtime with seeded randomness and virtual time. It also has replay logs and reproducible failure scenarios. |
| `Kommander.Tests.Simulation.Scenarios.Random` | A seeded random scenario generator and a validation corpus. It also has trace shrinking. Each run produces a report, and the seed in that report reproduces the run. |
| `Kommander.Tests.Chaos` | Real in-memory multi-node clusters with a nemesis transport and hash-chain state machines. Invariant checks are continuous. When an invariant fails, the harness builds a failure report. |
| `Kommander.Tests.Scheduler` | Focused tests for partition executors and the fair read and write schedulers. Timer behavior and transport batching have tests too. Other tests cover the system coordinator and replica placement. Partition splits and merges also have tests. |
| `Kommander.Tests.Scheduling` | A separate namespace that the `Scheduler` filter does not match. It tests the consensus paths on the executor, for example the fan-out order and backfill. It also tests candidacy and promotion gates and read-index confirmation. Snapshot install has tests here too. |
| `Kommander.Tests.RaftSafety` | Safety assertions for election safety and commit monotonicity. Other assertions cover stale WAL completions and stale append responses. Log matching and system-partition restore behavior also have assertions. |
| `Kommander.Tests.WAL` | Coverage for RocksDB and SQLite, and for automatic compaction. |

The deterministic simulation harness is useful when you need to reproduce a timing problem, for example leadership churn or delayed I/O. It can also replay a failure with the same random seed. The random scenario path also has a client history checker.

The simulation runtime uses virtual monotonic time, and the test drives the timers and the schedulers externally. These three settings control that behavior.

- `TickSource`
- `EnableInternalTimers`
- `EnableInternalSchedulingThreads`

Keep those settings at their defaults outside simulation tests.

Use the chaos harness when you want a source-level safety check against a real `RaftManager` cluster. It samples partition state on each partition executor. When a test subscriber is attached, it also records commit-quorum acknowledgements. It checks invariants, for example a single leader per term and no divergent applied prefix. Commit monotonicity and quorum discipline are also checked.

Run `Category=ChaosSmoke` for targeted chaos scenarios. The list below gives some of them.

- Snapshot chunks under partitions.
- Deposed-leader snapshot rejection.
- Leadership-transfer loss.
- Symmetric and asymmetric cuts.
- Minority writes.
- Duplicate or reordered transport delivery.

The randomized chaos tier is marked `Category=ChaosRandom` and `Category=Stress`. Treat it as a slower opt-in or nightly suite, and don't make it a default local command.
