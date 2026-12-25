# Industry Standards & Domain Verification Matrix

Use this reference during Phase 1 (Domain & Rigor Triage) to align formal rigor, coding constraints, and verification artifacts with the project's industry.

## Safety-Critical & Regulated Standards

### Aerospace (DO-178C + DO-333)
- **Assurance levels**: DAL E (no effect) through DAL A (catastrophic failure).
- **Formal methods supplement**: DO-333/ED-218 integrates formal methods (theorem provers, model checkers, abstract interpretation) as an alternative or complement to testing for specific objectives.
- **Related supplements**: DO-331 (model-based development), DO-332 (OO technology), CAST-32A (multi-core interference).
- **What to emphasize in specs**: Strict requirement-to-spec traceability, absence of run-time errors (AoRTE), deterministic memory/stack usage, no dynamic allocation after init, bounded loops, MC/DC coverage or formally justified equivalence, and independent review of the formal specification itself.
- **Typical stack**: SPARK/Ada, Frama-C, Astree, SCADE, CBMC, Rocq/Isabelle for specialized components.

### Automotive (ISO 26262)
- **Assurance levels**: QM (Quality Management) through ASIL A, B, C, D.
- **What to emphasize in specs**: Freedom from interference (spatial and temporal partitioning between different ASIL levels), safe state transitions on fault detection, watchdog/heartbeat liveness, integer overflow/saturation safety, and bounded worst-case execution time (WCET).
- **Typical stack**: MISRA C + static/abstract interpretation (Astree, Polyspace, Frama-C Eva), CBMC, model checking for state machines, certified Rust/C toolchains (e.g., Ferrocene for qualified Rust targets).

### Railway (CENELEC EN 50716)
- **Assurance levels**: Basic Integrity / SIL 0 through SIL 4. (EN 50716 unified EN 50128/50657.)
- **Formal methods posture**: Formal methods are Highly Recommended (HR) from SIL 1 through SIL 4. Coding standards are HR at SIL 1-2 and mandatory at SIL 3-4.
- **What to emphasize in specs**: Unambiguous mathematical specification of interlocking/signaling safety properties, zero unsafe recursion/unbounded heap, certified compiler/library subsets (e.g., certified `core`/`alloc` subsets for `no_std`), and reproducible verification evidence.
- **Typical stack**: B-Method, Scade, Prover, SPARK/Ada, Ferrocene-qualified Rust, Frama-C.

### Medical Devices (IEC 62304)
- **Assurance levels**: Class A (no injury), Class B (non-serious injury), Class C (death or serious injury).
- **What to emphasize in specs**: Risk-control traceability (linking ISO 14971 hazards to software invariants), alarm/dose-limit bounds, fail-safe defaults on sensor dropout or corrupted input, and audit-ready SOUP (Software of Unknown Provenance) isolation.
- **Typical stack**: Static analysis + MISRA/CERT C, Frama-C/CBMC for critical control loops, model checking for dosing/alarm state machines, thorough requirement-linked testing.

### Industrial Automation & Functional Safety (IEC 61508 / IEC 61511 / IEC 62061)
- **Assurance levels**: SIL 1 through SIL 4.
- **What to emphasize in specs**: Deterministic cyclic scan behavior, safe shutdown on invalid sensor/bus states, bounds-checked fieldbus/protocol parsers, deterministic fixed-point arithmetic, and defensive state transitions.
- **Typical stack**: PLC structured languages + formal equivalence/model checking, Astree/Frama-C/CBMC for embedded firmware.

## Security, Cryptography & High-Assurance Software

### Security Certifications (Common Criteria EAL1-EAL7)
- **Levels**:
  - EAL1-EAL4: Functional, structural, methodical testing and design review (commercial OS, firewalls, DBs; EAL4+ common with ALC_FLR / AVA_VAN augmentations).
  - EAL5: Semiformal design and testing (smart cards, secure elements).
  - EAL6: Semiformal verified design and tested (high-risk secure elements/hardware roots of trust).
  - EAL7: Formally verified design and tested (rare, extreme high-risk environments).
- **Note**: Compare Security Targets / Protection Profiles, not just the EAL number.

### Cryptography & Post-Quantum Implementations
- **Distinct proof layers**:
  1. Spec correctness: mathematical algorithm meets security definition (computational/symbolic).
  2. Implementation refinement: fast code equals the clean mathematical spec.
  3. Side-channel & memory safety: constant-time execution (no secret-dependent branches or memory accesses), zero buffer overflows, explicit zeroization of secrets.
- **What to emphasize in specs**: Separate public vs. secret taint annotations, constant-time discipline, exact limb/carry modular arithmetic (no silent wraparound), and exact serialization/deserialization bijection.
- **Typical stack**: F* / HACL*, Jasmin + EasyCrypt, Cryptol/SAW, Verus/Aeneas + Lean 4 (e.g., SymCrypt-style workflows).

## High-Consequence Commercial & Emerging Domains

### Smart Contracts, DeFi & Blockchain Protocols
- **Assurance focus**: High direct financial loss, immutable deployment, adversarial callers (reentrancy, flash loans, precision rounding, integer truncation, governance takeover).
- **What to emphasize in specs**:
  - Global accounting invariants (conservation of value, `sum(balances) == totalSupply`).
  - Access control & authorization matrices (who can call what in which phase).
  - Rounding direction rules (always round in favor of the protocol solvency invariant).
  - Reentrancy safety and monotonicity of nonces/state phases.
  - High bit-width (256-bit) arithmetic without overflow/underflow assumptions.
- **Typical stack**: Certora Prover (CVL / SMT / Lean backends), Halmos, Kontrol, HEVM, Foundry invariant fuzzing.

### Distributed Systems, Databases & Consensus
- **Assurance focus**: Non-deterministic interleavings, partial failures, network partitions, duplicate/reordered messages, clock skew, crash recovery, Byzantine vs. crash-stop faults.
- **What to emphasize in specs**:
  - Explicit fault model (crash-stop, crash-recovery, Byzantine, asynchronous vs. partially synchronous network).
  - Safety invariants (at most one leader per term, linearizability, no split-brain commit).
  - Liveness under explicit fairness assumptions (weak/strong fairness, GST).
  - Refinement mapping from abstract TLA+ protocol spec to executable state machine.
- **Typical stack**: TLA+/TLC, Alloy, P language, Stateright (Rust), deterministic simulation testing (DST) + Jepsen-style fault injection.

### Embedded Firmware, Drivers & `no_std` Systems
- **Assurance focus**: Tight SRAM/flash budgets, stack overflow risk, integer fixed-point/DSP math, MMIO/DMA races, ISR reentrancy, legacy C codebases.
- **What to emphasize in specs**:
  - Pure-kernel extraction: isolate ring buffers, packet parsers, fixed-point math, layout/flush planners, and state machines away from MMIO registers.
  - Zero heap allocation (or explicit arena cap) and explicit loop upper bounds.
  - Safe integer arithmetic (`checked_*` / `saturating_*` / explicit wrap contracts).
  - Legacy C rule: prefer CBMC, Frama-C, Astree, or ASan/UBSan + fuzzing rather than AI-rewriting C to Rust solely for verification.
- **Typical stack**: Rust `no_std`: Verus + Kani + Miri. Legacy C: CBMC, Frama-C (Eva/WP), ESBMC, CPAchecker, fuzzing.

### General Commercial Software & AI-Assisted Engineering
- **Assurance focus**: High ROI verification of compact logic where bugs are disproportionately expensive (auth/RBAC, billing/ledger, parsers, schedulers, regex/DoS-prone paths, multi-tenant isolation).
- **What to emphasize in specs**:
  - High-level invariants over exhaustive line-by-line proofs.
  - Cost/iteration caps to block accidental `O(n^2)` regressions and ReDoS.
  - Property-based testing (proptest/QuickCheck/Hypothesis) as the minimum executable contract when full deductive proof is overkill.
