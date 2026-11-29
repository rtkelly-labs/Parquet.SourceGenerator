# Complexity Ratchets

> The analyzer rules that gate complexity, maintainability and coupling in hand-written `src/` code,
> where their thresholds came from, and the policy for changing them. The metrics themselves and
> where their numbers live are in [Code Quality, Metrics & Complexity Ratchets](code-quality-and-metrics.md).

## The rules

`CA1502` (cyclomatic complexity), `CA1505` (maintainability index) and `CA1506` (class coupling)
are enabled for `[src/**.cs]` in `.editorconfig` at `warning`, which CI's `-warnaserror` promotes
to an error — the same mechanism every other analyzer rule in this repository uses, and the reason
`Directory.Build.props` deliberately does not set `TreatWarningsAsErrors` for local builds.

They are **scoped to `src/` on purpose.** A table-driven test with forty cases is not a
maintainability problem, and gating it would teach everyone to reach for a suppression.

Thresholds live in `CodeMetricsConfig.txt` at the repository root, which is an `AdditionalFiles`
entry on each `src/` project — that file is the only place these three rules read configuration
from. `.editorconfig` sets severity; it cannot set thresholds.

> **A trap worth knowing about.** A single unrecognised entry in `CodeMetricsConfig.txt` — writing
> `CA1506(NamedType)` where the parser wants `CA1506(Type)`, say — makes all three rules stop
> reporting **entirely and silently**. No `CA1509` diagnostic is emitted, the build goes green, and
> the gate is gone. Verified empirically against the analyzers shipped with the .NET 9 SDK. The
> accepted symbol kinds are `Assembly`, `Namespace`, `Type`, `Method`, `Field`, `Property`,
> `Event`. `scripts/CodeMetrics.cs` validates the file before doing anything else, so the gate the
> build depends on is itself checked by the gate CI depends on.

### Where the thresholds came from, honestly

The guidance this repository draws on is Mark Seemann's
([*Code That Fits in Your Head*](https://www.oreilly.com/library/view/code-that-fits/9780137464302/),
Addison-Wesley 2021, and blog.ploeh.dk):

- **Cyclomatic complexity ≤ 7 per method.** The argument is not numerological: it is Miller's
  "magic number seven, plus or minus two" — the limit of human short-term memory. A method with
  more branches than a reader can hold in their head cannot be reasoned about reliably, only
  guessed at. ([Put Cyclomatic Complexity to Good Use](https://blog.ploeh.dk/2019/12/09/put-cyclomatic-complexity-to-good-use/))
- **"It's not the specific threshold value that improves your code; paying attention does."**
  ([Curb code rot with thresholds](https://blog.ploeh.dk/2020/04/13/curb-code-rot-with-thresholds/))
  The value of a gate is that it forces a conversation at the moment of violation. It is not a
  claim that the number is optimal, and this page makes no such claim.
- The **80/24 rule** — methods no longer than 24 lines, lines no wider than 80 characters — is the
  same chunking idea applied to size. It is noted here as context; it is **not** implemented as a
  gate in this work, and `max_line_length` in `.editorconfig` is 100.

Now the uncomfortable part, stated rather than buried:

**These thresholds are deliberately weaker than the guidance they cite.** Seemann's position is
the opposite of grandfathering — "once you've responded to the situation, find a way to bring the
offending code back in line". The calibrated values below are a *pragmatic starting point* chosen
so that `main` builds clean on day one and the gate can exist at all; they are not the recommended
values, and they should not be quoted as if they were.

| Rule | Threshold | Current worst case | Distance from the cited guidance |
|:--|--:|:--|:--|
| `CA1502` cyclomatic complexity (method) | 25 | **25** — `ArrowMappingComponent.TryMap` | 25 is 3.6× the recommended 7. No method exceeds the threshold at all. |
| `CA1505` maintainability index | 10 | **27** — `SortedRowGroupPruningComponent.EmitPruningHelpers` | Live, not vacuous, and nowhere near the floor. |
| `CA1506` class coupling (type) | 95 | **66** — `TargetParser` | Considerable headroom; the weakest of the three. |
| `CA1506` class coupling (method) | 40 | **32** — `TargetParser.BuildCompoundModel` | Eight points of headroom. |

When this page was written, the picture was different: `TargetParser.CollectMembers` measured
cyclomatic complexity **105** in 463 lines with 11 parameters, `GetTargetModelCore` measured 38,
and both sat under name-by-name `[SuppressMessage]` attributes — a list of exactly two entries,
which was the ratchet made countable. **#263 deleted both entries** by decomposing the two methods
into the context/sink pipeline now in `TargetParser.cs` (a `MemberScope` + `MemberSink` replacing
the eleven parameters; one small method per attribute family, rule, and model shape). The
decomposition was proved behaviour-preserving by byte-identical golden files across five models
and two backends, and the numbers above are its measurement. `CA1502` stays at 25 rather than
ratcheting down because the new repository worst is exactly 25 — the pre-existing
`ArrowMappingComponent.TryMap`, not anything #263 wrote; the next ratchet step belongs with a
refactor of that method, not with a number tuned to pass.

> A small irony worth keeping in mind: adding a `[SuppressMessage]` attribute *raises* the
> measured class coupling of the method it sits on by one, because `SuppressMessageAttribute` is
> a referenced named type. It moved `GetTargetModelCore` from 39 to 40 while the exemption was
> live. Suppressions now count zero.

### The ratchet policy

1. **Thresholds only ever come down.** They are never raised to accommodate new code. A violation
   is a conversation about the code, not about the number.
2. **Suppressions only ever come off.** A new `[SuppressMessage]` for a metrics rule is not a
   remedy; it is a request to change this policy, and belongs in review as one.
3. **The target is cyclomatic complexity ≤ 7.** `CA1502` comes down from 25 towards it as the
   `TargetParser` and `CodeEmitter` refactors land, in steps that keep `main` green.
4. **Raising a number requires a written reason here**, in this file, next to the number.
