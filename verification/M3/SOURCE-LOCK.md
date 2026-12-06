# M3 — Immutable Source and Toolchain Lock

**Status:** source inputs recovered and pinned; compatibility between the legacy Comparator toolchain and the target Lean patch release remains to be tested. No build or Comparator result is claimed by this document.

## Target project

- Repository: https://github.com/openai/math
- Commit: `231fff3d84657fd4e36282e32c099d048bbe6b68`
- Project root: `lean/`
- Lean toolchain file: `lean/lean-toolchain`
- Toolchain: `leanprover/lean4:v4.34.1`
- Lake manifest: `lean/lake-manifest.json`
- Manifest blob at pinned commit: `96a8aea368379c8c445bd622c6b98fde7659f45e`
- Target module: `OAI.Geometry.SmoothPoincare`
- Target declaration: `OAI.Geometry.SmoothPoincare.smooth_dimension_four_false`
- Challenge config: `lean/ComparatorChallenges/SmoothPoincare.json`
- Challenge module: `ComparatorChallenges.SmoothPoincare`
- Solution module: `OAI.Geometry.SmoothPoincare`
- Permitted axioms in upstream challenge config: `propext`, `Quot.sound`, `Classical.choice`
- `enable_nanoda`: `false`

## Comparator toolchain candidate

The target project pins Lean 4.34.1. The legacy Comparator repository was archived after its functionality was merged into Lean core in Lean 4.35.0. The current Comparator README explicitly recommends the built-in `lake comparator` / `lake check` for Lean 4.35.0 and later. That newer path must not be silently substituted for this Lean 4.34.1 target.

Candidate legacy Comparator source lock:

- Repository: https://github.com/leanprover/comparator
- Commit: `d03acab154d269c06e60e4de7e4cc85deebff94b`
- Its `lean-toolchain`: `leanprover/lean4:v4.34.0`
- Its `lake-manifest.json` pins `lean4export` to `076e8e57707e813375e8f9da8bf989799ace9680`
- That `lean4export` commit also declares Lean 4.34.0.

**Compatibility risk:** the target is Lean 4.34.1 while the pinned legacy Comparator and exporter are Lean 4.34.0. This patch-version pairing is a candidate for an empirical compatibility test, not an established compatible toolchain. If the test fails, do not change the target's Lean version to make the tool pass. Investigate a compatible exporter/Comparator build and preserve the mismatch as a blocker until resolved.

## Sandbox tool lock

- Repository: https://github.com/Zouuup/landrun
- Commit: `573aa723afb16bb1da2dbe24fc00df46cd0ad13b`
- Go version declared by its `go.mod`: `1.26.0`

The Comparator documentation describes Landrun as a required sandbox and documents an outer `systemd-run --user` wrapper to mitigate a Landrun sandbox vulnerability. The reproducibility workflow therefore attempts that documented wrapper. A missing user systemd manager, unsupported Landlock kernel, or sandbox failure is a blocked Comparator run, not a pass.

## Execution commands to be tested

From `openai/math/lean` at the pinned target commit:

```sh
lake exe cache get
lake build OAI.Geometry.SmoothPoincare
lake env comparator ComparatorChallenges/SmoothPoincare.json
```

The final command is only a shorthand from the upstream Comparator README. SDT5D's workflow supplies the separately built, pinned Comparator, Landrun, and lean4export paths and wraps execution with the documented systemd sandbox guard.

## Evidence boundary

This file records immutable source identities and a candidate toolchain pairing only. It does not establish:
- that the upstream project builds in a clean environment;
- that the 4.34.0 Comparator/exporter pair works with Lean 4.34.1;
- that Landrun is enforceable on every runner kernel;
- that Comparator accepts the target theorem;
- that the formal proof is mathematically correct.

All such outcomes must come from retained execution logs and machine-readable outputs.
