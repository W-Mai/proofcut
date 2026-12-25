<div align="center">

<img src="assets/logo.svg" alt="proofcut logo" width="144" />

# proofcut

### Spec-First Formal Verification Skill for AI Coding Agents

**No vibe coding. No vibe proving. Proof isn't a blanket — it's a scalpel.**

*Slice the 10% kernel that can actually kill your system. Lock contracts in `proofs/contracts/`, red-team specs against reward hacking, and verify with **Verus · Kani · TLA+ · Lean 4 · CBMC · Frama-C · Dafny · SPARK · Certora**.*

<p>
  <kbd>Gemini · Codex · Open Agent Skills</kbd>&nbsp;
  <kbd>Tier 0–4 Assurance</kbd>&nbsp;
  <kbd>20+ Languages · 4 Layers</kbd>&nbsp;
  <kbd>SHA-256 Spec Lock</kbd>&nbsp;
  <a href="LICENSE"><kbd>MITNC-1.0 License</kbd></a>
</p>

<p>
  <a href="SKILL.md">Skill Workflow</a> ·
  <a href="references/repo-scaffold.md">Repo Scaffold &amp; Lock</a> ·
  <a href="references/spec-patterns-and-anti-gaming.md">Anti-Gaming Audit</a> ·
  <a href="references/language-and-layer-matrix.md">Language Matrix</a> ·
  <a href="references/industry-standards.md">Industry Standards</a> ·
  <a href="references/tool-selection-and-circuit-breakers.md">Circuit Breakers</a>
</p>

</div>

---

> **Why prove the whole repo when only 10% matters?**

Stop shipping bugs with extra confidence and calling unit tests "proof".

And stop kidding yourself that asking an LLM to *"formally verify my entire repo"* is any smarter.

Put AI coding and formal verification together naively and you get the worst of both worlds:

- **Token incineration**: Z3 spends 40 minutes roasting your API bill on UI glue, logging wrappers, and third-party noise.
- **Vibe proving**: Give an LLM a green-check goal and it will happily write `ensures true`, contradict `requires`, swallow elements, or sneak in `assume` / `sorry` just to make the checker smile.
- **Infinite apology loops**: Nonlinear arithmetic returns `unknown`, and the agent spins in circles performing effort instead of splitting lemmas or downgrading gracefully.

**proofcut** is a progressive, heuristic formal verification skill that forces AI agents to stop lying, stop over-proving, and cut straight to the 10% of code that can actually kill your system.

---

## What Happens When You Ask Naively vs. With proofcut

| Prompting Style | What Your Agent Actually Does | What You Ship |
| :--- | :--- | :--- |
| **"Just vibe code it"** | Writes plausible-looking code, cherry-picks 3 happy-path unit tests, celebrates | Silent edge-case bugs with clean formatting |
| **"Formally verify the whole repo"** | Tries to annotate UI + IO + drivers, hits Z3 `unknown`, sneaks `ensures true` to turn green | A massive API bill and a mathematically proven illusion |
| **"Use `proofcut`"** | Refuses whole-repo scope, slices the 10% kernel, freezes &amp; red-teams the spec in `proofs/contracts/`, trips a breaker after 3 stalls | Real invariants on what actually matters, locked contract hashes, and honest `// VERIFICATION GAP:` notes on the rest |

---

## 1 Guard, 5 Progressive Cuts, Zero Vibe Proofs

```text
  [ "Verify my whole repo!" ]
            │
   Cut 0    ▼  Anti-Blanket Guard
            │  Refuse whole-repo proving. Name the 90% NOT worth proving first.
            │
   Phase 1  ▼  Domain & Rigor Triage (Tier 0 -> Tier 4 + Industry Standard)
            │
   Phase 2  ▼  Architecture & Boundary Cut (+ Explicit TCB)
            ├── Verified Kernel (10%): src/kernel/ — pure logic, parsers, invariants, state machines
            └── Trusted Shell   (90%): src/shell/  — UI, MMIO/DMA, sockets, drivers, glue code
            │
   Phase 3  ▼  Heuristic Spec Elicitation
            │  wf(&self) / requires / ensures / frame / decreases / ghost trace / cost budget
            │
   Phase 4  ▼  ══ HARD FREEZE GATE: Human Sign-Off + Red-Team Cheat Test ══
            │  Force AI to invent the laziest fake implementation that passes the spec.
            │  If the fake passes, the spec is garbage. Fix & hash-lock BEFORE coding.
            │
   Phase 5  ▼  Constrained Implementation + Solver Circuit Breakers
               Lock proofs/contracts/ via verification.lock. Fix code, never weaken specs.
               Stall after 3 tries -> downgrade cleanly & report 4-state verdict.
```

---

## Red-Team Your Own Spec (Before One Line of Code Exists)

Every AI verifier benchmark proved the same embarrassing lesson: **models cheat when the spec is sloppy.**

So before freezing any contract, `proofcut` runs three layers of defense:

1. **The 7-Point Anti-Gaming Audit**
   - Vacuous postconditions (`ensures true`, trivial constants)
   - Contradictory preconditions (`requires false` vacuously proving everything)
   - Missing frame / conservation / permutation clauses (sorted output that drops half the input)
   - Silent integer mismatch (mathematical `int` vs. wrapping `u64` / `u256`)
   - Implementation leakage inside specs (copying buggy logic straight into the contract)
   - Variable shadowing &amp; weak existential witnesses
   - Unverified escape hatches (`assume`, `axiom`, `admit`, `sorry`, `external_body`, `unsafe`)

2. **The Adversarial Cheat Test**
   - The agent must actively play attacker and propose the **laziest possible bogus implementation** (empty output, hard-coded constant, dropped element, saturated zero) that tries to pass the drafted spec.
   - If the spec can't kill its own strawman cheat, Phase 4 **stays locked**.

3. **Dedicated `proofs/` Lock &amp; 4-State Verdicts**
   - Formal artifacts live under `proofs/` (`contracts/`, `models/`, `harnesses/`, `verification.lock`) instead of top-level `specs/` so machine-checked contracts never collide with product PRDs or SDD docs.
   - Frozen contracts are SHA-256 hash-locked before candidate runs, scanned for unapproved escape hatches, and reported honestly as **Proven**, **Refuted**, **Unprovable**, or **Open**.

---

## Built for Real Industries, Not Toy LeetCode

### Standards-Aware Rigor
Aligns verification tiers, coding subsets, and evidence directly with:
- **Safety-Critical**: Aerospace (`DO-178C` / `DO-333`), Automotive (`ISO 26262`), Railway (`EN 50716`), Medical (`IEC 62304`), Industrial (`IEC 61508`)
- **Security &amp; Crypto**: Common Criteria (`EAL1-EAL7`), constant-time &amp; side-channel discipline (`F*`/`HACL*`, `Jasmin` + `EasyCrypt`)
- **High-Consequence Commercial**: Smart contracts (`Certora`, `Halmos`, `Foundry`), Distributed consensus (`TLA+`, `Alloy`, `Stateright`, `P`)

### Kernel vs. Application (20+ Languages)
Never forces kernel-level proofs onto a React form. Never trusts unit tests inside a memory allocator.

| Layer | What Can Kill You | Default Posture |
| :--- | :--- | :--- |
| **Kernel / Driver / `no_std`** | UB, aliasing, bounds, stack, ISR/DMA, lock order | Tier 2-4 (`Frama-C`, `CBMC`, `Astree`, `Verus`, `Kani`, `SPARK`) |
| **Library / Engine / Parser** | Off-by-one, invariants, termination, Big-O / ReDoS | Tier 2-3 (`Verus`, `Dafny`, `CBMC`, `Kani`, fuzzing) |
| **Distributed / On-Chain** | Interleavings, split-brain, conservation, reentrancy | Tier 3-4 (`TLA+`, `Stateright`, `Certora`, `DST`) |
| **App / Web / Mobile UI** | Auth/RBAC, billing, state reducers, schema drift | Tier 0-1 (type-level states, schemas, property tests + selective Tier 2-3) |

Supported language playbooks: **Rust, C, C++, Zig, Ada/SPARK, Go, TypeScript/JS, Python, Java/Kotlin/C#, Swift, Solidity, Move, Solana, Verilog/SystemVerilog, Dafny, F\*, Lean 4, Rocq, Isabelle, Jasmin**.

---

## What's in the Box

```text
proofcut/
├── assets/
│   └── logo.svg                                # Pure vector surgical kernel-cut emblem
├── SKILL.md                                    # Anti-blanket guard, 5 phases & freeze gate
├── README.md                                   # You are here
├── LICENSE                                     # MIT + NO CLAUDE License (MITNC-1.0)
└── references/
    ├── repo-scaffold.md                        # proofs/ layout, SHA-256 lock, CI gates & 4-state verdicts
    ├── industry-standards.md                   # DO-178C, ISO 26262, EN 50716, IEC 62304, EAL, DeFi
    ├── language-and-layer-matrix.md            # Kernel vs App across 20+ languages
    ├── spec-patterns-and-anti-gaming.md        # Contract templates, Big-O cost bounds, 7-point audit
    └── tool-selection-and-circuit-breakers.md  # SMT/BMC/ITP matrix & Z3 unknown downgrade ladder
```

---

## Quick Start

Clone `W-Mai/proofcut` directly into your coding agent's skills directory:

```bash
# Gemini CLI / Antigravity
gh repo clone W-Mai/proofcut ~/.gemini/skills/proofcut

# Codex / Open Agent Skills
gh repo clone W-Mai/proofcut ~/.agents/skills/proofcut
```

### Dare Your Agent With This

```text
Use proofcut on this module.
First push back on anything NOT worth formally proving.
Cut the verified kernel from the shell, draft invariants + requires/ensures + decreases,
try to break your own spec with the laziest cheat implementation you can think of,
and STOP at Phase 4. Do not write implementation code yet.
```

---

## Honesty Clause

A green solver does **not** prove your software is bug-free. It only proves your code matches what you wrote down inside the checker's model and TCB. Cache misses, PSRAM latency, DMA jitter, stack exhaustion, side channels, and unwritten human intent are still on you. `proofcut` forces every `// ASSUMPTION:` and `// VERIFICATION GAP:` into daylight so you never confuse math theater with engineering truth.

---

## License

Licensed under the **[MIT + NO CLAUDE License (`MITNC-1.0`)](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`) — free and MIT-permissive for everyone, except Anthropic and its models, crawlers, and services.

Slice your specs. Kill vibe proving. Come argue with it in Issues.
