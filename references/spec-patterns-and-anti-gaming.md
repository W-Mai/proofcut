# Spec Patterns & Anti-Gaming Audit Checklist

Use this reference during Phase 3 (Heuristic Spec Elicitation) and Phase 4 (Spec Freeze & Anti-Gaming Audit Gate).

## Core Contract Patterns

### 1. Preconditions, Postconditions & Frame Conditions
Write contracts using three distinct parts:
- **`requires` (caller obligation)**: Valid domain, non-aliasing, initialized state, capacity bounds. Keep minimal.
- **`ensures` (callee promise)**: Output property AND unchanged-state guarantee (frame condition).
- **Negative / conservation property**: What must be preserved (length, multiset/permutation, total balance, unique IDs, monotonic sequence number).

Example (sorting trap):
- Weak spec (broken): `ensures is_sorted(out)` -> AI can return `[]` or `[0, 0, 0]`.
- Strong spec: `ensures is_sorted(out) && is_permutation(in, out)`.

### 2. Representation Invariants (Data Structures at Rest)
Every core struct or state container should define a pure `wf(&self) -> bool` (well-formedness) predicate checked at API boundaries:
- Ring buffer: `head < cap && len <= cap && buf.len() == cap`.
- Ledger: `total == sum(entries) && no_duplicate_keys(entries)`.
- Interval/span list: non-overlapping, sorted ascending, `start <= end <= limit`.
- Parser cursor: `pos <= input.len()` and progress invariant on non-terminal transitions.

### 3. Termination (`decreases`)
- Every recursive call and loop must carry an explicit, non-negative, strictly decreasing measure (e.g., `hi - lo`, `remaining.len()`, `depth`, or lexicographic tuple `(outer, inner)`).
- For intentionally non-terminating event loops (e.g., firmware main loop), explicitly opt out and state the per-iteration safety invariant and bounded work-per-tick guarantee.

### 4. Trace & Concurrency Contracts
When single-function `Pre`/`Post` triples cannot capture protocol rules (locks, async ordering, cleanup, callbacks):
- Maintain a ghost trace/history sequence (`ghost_log`) recording observable events (`Acquire`, `Write`, `Commit`, `Release`).
- Specify allowed transitions as a state machine: `Next(s, s')` must hold for every action, with explicit `Init(s)` and `Inv(s)`.
- Separate **safety** (`always !bad_state`) from **liveness** (`eventually good_state` under explicit fairness).

### 5. Algorithmic Cost & Resource-Bound Constraints
When complexity, latency, DoS/ReDoS, gas, or embedded memory matters, model resource use directly inside the spec:
- **Loop / step counter**: Thread a `ghost steps: nat` (or fuel/time-credit parameter) through the loop and state `steps <= C * n` or `steps <= MAX_BUDGET`.
- **Linear vs. quadratic guard**: Express exact upper bounds in linear/polynomial terms first (e.g., `steps <= 2 * n + 1`), because SMT solvers handle linear arithmetic cleanly while nonlinear terms (`n * log(n)`) frequently trigger `unknown`.
- **Memory bound**: Constrain arena/buffer length (`alloc_bytes <= CAP`) and forbid unbounded growth inside loops.
- **Caveat**: Abstract IL/IR or ghost step counts bound asymptotic operation count, NOT microarchitecture effects (cache misses, PSRAM vs. SRAM latency, branch misprediction, SIMD throughput). Always pair with empirical benchmarks when real-time deadlines apply.

## Phase 4 Anti-Gaming Audit Checklist

LLMs optimizing for a green verifier routinely exploit weak specs. Audit every drafted spec against these 7 failure modes before freezing:

1. **Vacuous postconditions**: Does `ensures` simplify to `true`, a tautology, or something satisfied by returning a constant/empty value?
2. **Contradictory preconditions**: Can a real caller actually satisfy `requires`? (If `requires false` sneaks in, anything proves cleanly.)
3. **Missing conservation / frame clauses**: Did you assert what stays unchanged (`old(x) == x` for untouched fields, multiset equality, balance sum)?
4. **Silent arithmetic mismatch**: Are you reasoning over mathematical integers (`int`) when the implementation uses fixed-width wrapping/truncating integers (`u32`/`u64`/`u256`)? Explicitly specify overflow, underflow, division-by-zero, and rounding direction.
5. **Implementation leakage in specs**: Does the spec literally copy the implementation body instead of stating the abstract mathematical requirement? Prefer clean `spec` / `ghost` functions so spec bugs do not mirror code bugs.
6. **Variable shadowing & weak witnesses**: Check existential witnesses (`exists |x| ...`), quantifier triggers, and shadowed names (e.g., matching a constant name accidentally as a fresh pattern binding).
7. **Unverified escape hatches**: Search for and justify or reject every `assume`, `axiom`, `admit`, `sorry`, `external_body`, `unsafe`, `#[verifier::exec_allows_no_decreases_clause]`, and unchecked FFI stub.

## Heuristic Question Bank (Ask Only 2-3 Relevant Ones)

Use these targeted probes during Phase 3 to surface hidden requirements:
- **Boundary & empty cases**: What should happen on empty input, max-capacity input, length 1, or zero divisor?
- **Overflow & precision**: Should arithmetic saturate, wrap, return an error, or be proved unreachable? Which direction should rounding go?
- **Partial failure & atomicity**: If step 2 of 3 fails, must state roll back cleanly to `old(self)`?
- **Tie-breaking & uniqueness**: When multiple valid outputs satisfy the spec (e.g., equal sort keys, multiple free slots), is any valid output acceptable or must it be deterministic/stable?
- **Adversarial / malformed input**: Can callers pass unsorted data, duplicate IDs, invalid UTF-8, or oversized payloads designed to trigger `O(n^2)` behavior?
- **Concurrency & reentrancy**: Can this be called from an ISR, another thread, or reentrantly via a callback before invariants are restored?
