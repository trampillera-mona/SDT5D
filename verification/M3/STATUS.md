# SDT5D M3 — Independent Verification

**Status:** BLOCKED — no Lean build or Comparator execution has been demonstrated.

## Isolation

- Repository: `trampillera-mona/SDT5D`
- Work branch: `feat/sdt5d-math-discovery-lab`
- Base branch: `main`
- Base commit observed when this branch was created: `b2676dbc2ec26812924352cce971291491f433ab`
- Production `trampillera-mona/trampillera`: out of scope; do not modify or deploy.

## Baseline inspection

The GitHub repository root on `main` exposed only `index.html` (371,796 bytes). The following expected paths were not present at the inspected `main` ref:

- `README.md`
- `lean/lean-toolchain`
- `lean/lakefile.toml`
- `lean/README.md`
- `protocol/README.md`
- `challenges/SmoothPoincare.json`
- `SmoothPoincare.json`

The proposed branch name did not exist at inspection time; this isolated branch was then created from the observed `main` commit.

## Verification gate

No independent-verification claim is permitted until all of the following are captured as reproducible evidence:

1. The exact Lean project sources, dependency lock state, and toolchain version are committed.
2. A clean environment installs the pinned Lean toolchain and dependencies.
3. The documented build command completes successfully; preserve complete logs and exit status.
4. The exact Comparator binary/version and invocation are identified.
5. Comparator runs against a committed, content-addressed challenge input and emits real machine-readable results.
6. The output, allowed axioms, imported declarations, assumptions, and failure modes are audited.
7. A second clean run reproduces the same result (or any nondeterminism is documented).

## Previously proposed parameters — not yet verified

- Lean toolchain proposal: `leanprover/lean4:v4.34.1`
- Proposed challenge: `SmoothPoincare.json`
- Proposed allowed axioms: `propext`, `Quot.sound`, `Classical.choice`
- Previously cited protocol commit: `bc496f6f707c0793445cb6fde1e48d4a28fa0805`

These are carried forward as provisional inputs only. Their existence, provenance, compatibility, and correctness have not been established in this repository snapshot. In particular, no Comparator run, Lean build, or independent proof verification is claimed by this document.

## Next blocking task

Recover or author the actual Lean source project, Comparator implementation/version, and challenge file with provenance. Then pin dependencies and implement a clean-room build-and-run workflow before reporting any mathematical conclusion.
