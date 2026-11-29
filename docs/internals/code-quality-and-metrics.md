# Code Quality, Metrics & Complexity Ratchets

> This page covers the static analysis, complexity ratchets, and code metric gates governing both
> the **hand-written** code under `src/` and the **emitted** code generated into consumer compilations.

## Why this exists

Before this, the repository measured its public surface ([API Governance](../architecture/api-governance.md)),
its test coverage, and the correctness of its emitted output —
and measured the *maintainability of the code doing the emitting* not at all. `CodeEmitter.cs` grew
to 2,536 source lines with nothing recording the fact. Four separate hand-rolled copies of
`ResolveSchemaField` accumulated across the emitted read paths and all broke together, because
nothing was counting.

Two mechanisms answer that. The **gate** is the `CA1502` / `CA1505` / `CA1506` analyzers against
the thresholds in `CodeMetricsConfig.txt` — a build error, on every pull request ([Complexity Ratchets](complexity-ratchets.md)). The **report** is
`scripts/CodeMetrics.cs`: every namespace, type and member under `src/` with its numbers, derived
from the code on demand and published by CI's `derived` job as the `derived-outputs` artifact, a
step summary, and a base-versus-head diff on every pull request.

> **History.** This layer originally checked the report in under `metrics/` and failed CI on any
> drift from it — the `.api.txt` pattern applied to quality. That was removed: see
> [Why the hand-written numbers are not checked in](#why-the-hand-written-numbers-are-not-checked-in).

## The metrics

All five come from `Microsoft.CodeAnalysis.CodeMetrics.CodeAnalysisMetricData` — the same type the
`CA1502` / `CA1505` / `CA1506` analyzers and Microsoft's own `Metrics.exe` use.

| Key | Metric | What it counts | What it is good for |
|:--|:--|:--|:--|
| `MI` | Maintainability Index | `171 - 5.2·ln(Halstead volume) - 0.23·(cyclomatic complexity) - 16.2·ln(lines of code)`, rescaled to 0-100 | Detecting *change*. See the caveat below. |
| `CC` | Cyclomatic complexity | Independent paths through a method — one per branch, loop, `catch`, `&&`, `??`, pattern arm | The number of cases a reader, and a test suite, has to hold at once |
| `CL` | Class coupling | Distinct named types the entity references | How much of the rest of the system you must understand to change this one |
| `DIT` | Depth of inheritance | Length of the base-type chain | Indirection introduced by hierarchy |
| `SLOC` / `ELOC` | Source / executable lines | Lines in the declaration; lines with executable IL | Size. Not quality, but the thing that makes everything else worse |

### What these numbers do NOT tell you

**The Maintainability Index is a poor absolute judgement of quality.** It is a 1990s regression fit
over Halstead volume — operator and operand *counts* — and it has no idea whether a name is right,
whether an abstraction leaks, or whether a `switch` is a state machine or a typo farm. A long,
perfectly clear method of straight-line `builder.AppendLine(...)` calls scores badly
(`StringDeduplicatorComponent.EmitStringDeduplicator`, MI 28, cyclomatic complexity **2**) and a
dense nest of conditionals can score well. Treat a low MI as a prompt to look, never as a verdict,
and never as a score to optimise. It earns its place here only as a **change detector**.

Cyclomatic complexity is the more honest number of the five, and coupling is the more honest number
still — but none of them measure whether the code is *right*. That is what the conformance, matrix,
fuzz and golden-model suites are for.

## Where the numbers live

`artifacts/metrics/<Project>.metrics.txt` (gitignored), one file per measured project, written by
every run of `scripts/CodeMetrics.cs` and uploaded by CI in the `derived-outputs` artifact (under
`metrics/`):

```
T:Parquet.SourceGenerator.Emitter.CodeEmitter | MI=44 CC=144 CL=26 DIT=1 SLOC=2536 ELOC=1287
M:Parquet.SourceGenerator.Emitter.CodeEmitter.EmitReadAsync(System.Text.StringBuilder, Parquet.SourceGenerator.Models.TargetClassModel) | MI=30 CC=6 CL=11 DIT=- SLOC=194 ELOC=110
```

Prefixes are `A` assembly, `N` namespace, `T` type, `M` method, `P` property, `E` event. Fields are
omitted: every field scores MI 100 / CC 0, so a line per field would be pure rename churn with no
signal.

### A normalised rendering, not the tool's XML

Microsoft's `Metrics.exe` emits XML. This script writes a flat, one-line-per-entity text
rendering instead, for the same reason `*.api.txt` is not a serialized `Compilation`, and so that
two reports — two CI runs, or a local run before and after a refactor — diff cleanly:

- **A line is self-contained and stable.** It carries its own fully-qualified identity, so adding
  or removing an unrelated member never rewrites it. XML nests entities inside their parents, so
  inserting one method reindents and re-diffs its siblings.
- **The diff is what you read.** `CC 6 -> 11` on a named method is the whole point of comparing
  two reports. `<Metric Name="CyclomaticComplexity" Value="11" />` three levels down an element tree
  is not reviewable at a glance.
- **Parameter *names* are excluded** from the identity (types are kept, so overloads stay distinct).
  A parameter rename is not a maintainability change and must not produce a diff.

### Determinism

The same rules as [API Governance](../architecture/api-governance.md):

- Every ordering is `StringComparer.Ordinal`. Never culture-sensitive — this repository has already
  paid for that once.
- The Roslyn that parses the source and computes the metrics is **pinned in the script's
  `#:package` directives**, not taken from the SDK, so the numbers do not move when a developer or
  a runner updates their SDK. Empirically the numbers are also identical across Roslyn 4.12.0 and
  4.14.0.
- `scripts/CodeMetrics.cs` fails rather than reporting if the compilation it measures has any
  error: unresolved references produce degraded `IOperation` trees and therefore fictional metrics.

Verified by regenerating twice (byte-identical) and once under `LC_ALL=tr_TR.UTF-8`
(byte-identical).

### Why not `Microsoft.CodeAnalysis.Metrics`

Because it cannot run here. That package's entry point is `Metrics/Metrics.exe`, a .NET Framework,
Windows-only executable — `PE32 executable (console) ... for MS Windows`, with an `.exe.config`
beside it. Invoking its `/t:Metrics` MSBuild target on this repository's `ubuntu-latest` runner, or
on a macOS or Linux developer machine, fails with `cannot execute binary file` (exit 126). This is
still true of the latest release (5.6.0).

`Microsoft.CodeAnalysis.AnalyzerUtilities` ships the *same computation* as a `netstandard2.0`
library. `scripts/CodeMetrics.cs` is therefore that tool, cross-platform, with a diff-friendly
renderer in place of XML.

"But cannot run on the current runner" is not "cannot be in CI": #254 added a nightly
`windows-latest` job that runs `Metrics.exe` itself and cross-checks it, type by type, against
what `scripts/CodeMetrics.cs` reports for the same commit. The division of labour: **the
cross-platform computation is the per-PR report** (fast feedback, same OS as the rest of CI),
**Microsoft's binary is the oracle**
("is our ruler accurate?" is a nightly question, tracked via `scripts/MetricsOracleCompare.cs`).

## Generating

```bash
dotnet run scripts/CodeMetrics.cs                       # writes artifacts/metrics/*.metrics.txt
dotnet run scripts/CodeMetrics.cs -- --summary out.md   # plus the Markdown summary CI shows
dotnet run scripts/CodeMetrics.cs -- --out <dir>        # somewhere else
```

The same run also measures the published golden models for emitted code metrics (`--src-only` skips that) and validates
`CodeMetricsConfig.txt`; an invalid config and emitted code that does not compile are the parts
that can fail. On a pull request CI already compares against the merge base — the "Hand-written
code metrics (src/)" section of the derived-output comment. To compare against any other commit,
run `dotnet run scripts/DerivedOutputs.cs -- --repo <worktree> --out <dir>` there too and `diff`
the two directories, or download the `derived-outputs` artifact from two CI runs.

> The file-based `dotnet run scripts/*.cs` apps need the .NET 10 SDK. If your `PATH` SDK is older,
> run them under `~/.dotnet/dotnet`.

## Why the hand-written numbers are not checked in

Until this change, `metrics/*.metrics.txt` and `metrics/duplication.txt` were checked in and CI
failed on any drift — CC, CL, DIT, SLOC and ELOC exact, MI within ±2. In practice:

- **The files were a pure function of `src/`.** Regenerating them from the tree reproduced the
  committed copies line for line, so they recorded nothing the code did not already say.
- **Every change to `src/` tripped the gate.** Touching a method moves its `SLOC`, so nearly every
  pull request needed a refresh commit (or the since-retired `/update-golden` comment), and the
  thousand-line churn that came with it buried the few lines worth reading.
- **The gate was on change, never on level.** It could not reject anything; the answer to a red
  build was always "refresh and commit". The analyzers are what reject code.

So the numbers are now derived when they are wanted: every CI run publishes them in the
`derived-outputs` artifact and a step summary, every pull request shows how they moved against its
merge base, and anyone can regenerate them locally. The **generated**-code baselines
at first stayed checked in beside the golden files; they followed once the golden files themselves stopped being checked in.

## Related

- [API Governance & Change Contract](../architecture/api-governance.md) — The signature-level gating philosophy, baseline derivation, and change ledger.
- [Complexity Ratchets](complexity-ratchets.md) — The CA1502, CA1505 and CA1506 gates on `src/`, their thresholds and the ratchet policy.
- [CI Gate Matrix](ci-gate-matrix.md) — How code metrics and analyzers are wired into CI check suites.
- [Testing Strategy](../architecture/testing-strategy.md) — The comprehensive testing pyramid and behavioral validation.
