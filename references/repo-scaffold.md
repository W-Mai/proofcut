# Repository Scaffold, Spec Locking & CI Gates

Use this reference when setting up a new project or organizing formal verification files inside an existing repository.

## Why Everything Lives Under `proofs/` (Not Top-Level `specs/`)

Avoid a top-level `specs/` directory. On most engineering teams, `specs/` already implies SDD (Spec-Driven Development), product PRDs, RFCs, or OpenAPI documents. Keeping formal verification artifacts under one dedicated `proofs/` root:

- Signals immediately that this zone is for **machine-checked contracts and proofs**, not prose feature specs.
- Enables a single `CODEOWNERS` rule and CI hash check to lock frozen contracts against accidental or AI-driven edits during implementation PRs.
- Keeps production builds, packaging, and `no_std` targets cleanly separated from verification harnesses.

## Canonical `proofcut` Repository Scaffold

```text
repo/
├── src/
│   ├── kernel/              # ~10% verifiable pure core (no UI, IO, or unrestricted unsafe)
│   └── shell/               # ~90% trusted shell (drivers, UI, sockets, glue, normal tests)
└── proofs/
    ├── contracts/           # FROZEN Zone (read-only during implementation PRs)
    │   ├── ASSUMPTIONS.md   # Explicit TCB, hardware/FFI assumptions, and residual risks
    │   └── <module>.md      # Canonical contracts: invariants, requires/ensures, cost bounds
    ├── models/              # Design-level models before coding (TLA+, Alloy, Stateright, P)
    ├── harnesses/           # Tool-specific proof harnesses & drivers
    │   ├── verus/           # Rust Verus proof modules / ghost helpers
    │   ├── kani/            # Rust Kani bounded harnesses (unwind bounds documented)
    │   ├── cbmc/            # C/C++ CBMC harnesses
    │   ├── frama-c/         # Frama-C Eva/WP annotations & scripts
    │   ├── lean/            # Lean 4 / Aeneas refinement proofs
    │   └── certora/         # Smart contract CVL specs & configs
    └── verification.lock    # Frozen contract SHA-256 hashes, tool versions, 4-state verdict
```

Adapt `src/kernel/` and `src/shell/` to your language's native module layout (for example, `crates/core-kernel/`, `internal/kernel/`, `contracts/core/`, or `firmware/algo/`). Keep the `proofs/` roof uniform across languages.

## Placement Rules for Inline-Contract Tools

Some languages and verifiers (Verus, SPARK/Ada, Frama-C ACSL, Dafny, Move Prover) attach contracts directly inside or beside implementation files rather than in external harnesses:

- **Canonical source of truth**: Still record the frozen contract and `ASSUMPTIONS.md` inside `proofs/contracts/` (or lock the annotated `.mli` / `.ads` / spec-only header file via `CODEOWNERS`).
- **Proof-free release builds**: Ensure verification macros/annotations are erased or compiled out in release artifacts (e.g., `#[cfg(verus_keep_ghost)]` / Verus erasure, `#[cfg(kani)]` behind harness modules).
- **Separate contract edits from implementation edits**: Require two distinct PRs whenever a frozen contract legitimately changes: (1) Contract Change PR (reviewed and approved by humans, updates `verification.lock`), then (2) Implementation PR (only touches `src/` and `proofs/harnesses/`).

## Pre-Run Spec Lock & Escape-Hatch CI Gate

Inspired by modern formal verification release gates (e.g., QED_LEAF / Certora Lusterna patterns), lock and verify the contract **before** trusting any checker run on candidate code:

1. **Pre-run contract hash lock**: In CI, compute SHA-256 hashes of `proofs/contracts/**` and any locked spec headers, and verify they match `proofs/verification.lock`. Fail the implementation PR if a frozen contract changed silently.
2. **Escape-hatch scan**: Grep `proofs/` and `src/kernel/` for unapproved bypasses and fail CI unless explicitly whitelisted in `ASSUMPTIONS.md`:
   - Rust/Verus: `assume(`, `admit(`, `external_body`, `exec_allows_no_decreases_clause`, undocumented `unsafe`
   - Lean 4 / Rocq: `sorry`, `sorryAx`, `axiom`, `admit` (run `#print axioms` per target theorem)
   - C/Frama-C/CBMC: `__CPROVER_assume`, `//@ admit`, unchecked cast bypasses
   - Solidity/Certora: `satisfy` confused with `assert`, unguarded `havoc` / `envfree`
3. **4-State Verdict Reporting**: Never report verification results as a binary pass/fail. Record every obligation in `proofs/verification.lock` (or CI summary) with one of four honest states:
   - **Proven**: Checker verified the obligation with no unapproved axioms or escapes (state the exact bound if bounded, e.g., Kani unwind `N`).
   - **Refuted**: Checker produced a concrete counterexample trace (save it as a regression test!).
   - **Unprovable**: Spec or model lacks necessary assumptions/bounds, or solver hit an explicit circuit breaker and downgraded to empirical/bounded testing.
   - **Open**: Drafted and pending verification or review.
