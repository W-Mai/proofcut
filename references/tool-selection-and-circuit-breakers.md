# Tool Selection & Solver Circuit Breakers

Use this reference to pick one default tool stack per verification tier and to handle solver timeouts, `unknown` results, and non-functional blind spots without wasting retries.

## Verification Technique Trade-offs (One Default per Tier)

Pick the lightest technique that genuinely covers the risk:

- **Model Checking** (`TLA+/TLC`, `Alloy`, `Stateright`, `P`): Best for concurrency, distributed consensus, lock ordering, and state-machine protocols. Fully automatic with step-by-step counterexample traces. Watch out for state-space explosion.
- **Bounded Model Checking (BMC)** (`Kani` for Rust, `CBMC`/`ESBMC` for C/C++, `Halmos` for EVM): Best for proving absence of panics, UB, overflows, and memory errors up to an explicit unwind/input bound. High automation; silent outside the bound.
- **Abstract Interpretation** (`Astree`, `Frama-C Eva`, `Polyspace`): Best for sound, zero-false-negative absence-of-runtime-errors (AoRTE) analysis on large embedded C codebases. Fast and scalable; may produce conservative false alarms requiring annotations.
- **SMT-Based Deductive Verification** (`Verus` for Rust, `Dafny`, `Frama-C WP`, `SPARK/Ada`, `Certora Prover`): Best for unbounded functional correctness (`requires`/`ensures`, invariants, termination, simple resource bounds) directly on implementation code. Strong automation on linear arithmetic/bitvectors; brittle on nonlinear math and heavy induction.
- **Interactive Theorem Provers** (`Lean 4`, `Rocq`, `Isabelle`, `F*`, `EasyCrypt`): Best for compilers, OS kernels, cryptography, complex inductive mathematics, or verified soundness of tools themselves. Small trusted kernel and strongest guarantees; highest proof cost.

## Quick Stack Defaults by Language

- **Rust (safe & `no_std`)**: Default to `Verus` for unbounded kernel contracts + `Kani` for bounded `unsafe`/panic/overflow checks + `Miri` for UB checks. Use `Stateright` for distributed state machines. Bridge to `Lean 4` (via `Charon`+`Aeneas`) only when deep math or crypto justifies interactive proofs.
- **Legacy Embedded C**: Default to `CBMC` (targeted pure modules) + `Frama-C` (`Eva` for AoRTE, `WP` for contracts) + `ASan`/`UBSan`/`TSan` + fuzzing. Do not rewrite legacy C into Rust solely to run a verifier.
- **Ada / Ultra-High-Assurance Flight/Rail**: Default to `SPARK/Ada`.
- **Smart Contracts (Solidity / Solana)**: Default to `Certora Prover` + `Foundry` invariant fuzzing (and `Halmos` for targeted symbolic checks).
- **Algorithms / Green-Field Spec Prototyping**: Default to `Dafny` (fastest teaching/prototyping) or `TLA+` (design-level concurrency before coding).
- **Cryptography / Constant-Time**: Default to `F*`/`HACL*` or `Jasmin`+`EasyCrypt`.

## Solver Circuit-Breaker Ladder

SMT solvers (Z3, cvc5) are incomplete for nonlinear arithmetic, quantifiers, and deep induction. When a proof obligation returns `unknown`, times out, or fails 2-3 consecutive AI attempts:

1. **Isolate & localize**: Check which exact assertion or postcondition timed out. Never re-run the entire module blindly.
2. **Simplify the math**:
   - Extract repeated sub-expressions into helper `spec` functions or local ghost bindings.
   - Replace complex quantified formulas (`forall`/`exists`) with explicit inductive helper lemmas or point-wise assertions.
   - Add explicit `assert(...) by (...)` blocks to feed the solver intermediate stepping stones.
   - Avoid mixing bitvectors (`u64` bitwise ops) and nonlinear integer arithmetic (`x * y`, `x / y`, `n log n`) in the same query; isolate bitvector facts into a small dedicated lemma.
3. **Fuel / trigger tuning**: Check for quantifier matching loops or excessive unfolding fuel. Limit solver visibility with opaque helpers (`#[verifier::opaque]` / `reveal`).
4. **Structured downgrade (after 3 stalled rounds)**:
   - Stop burning retries.
   - Keep the **safety core** proved deductively (bounds, no overflow, invariant preservation, state validity).
   - Downgrade the stuck **nonlinear/complexity/refinement sub-property** to:
     - Bounded verification (`Kani` / `CBMC`) with a clearly documented bound `N`, or
     - Property-based testing / fuzzing with randomized adversarial generators.
   - Record the residual gap explicitly in a `// VERIFICATION GAP:` comment so humans know exactly what is proved vs. tested.

## Non-Functional Blind Spots (Always Pair With Empirical Gates)

Formal functional verification does NOT automatically catch:
- **Microarchitecture & real-time latency**: Cache misses, PSRAM vs. SRAM bandwidth, branch prediction, DMA bus contention, ISR jitter. Pair with on-target profiling, cycle counters, or dedicated WCET analyzers (e.g., AbsInt aiT).
- **Stack & heap physical exhaustion**: Unless verified with a dedicated static stack-depth analyzer or allocator bound, recursive/deep call chains can still overflow target stacks.
- **Timing & power side channels**: Requires specialized constant-time checkers/disciplines (Jasmin, ct-verif, dudect) rather than ordinary Hoare contracts.
- **Compiler, kernel & runtime bugs**: The compiler (e.g., LLVM/rustc), proof kernel, and runtime sit in the TCB unless using a formally verified compiler/backend (e.g., CompCert, CakeML, or specialized verified backends).
- **Spec-to-intent mismatch**: Always retain a human review gate, integration tests, and fuzzing against the real compiled binary.
