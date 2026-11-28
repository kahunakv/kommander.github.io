# Deterministic Testing

Use the deterministic simulation tests when a consensus bug depends on timing and you cannot reproduce it on purpose. A normal multi-process test finds such a bug only by chance. The simulation tests make the failure repeatable: a failing run leaves a plan file, and you can replay that plan, measure how often it fails, and shrink it to a small schedule.

The simulation tests are often called DST in the test tree. They run real in-process clusters under a seeded driver with virtual time. The simulation tests help you in five ways.

- Check Raft invariants while nodes crash and restart, and while messages are lost.
- Reproduce timing problems, for example leadership churn or delayed I/O. Network partitions are reproducible too.
- Check pre-vote behavior under isolation.
- Catch non-contiguous delivery bugs.
- Keep failing plans as regression tests and replay them later.

This page is for contributors and for people who check a Kommander change or a bug report. The toolchain is for tests only. None of it is a production API. For the build commands and the other test areas, see [Testing](testing.md).

## Simulation Runtime

The source tree includes a deterministic simulation runtime with these ten features.

- seeded randomness
- replay logs
- virtual time
- reproducible failure scenarios
- promoted regression plans
- compaction and snapshot-rescue scenario sweeps
- restart-under-load scenarios
- a validation corpus
- trace shrinking for failing schedules
- client-history checking.

This is useful when a timing-sensitive failure is hard to reproduce in ordinary multi-process tests.

The random scenario runner records enough information to replay the action plan that a failing seed produced. Replaying the plan is more useful than replaying only the seed: the seed controls the generator, while the plan preserves the actions that were drawn in the failing run. The trace shrinker then reduces the event history to a smaller schedule that reproduces the problem. This makes consensus bugs easier to diagnose.

```mermaid
flowchart LR
    S(["Seed"]) --> R["DSTRandom run"]
    R -- "check fails" --> P[("plan.txt in dst-artifacts")]
    P --> RP["Replay the plan, measure the rate"]
    P --> SH["Shrink to a smaller schedule"]
    P -- promote --> PR[("regressions corpus")]
    PR --> E["EveryPromotedPlan_StillHoldsEveryCheck"]
```

Diagnostic partition views used by the simulation and invariant tooling include `RaftPartitionView.Peers` when the local node is leader. Each `RaftPeerReplicationView` shows the peer endpoint and whether the peer is a voter. It also shows the known committed frontier and the start commit index. Its last field is the last `RaftPeerBackfillDecision`. That decision records why the leader did or did not send catch-up work in the latest heartbeat round, which is useful when a replay stalls on follower repair.

## Test Categories

The simulation suite uses three categories.

| Category | When To Use It |
| --- | --- |
| `DSTSmoke` | Fast checks intended for pull requests and local sanity checks. |
| `DSTRandom` | The seed corpus and random search. Snapshot-rescue sweeps and promoted regression plans are in this category too. Use it for a nightly run or a focused investigation. |
| `DSTProbe` | Manual probes for shrinking one plan or capturing trace lines from one plan. Skips unless the required environment variables are set. |

`DSTRandom` is not a cheap pass/fail substitute for unit tests. A failure is usually a lead with a plan artifact and a reproduction rate. You then investigate the cluster state.

A nightly job does the random DST search. It looks for rare consensus and recovery issues, including timing issues. The job is intentionally heavier than pull-request checks: it spends more time exploring seeds and snapshot/compaction paths, then leaves plan artifacts when it finds something worth replaying.

## Plans And Regression Corpus

A failing random run writes plan artifacts under `dst-artifacts`. The important file is the `*.plan.txt` file. It records four items.

- the seed
- the random scenario bounds
- the ordered actions
- the settings needed to replay those actions.

Promoted plans live under `Kommander.Tests/Simulation/Scenarios/Random/regressions/`. `EveryPromotedPlan_StillHoldsEveryCheck` loads that corpus and fails if the corpus is empty. This means that a broken copy rule or a wrong corpus directory can't silently turn the regression set green.

These environment variables configure the random DST tests.

| Variable | Use |
| --- | --- |
| `KOMMANDER_DST_REPLAY_DIR` | Directory containing plan artifacts to replay. |
| `KOMMANDER_DST_REPLAY_REPEATS` | Number of times to replay each promoted plan. |
| `KOMMANDER_DST_SEED_BASE` | First generated seed for random sweeps. |
| `KOMMANDER_DST_SEED_COUNT` | Number of generated seeds beside the fixed corpus. |
| `KOMMANDER_DST_COMPACTION_SWEEP` | Enables the frequent-compaction sweep. |
| `KOMMANDER_DST_BUDGET` | Enables simulation budget checks such as the `ci` budget. |

Look at the replay rate. The fact that a run failed is only part of the finding. A plan that fails once in ten replays and a plan that fails ten times in ten are different findings.

## Shrinking And Trace Probes

The shrinker answers which actions in a failing plan are needed. It first measures the reproduction rate, derives an attempt count from that rate, and then tries candidate reductions.

These variables configure the shrink probe and the trace probe.

| Variable | Use |
| --- | --- |
| `KOMMANDER_DST_SHRINK_PLAN` | Plan file to shrink or trace. |
| `KOMMANDER_DST_SHRINK_BUDGET` | The maximum number of times that the shrink can run a cluster. |
| `KOMMANDER_DST_SHRINK_ATTEMPTS` | Overrides the derived attempts per candidate. |
| `KOMMANDER_DST_SHRINK_PROBE_RUNS` | The number of times that the original plan is run before shrinking or tracing. |
| `KOMMANDER_DST_TRACE` | Trace substring captured by `AConfiguredPlan_ReportsTheTraceThatExplainsIt`. |

The trace probe is for diagnostics only. It captures and reports matching log lines from the replay that fails. Log text is not part of the correctness contract.

## Fault-Injection Hooks

`IRaft` includes advanced hooks for deterministic crash-window tests. They are marked with `EditorBrowsable(EditorBrowsableState.Never)`. REST and gRPC don't expose them. Discovery and the server routes don't expose them either.

| Hook | What It Models |
| --- | --- |
| `HoldCommittedProposalRepliesForTesting` | A leader that reached quorum durability but paused or died before answering the original caller. |
| `SetSnapshotInstallGateForTesting` | A follower frozen at a specific point during snapshot install. |
| `HoldConsumerAppliesForTesting` | A node that has durable committed entries but has not delivered them to the application consumer yet. |
| `ResumeConsumerAppliesForTesting` | Drains the held consumer entries in log order. |

`InMemoryCommunication` can also model network faults. `PartitionNode` isolates a node from all peers. `BlockLink(from, to)` drops only one direction between two endpoints. Use `BlockLinkBothWays` for a pairwise cut and `HealAll` to clear all delivery filters. Directional blocks are useful when the request and reply paths need to fail independently, such as a successful snapshot install whose acknowledgement is lost.

`HeldProposalReply.Release()` completes the caller with the committed result. `HeldProposalReply.Drop()` abandons the reply so the caller observes the same indeterminate timeout shape as a lost post-quorum response.

A snapshot install gate can run at three phases.

- `BeforeImport`
- `AfterImport`
- `AfterBoundary`

The signal describes the install.

- The snapshot index and the boundary term.
- The snapshot kind and the phase.
- The local max log id and the last applied index.

Held consumer applies keep the applied cursor paused too. That matters because some features use the applied cursor, for example read-index confirmation and backfill diagnostics. Compaction fences use it too. They should not claim application progress that the consumer has not made.

Five timing controls in the runtime help reproducibility.

- `ElectionTimeoutSeed` can make partition election timeouts deterministic
- `TickSource` lets the harness replace the process clock with virtual monotonic time
- `EnableInternalTimers = false` lets the harness trigger timer passes explicitly
- `EnableInternalSchedulingThreads = false` lets the harness drive the scheduling work explicitly
- `WaitForLeaderStableAsync` lets tests wait for a leader that is stable for a minimum duration.

Do not use those runtime-driver switches in production. With internal timers or scheduling threads disabled, Kommander expects an external simulation driver to pump the system.

| Configuration | Default | Use |
| --- | ---: | --- |
| `TickSource` | system monotonic clock | Supplies elapsed-time ticks for elections and heartbeats. Quiescence and backoff windows use these ticks too. |
| `EnableInternalTimers` | `true` | Set to `false` only when a deterministic harness calls the timer trigger methods itself. |
| `EnableInternalSchedulingThreads` | `true` | Set to `false` only when a deterministic harness drives the partition executors and the WAL writes. The harness then also drives the outbound transport dispatch. Requires `EnableSharedExecutorPool = true`. |
| `InvariantChecks` | debug: throw, release: log | Controls built-in consensus invariant checks. In a release build of a chaos test, use `Throw` when you want the first violation to fail immediately. |

The election tests include targeted pre-vote coverage in three places.

- state-machine tests verify that pre-vote is side-effect free until quorum is reached
- transport tests verify the `PreVote` RPC flag survives gRPC serialization
- multi-node tests cover the stale follower rejoin case that pre-vote is meant to stabilize.

## Scenario Coverage

The random scenario generator can combine actions from these categories.

- Client writes.
- Idle steps.
- Leader outages.
- Network faults.
- Storage faults.
- Lifecycle faults.
- Maintenance actions.
- Healing actions.
- Optional transfer faults.

The client-history checker covers both writes and reads. That lets a failing run distinguish a write that didn't happen from a stale read, where a read observed an old value after a later write should have been visible. Some random plans also use ring-shaped network partitions. They judge all of the current leader's log, and the visible prefixes of the followers too.

Several focused simulation suites exercise states that ordinary integration tests rarely reach.

- restart under load
- follower disk pauses
- snapshot rescue and hung snapshot exports
- compaction-floor backfill decisions
- simulated WAL behavior
- virtual-time timers
- client-history checking
- promoted regression-plan replay.

A compaction-heavy run deliberately lowers `CompactEveryOperations`, and it can lower `CompactionLiveReplicaLagBudget`. This lets a small simulated cluster reach below-floor snapshot-rescue states. The snapshot-rescue sweep also uses `TransferFaultWeight` to model a hung application export.

## Budgets And Metrics

Each generated simulation run records seven measurements about itself.

- total steps
- wall time
- invariant-check time
- managed memory
- steps per second
- share of time spent checking invariants
- snapshot export counts for snapshot-rescue sweeps.

`KOMMANDER_DST_BUDGET=ci` turns those into stall detectors. Treat those limits as checks that the run stopped making progress. Don't use them as performance benchmarks. The simulation suite is load-sensitive. When a run is surprisingly slow or fails in an ambiguous way, replay the captured plan. You can also run a control test that leaves out the suspected change.

## Focused Test Areas

[Testing](testing.md) lists the main test slices and their filter commands.

## Useful Commands

```shell
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter Category=DSTSmoke
dotnet test Kommander.Tests/Kommander.Tests.csproj --filter Category=DSTRandom
```

Replay promoted plans from a captured artifact directory.

```shell
KOMMANDER_DST_REPLAY_DIR=/path/to/dst-artifacts KOMMANDER_DST_REPLAY_REPEATS=10 \
  dotnet test Kommander.Tests/Kommander.Tests.csproj \
  --filter "FullyQualifiedName~EveryPromotedPlan_StillHoldsEveryCheck"
```

To shrink one plan, use this command.

```shell
KOMMANDER_DST_SHRINK_PLAN=/path/to/random-seed-N.plan.txt \
KOMMANDER_DST_SHRINK_BUDGET=700 \
  dotnet test Kommander.Tests/Kommander.Tests.csproj \
  --filter "FullyQualifiedName~AConfiguredPlan_ShrinksToItsCause"
```

Four categories select the slower randomized or manual fault-injection tier.

- `Category=ChaosRandom`
- `Category=Stress`
- `Category=DSTRandom`
- `Category=DSTProbe`

Use them when you want that tier. Leave them out of routine local testing.
