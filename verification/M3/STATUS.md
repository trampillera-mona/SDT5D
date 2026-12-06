# SDT5D M3 — Independent Verification

**Status:** EXECUTION PENDING — source inputs are recovered and pinned; no Lean build, axiom report, or Comparator result has yet been produced.

## Isolation

- Repository: `trampillera-mona/SDT5D`
- Work branch: `feat/sdt5d-math-discovery-lab`
- Base branch: `main`
- Base commit observed when this branch was created: `b2676dbc2ec26812924352cce971291491f433ab`
- Production `trampillera-mona/trampillera`: out of scope; no production files or deployments are part of M3.

## Source recovery

The upstream Lean project was located and inspected at immutable commit:

`openai/math@231fff3d84657fd4e36282e32c099d048bbe6b68`

Recovered project inputs:
- `lean/lean-toolchain`: `leanprover/lean4:v4.34.1`
- `lean/lake-manifest.json`: blob `96a8aea368379c8c445bd622c6b98fde7659f45e`
- Target: `OAI.Geometry.SmoothPoincare.smooth_dimension_four_false`
- Challenge config: `lean/ComparatorChallenges/SmoothPoincare.json`
- Challenge module: `ComparatorChallenges.SmoothPoincare`
- Solution module: `OAI.Geometry.SmoothPoincare`
- Upstream permitted axioms: `propext`, `Quot.sound`, `Classical.choice`
- `enable_nanoda`: `false`

The challenge Lean file intentionally contains a `sorry`; it is the statement-side challenge. The proof-bearing solution is the separate OAI module named in the JSON config.

## Comparator and sandbox compatibility

The legacy Comparator repository was archived after Comparator functionality was merged into Lean core in Lean 4.35.0. The current Comparator documentation recommends `lake comparator` / `lake check` for Lean 4.35.0 and later. The target project remains pinned to Lean 4.34.1, so the newer built-in tool must not be substituted without a separate compatibility decision.

M3 currently tests this explicit legacy candidate:
- Comparator: `leanprover/comparator@d03acab154d269c06e60e4de7e4cc85deebff94b` (toolchain 4.34.0)
- lean4export: `leanprover/lean4export@076e8e57707e813375e8f9da8bf989799ace9680` (toolchain 4.34.0)
- Landrun: `Zouuup/landrun@573aa723afb16bb1da2dbe24fc00df46cd0ad13b` (Go 1.26.0)

**Open compatibility risk:** the target project uses Lean 4.34.1, while the pinned legacy Comparator and exporter are built with Lean 4.34.0. Compatibility has not been established. The workflow will test the pairing; any mismatch is a blocker, not permission to alter the target toolchain.

## Reproduction workflow

Created:
- `verification/M3/SOURCE-LOCK.md`
- `.github/workflows/sdt5d-m3-reproduction.yml`

The workflow checks out the exact upstream, Comparator, and Landrun commits; builds the tool binaries; fetches the locked Mathlib cache; runs the targeted Lean build; captures `#print axioms`; attempts Comparator in the documented `systemd-run --user` sandbox; and uploads raw logs plus SHA-256 hashes.

Workflow source is committed on this branch. **No workflow run has yet been observed**, and no output artifact exists. The workflow has not been observed running. The GitHub integration commits did not produce an Actions run in the run listing. Because this workflow is intentionally kept off the default branch, the reliable trigger is a new user-authored push to this same feature branch that changes a file under `verification/M3/` (for example, a one-line run-request note). Do not merge the workflow into `main` merely to make it dispatchable.

## Verification gate

No independent-verification claim is permitted until all of the following are captured:
1. Clean targeted Lean build with exact toolchain and manifest.
2. Actual build log and exit status.
3. Comparator and exporter build logs with exact source commits.
4. Actual Comparator execution against the pinned JSON challenge.
5. Raw Comparator output and exit status.
6. Actual axiom report for the target theorem.
7. Landrun/systemd sandbox evidence, including runner kernel and any warnings.
8. A second clean run reproducing the result, or documented nondeterminism.
9. Separate mathematical review of the critical imported lemmas and the match between formal proposition and intended theorem.

## Current evidence state

| Check | State |
|---|---|
| Upstream source commit | PINNED |
| Lean toolchain / Lake manifest | PINNED |
| Comparator source / exporter candidate | PINNED; compatibility OPEN |
| Landrun source | PINNED |
| Clean Lean build | NOT_RUN |
| Comparator build | NOT_RUN |
| Comparator execution | NOT_RUN |
| Axiom report | NOT_RUN |
| Independent mathematical review | NOT_ESTABLISHED |

A missing check is `NOT_RUN`, not `FAIL` and never `PASS`.
