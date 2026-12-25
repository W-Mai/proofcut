# Language & Architectural Layer Matrix

Use this reference during Phase 1 (Domain & Rigor Triage) and Phase 2 (Boundary Cut) to pick the right contract style and verification stack for **both** the programming language and the architectural layer (kernel vs. library/engine vs. distributed backend vs. application/UI).

## 1. Architectural Layer Distinction (Kernel vs. Application)

Never apply kernel-level proof rigor to an application layer, and never rely on application-level unit tests inside a kernel or memory allocator.

### Layer A: Kernel, Bootloader, Hypervisor, Embedded Driver & `no_std`
- **Primary hazards**: UB, aliasing, null/dangling pointers, integer wraparound, stack overflow, MMIO/DMA races, ISR reentrancy, lock-free memory ordering, privilege escalation, side channels.
- **What to formally specify**: Ownership/aliasing invariants, page-table/ring-buffer invariants, strict bounded loops (`decreases`), zero dynamic heap after init, interrupt-disabled / lock-order rules, ABI/layout alignment, constant-time discipline on crypto/secrets.
- **Default verification posture**: Tier 2-4 (abstract interpretation, BMC, deductive SMT, or Lean/Rocq/Isabelle for core security/isolation).

### Layer B: Core Libraries, Compilers, Engines, Parsers & Algorithms
- **Primary hazards**: Off-by-one indexing, panics on untrusted input, algorithmic complexity blowup (`O(n^2)` / ReDoS), state corruption, precision/rounding errors, broken round-trip serialization.
- **What to formally specify**: Pure functional `requires`/`ensures`, representation invariants (`wf`), frame/permutation/conservation clauses, parser bijection/termination, ghost step or Big-O upper bounds.
- **Default verification posture**: Tier 2-3 (Verus/Dafny/Frama-C WP/CBMC/Kani + fuzzing). Reference-model refinement if using SIMD/bit-packing.

### Layer C: Distributed Services, Databases, Consensus & Smart Contracts
- **Primary hazards**: Non-deterministic interleavings, network partitions, duplicate/reordered messages, split-brain, crash-recovery loss, reentrancy, rounding-driven insolvency, RBAC/tenant leaks.
- **What to formally specify**: Fault model (crash-stop, crash-recovery, Byzantine), state-machine transitions (`Init`/`Next`/`Inv`), global conservation/accounting invariants, authorization matrices, idempotency, safety vs. liveness under explicit fairness.
- **Default verification posture**: Tier 3-4 (TLA+/Alloy/Stateright/P for protocol design; Certora/Halmos/Foundry for on-chain; deterministic simulation testing [DST] for production services).

### Layer D: Applications, Web/Desktop/Mobile UI & Orchestration Glue
- **Primary hazards**: Broken business logic, invalid UI state combinations, missing auth checks on endpoints, race conditions in async requests, bad form/API validation, schema drift.
- **What to formally specify**: Keep proofs narrow! Only formalize compact, high-cost kernels (pricing/billing, RBAC/permissions, state transitions, Undo/Redo, layout/conflict solvers). For everything else, use **type-level state machines** (make illegal states unrepresentable), schema contracts (JSON Schema/OpenAPI/Zod/Pydantic), exhaustive unit/integration tests, and property-based tests.
- **Default verification posture**: Tier 0-1 (with selective Tier 2-3 for billing, auth, or complex state reducers).

## 2. Multi-Language Verification Stack Matrix

Choose the native-friction path for each language instead of forcing unnatural rewrites.

### Systems & Kernel Languages

- **C (C99/C11/Embedded/Kernel)**:
  - *Kernel / Embedded*: `Frama-C` (`Eva` for sound AoRTE + `WP` for ACSL `requires`/`ensures`), `Astree` / `Polyspace`, `CBMC` / `ESBMC` / `CPAchecker`, MISRA/CERT C.
  - *Dynamic backstop*: ASan, UBSan, TSan, libFuzzer / AFL++, KLEE (symbolic execution).
  - *Rule*: Never AI-rewrite legacy C to Rust solely to verify it.
- **C++ (17/20/23)**:
  - *Libraries / Engines*: `CBMC` (targeted pure modules), `ESBMC`, `clang-tidy` / C++ Core Guidelines, GSL contracts (`Expects`/`Ensures`), C++26 contracts where supported.
  - *Dynamic backstop*: ASan/UBSan/TSan/MSan, libFuzzer, `rapidcheck` property tests.
- **Rust (safe, `unsafe`, `no_std`, kernel modules)**:
  - *Pure kernels / Algorithms*: `Verus` (SMT/Z3, zero runtime cost, erases proofs at build).
  - *Bounded `unsafe` / Panic / Overflow*: `Kani` (AWS CBMC-based) + `Miri` (UB/aliasing/Stacked or Tree Borrows).
  - *Distributed / Concurrent*: `Stateright` (model checking directly in Rust) + `Loom` (concurrency permutation testing).
  - *Deep math / Crypto*: `Charon` + `Aeneas` -> `Lean 4` (or `Creusot` / `Prusti` as alternatives).
- **Zig**:
  - No mature full deductive verifier yet. Rely on `comptime` invariant checks, explicit allocator injection (testing leaks/OOM deterministically), `errdefer` rollback discipline, fuzzing, and extracting ultra-critical C-ABI kernels to `CBMC` or `TLA+` design models.
- **Ada / SPARK**:
  - *Aerospace / Railway / Defense*: `SPARK` (`GNATprove`) natively enforces `Pre`/`Post`/`Contract_Cases`/`Loop_Invariant`/AoRTE with strong certification pedigree (DO-178C, EN 50716).

### Application, Backend & Scripting Languages

- **Go**:
  - *Concurrency & Services*: `TLA+` / `P` for protocol design before coding, Go race detector (`-race`), `synctest`/deterministic simulation, `go test -fuzz`, `gopter`/`rapid` property testing. Use `Dafny` to prototype tricky algorithms and translate cleanly if needed.
- **TypeScript / JavaScript**:
  - *Web Apps / APIs*: Strict TS discriminated unions for state machines, runtime boundary schemas (`Zod`/`Valibot`/`TypeBox`), `fast-check` property-based testing, `XState` for explicit finite state machines, and `TLA+`/`Alloy` only for distributed/collaborative sync (CRDTs/OT) or checkout flows.
- **Python**:
  - *ML / Data / Backend / Tooling*: `mypy`/`pyright` strict typing + `Pydantic` boundary validation, `Hypothesis` (property-based testing), `CrossHair` (symbolic execution for Python contracts via `icontract`/`deal`/type annotations), `Z3` (`z3-solver`) directly for constraint/scheduling checks.
- **Java / Kotlin / C#**:
  - *Enterprise / JVM / .NET*:
    - Java: `OpenJML` (JML contracts), `JBMC` (bounded model checking for JVM bytecode), `jqwik` property testing.
    - Kotlin: Sealed interfaces/classes for state machines + `Kotest` property testing + `Arrow` typed errors.
    - C#/.NET: `Dafny` (compiles to C#), `Code Contracts` patterns / `FsCheck` property testing.
- **Swift (iOS / macOS Apps & Systems)**:
  - Strict concurrency (`Sendable`/actors), value-type state reducers (e.g., TCA-style unidirectional state machines), `SwiftCheck` / `swift-testing` parameterized tests, and `TLA+`/`Alloy` for offline sync or concurrency protocols.

### Smart Contracts, Hardware & Formal-First Languages

- **Solidity / EVM**: `Certora Prover` (CVL), `Halmos`, `Kontrol`, `HEVM`, `Foundry` invariant fuzzing.
- **Move (Aptos / Sui)**: `Move Prover` natively built in for resource-safety and spec invariants.
- **Solana (Rust/Anchor)**: `Certora` (Solana/SBF), `Kani` / `Verus` on pure accounting crates, `Trident` / `LiteSVM` fuzzing.
- **RTL / Hardware (Verilog / SystemVerilog)**: SystemVerilog Assertions (`SVA`), `SymbiYosys` (`yosys`/SMT), `JasperGold` / `VC Formal`, `Verilator` fuzzing.
- **Spec-First / Proof-First Languages**: `Dafny` (rapid verified prototyping, compiles to C#/Go/Python/JS/Rust-like targets), `F*` (crypto/verified C via KaRaMeL), `Lean 4` / `Rocq` / `Isabelle` (foundational proofs), `Jasmin` (constant-time crypto assembly).

## 3. Polyglot Project Strategy (Mixed-Language Repos)

When a project spans multiple languages (e.g., Rust/C kernel + Go/TS backend + Swift/TS app):

1. **One canonical spec at the boundary**: Write the shared protocol, wire format, or accounting invariants once (e.g., in `TLA+`, plain structured math, OpenAPI/Protobuf/JSON Schema) so every language implements the same contract.
2. **Verify downward, test outward**: Put deductive proofs (Verus/CBMC/Frama-C) in the lower-layer kernel/library; put contract/schema validation and property/conformance tests (shared test vectors, fuzzing) at the FFI/IPC/HTTP boundary connecting upper layers.
3. **Cross-layer drift check**: Whenever the kernel spec changes, treat upper-layer serializers/clients as invalidated until shared boundary vectors pass.
