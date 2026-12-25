---
name: proofcut
description: Why prove the whole repo when only 10% matters? Progressive, heuristic spec-first formal verification skill that slices specs, isolates verifiable kernels, enforces a mandatory spec-freeze & anti-gaming audit gate, and guides AI agents across industry standards (DO-178C, ISO 26262, EN 50716, IEC 62304, IEC 61508, Common Criteria EAL, DeFi/crypto), 15+ languages, and architectural layers (Kernel vs Library vs Distributed vs App). Use whenever starting a new feature/module/project, designing critical algorithms, refactoring core invariants, or working with requires/ensures, invariants, decreases, Big-O/resource budgets, TLA+, Verus, Kani, CBMC, Frama-C, Dafny, Lean, or Certora.
---
# proofcut

> **No vibe coding. No vibe proving. Proof isn't a blanket. It's a scalpel.**
> Why prove the whole repo when only 10% matters?

A progressive, heuristic, spec-first engineering workflow that guides both human and AI through scoping, slicing, formally specifying, red-teaming, and verifying software before locking in implementation code.

## Core Philosophy

1. **Refuse whole-repo proving (Anti-Blanket Guard)**: If the user asks to "formally verify the entire repo/app", push back immediately. Explicitly list the ~90% of code NOT worth proving first (UI, logging, volatile IO, glue code) and propose a crisp ~10% verified kernel before writing any spec.
2. **Prove the 10% that matters**: Match formal rigor to the real consequence of failure and architectural layer.
3. **Specify before coding, freeze before proving**: Machine-checked proofs only guarantee that code matches the spec. Never let an AI simultaneously invent weak specs and write passing code.
4. **Heuristic elicitation over robotic checklists**: Think like a skeptical formal methods architect. Probe edge cases, failure modes, state transitions, and hidden assumptions iteratively rather than dumping boilerplate annotations.
5. **Hard circuit breakers**: SMT timeouts, nonlinear arithmetic, and state-space explosions are modeling signals, not reasons to burn infinite retries.

## When to Use

- Starting a new project, library, protocol, or critical module and wanting correctness-by-construction.
- Designing core algorithms, parsers, schedulers, state machines, allocators, or cryptographic/financial logic.
- Scoping formal verification effort under an industry standard (DO-178C/DO-333, ISO 26262, EN 50716, IEC 62304, IEC 61508, Common Criteria EAL, DeFi audits).
- Reviewing or hardening AI-generated contracts (`requires`/`ensures`, invariants, loop bounds, termination, resource costs) against spec gaming.

## Workflow: 5 Progressive Cuts

Advance through these phases in order. Do not skip Phase 4 (Spec Freeze Gate) when generating code with an AI loop.

### Phase 1: Domain & Rigor Triage (Heuristic Scoping)

Ask or infer four anchor facts before choosing any tool:

1. **Failure consequence**: What breaks if this is wrong? (Financial loss, physical safety, data corruption, DoS/complexity blowup, or minor UI glitch?)
2. **Industry / compliance context**: Does a certification standard apply (e.g., DO-178C/DO-333, ISO 26262, EN 50716, IEC 62304, IEC 61508, Common Criteria EAL1-EAL7)? If yes, read `references/industry-standards.md` to align rigor, artifacts, and coding subsets.
3. **Language & architectural layer**: Identify both the implementation language(s) (C, C++, Rust, Zig, Ada/SPARK, Go, TypeScript, Python, Java/Kotlin/C#, Swift, Solidity/Move, RTL) and the layer (Kernel/Driver vs. Library/Engine vs. Distributed/On-chain vs. Application/UI). Read `references/language-and-layer-matrix.md` to match the contract style to that exact language and layer (never force kernel-level proofs onto UI glue, or rely on app unit tests inside a kernel).
4. **Assurance tier**: Assign a target level (Tier 0 to Tier 4):

- **Tier 0 (Out of scope)**: UI styling, logging, volatile glue code. Use standard tests and review.
- **Tier 1 (Contract & fuzzing)**: Property-based tests, runtime assertions, sanitizers (ASan/UBSan/Miri), fuzzing.
- **Tier 2 (Bounded / sound static)**: Kani, CBMC, Astree, Frama-C Eva, abstract interpretation, static analysis. Proves absence of runtime errors/UB within bounds.
- **Tier 3 (Deductive SMT contracts)**: Verus, Dafny, Frama-C WP, SPARK/Ada, Certora Prover, Boogie. Proves functional `requires`/`ensures`, invariants, termination, and optionally instruction/gas bounds.
- **Tier 4 (Model checking & full theorem proving)**: TLA+/Alloy/Stateright for concurrency/consensus; Lean 4, Rocq, Isabelle, F*, EasyCrypt/Jasmin for kernels, compilers, cryptography, or unbounded mathematical correctness.

Present the chosen tier, rationale, and recommended tool stack from `references/tool-selection-and-circuit-breakers.md` briefly before writing specs.

### Phase 2: Architecture & Boundary Cut

Decompose the system into two explicit zones to keep proof effort bounded:

- **Verified Kernel (~10%)**: Pure functions, state-transition logic, index/slice arithmetic, framing/protocol parsers, accounting/authorization rules, resource allocators, layout engines, and loop-bounded algorithms.
- **Trusted / Unverified Shell (~90%)**: Hardware registers, DMA/ISR timing, OS syscalls, GPU/display drivers, FFI boundaries, network sockets, and third-party crates.

Define the **TCB (Trusted Computing Base)** explicitly: list the compiler, solver, runtime, FFI contracts, and hardware assumptions that are trusted rather than proved. Remind the user of known TCB boundaries (for example, LLVM/rustc codegen, heap/stack overflow outside stack-depth analyzers, or external C calls).

### Phase 3: Heuristic Spec Elicitation (Iterative Dialogue)

Before writing implementation code, construct the specification progressively by walking through these heuristic lenses. Stop and probe only the lenses relevant to the target kernel:

1. **Data & representation invariants**: What makes a value valid at rest? (Bounds, non-aliasing, sortedness, conservation of mass/balance, canonical encoding, pointer validity.)
2. **Preconditions (`requires`)**: What must callers guarantee? Keep preconditions minimal and realistic so callers are not burdened with unprovable obligations.
3. **Postconditions (`ensures`)**: State both **what changes** and **what does NOT change** (frame conditions / permutation / conservation). A classic bug is proving output is sorted while forgetting it must be a permutation of the input.
4. **Termination (`decreases`)**: Specify a strictly decreasing well-founded measure for every loop and recursive call. If a loop is intentionally infinite (e.g., event loop), mark it explicitly and verify per-iteration progress/safety instead.
5. **Safety vs. Liveness**: Separate "something bad never happens" (safety: no panic, no double spend, no buffer overflow) from "something good eventually happens" (liveness: eventual delivery, fairness, starvation freedom). Note which properties the selected tool can actually prove.
6. **Temporal / Trace & Concurrency Context**: When single-procedure Hoare triples (`Pre`/`Post`) cannot express interleavings, lock order, or cleanup obligations, switch to state-machine transitions or trace contracts (e.g., TLA+/Stateright/ghost history logs).
7. **Algorithmic Cost & Resource Budgets**: When latency, DoS/ReDoS resistance, gas, or embedded SRAM matters, attach explicit ghost step counters, loop iteration caps, stack bounds, or Big-O upper bounds to the kernel spec (see `references/spec-patterns-and-anti-gaming.md`).

For each complex module, ask the user at most 2-3 targeted, high-leverage heuristic questions about ambiguous edge cases (overflow semantics, partial failure, tie-breaking, concurrency interleavings) before finalizing the spec.

### Phase 4: Spec Freeze & Anti-Gaming Audit Gate

This is the mandatory human-in-the-loop gate before Phase 5.

1. Output the clean, self-contained specification skeleton (types, invariants, `requires`, `ensures`, `decreases`, cost bounds, and explicit `// ASSUMPTION:` notes) with `unimplemented!()` / abstract bodies.
2. Run the **7-point Anti-Gaming Audit** from `references/spec-patterns-and-anti-gaming.md` against the drafted spec:
   - Check for vacuous postconditions (`ensures true`, contradictory `requires`).
   - Check for missing frame/conservation/permutation properties.
   - Check for weak witnesses, variable shadowing, or silent integer wraparound.
   - Check for implementation leakage inside specs (prefer abstract `spec` / `ghost` functions).
   - Check for unstated `assume`, `axiom`, `admit`, `sorry`, or `external_body` escapes.
3. **Run the Adversarial Cheat Test (Red-Team the Spec)**: Before asking to freeze, actively play attacker and propose the **laziest possible bogus implementation** (e.g., returning empty/default output, dropping elements, hard-coding a constant, saturating to zero) that tries to satisfy the drafted spec. If that cheat passes, tighten the spec immediately until the cheat dies.
4. **Pause for user sign-off**: Explicitly ask the user to review and freeze the spec. Once frozen, treat the spec files/annotations as read-only during implementation.

### Phase 5: Constrained Implementation, Proof Loop & Circuit Breakers

Only after the spec is frozen:

1. **Golden rule**: Never weaken `ensures`, strengthen `requires`, delete invariants, or add `assume`/`axiom`/`sorry`/`admit` to make a failing verification turn green. Fix the implementation or add helper lemmas instead.
2. **Enforce `proofs/` layout & pre-run lock**: Organize verification files under `proofs/` (`contracts/`, `models/`, `harnesses/`, `verification.lock`) rather than top-level `specs/` (to avoid confusion with SDD/PRDs). Verify frozen contract hashes before running candidate proofs so silent spec edits cannot slip through. See `references/repo-scaffold.md`.
3. **Verify incrementally & report 4-state verdicts**: Prove small leaf lemmas and data invariants first, then compose into caller contracts. Check axioms/escapes programmatically (`#print axioms` in Lean, grep for `assume`/`admit`/`unsafe`/`external_body` in Verus/Dafny/Frama-C). Report every obligation as **Proven**, **Refuted**, **Unprovable**, or **Open** (never pretend a bounded run or timeout is an unbounded proof).
4. **Apply the Circuit Breaker** when a solver stalls:
   - After 2-3 failed attempts on the same obligation, `unknown`, or timeout: stop retrying blindly.
   - Follow the downgrade ladder in `references/tool-selection-and-circuit-breakers.md` (split proof/lemmas -> linearize arithmetic / add explicit triggers -> downgrade nonlinear or complex cost proof to bounded Kani/CBMC/property test + document the residual gap).
5. **Close the Non-Functional Gap**: Explicitly list verification blind spots (cache effects, PSRAM vs SRAM latency, SIMD, DMA timing, constant-time crypto side channels, stack depth, power loss) and pair them with concrete empirical gates (benchmarks, WCET tools, fuzzing, Miri/ASan/UBSan, hardware-in-the-loop tests).

## Reference Files

- Read `references/repo-scaffold.md` when setting up directory layout (`proofs/` vs `src/kernel/`), `CODEOWNERS`, pre-run spec hash locks, escape-hatch CI gates, or 4-state verdict reporting.
- Read `references/industry-standards.md` when scoping assurance levels, compliance artifacts, or industry-specific verification norms.
- Read `references/language-and-layer-matrix.md` when selecting contract styles and verification tools across languages (C, C++, Rust, Zig, Ada/SPARK, Go, TypeScript, Python, Java/Kotlin/C#, Swift, Solidity/Move, RTL) and layers (Kernel vs. Library vs. Distributed vs. Application).
- Read `references/spec-patterns-and-anti-gaming.md` when drafting contracts, loop/cost specs, trace properties, or running the Phase 4 anti-gaming audit.
- Read `references/tool-selection-and-circuit-breakers.md` when choosing tools, handling solver `unknown`/timeouts, or defining non-functional verification gates.

## Gotchas

- **Spec bugs pass every prover**: Formal verification proves conformance to the written spec, not the unwritten human intent. Always highlight the single most dangerous missing assumption.
- **Bounded means silent outside the bound**: Never report a Kani/CBMC run with unwind depth `N` as an unbounded mathematical proof. Always state the exact bound.
- **Do not rewrite legacy embedded C into Rust just to verify**: Use CBMC, Frama-C, Astree, or sanitizers + fuzzing for legacy C unless a rewrite is explicitly requested for other reasons.
- **Do not mix verification and optimization blindly**: Verify a clean, readable reference model first, then refine to zero-copy/SIMD/bit-packed code by proving equivalence against the model.
- **Verify tool availability before claiming green**: Never report a proof or test as passed without actually running the verifier and inspecting its output (and axiom/escape report).
