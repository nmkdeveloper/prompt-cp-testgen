# Test Generation Difficulty Modes

Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation. Read and enforce [MAX quality gate](MAX_QUALITY_GATE.md).

## Modes

### `AUTO` — explicit opt-in

Use a deliberate mix of test sizes and structures. Build a useful progression only when it improves subtask separation, coverage, or diagnosis. Do not increase numeric limits mechanically or uniformly; choose cases based on the actual constraints, intended algorithm, known failure modes, and special properties.

### `MAX` — default

Activate this mode for every generation run unless the user explicitly requests AUTO/mixed-size generation. In this mode:

1. **No smooth size ramp.** Do not spend the main test budget on a gradual sequence of increasingly large values. For each subtask, drive the principal stress tests directly to that subtask's maximum valid limits.
2. **Respect the subtask's own domain.** Compute each parameter's effective maximum from the intersection of global constraints and that subtask's restrictions. Do not use the full-problem maximum for a smaller subtask if it violates that subtask.
3. **Push limits hard, but keep inputs valid.** When constraints permit, maximize all independent size/count parameters simultaneously. When maxima conflict (for example, a sum/product constraint prevents all dimensions from being maximal together), create separate max-axis tests so every important limit is reached.
4. **Keep maximum-size structural diversity.** At maximum or near-maximum scale, vary the structures that expose different algorithms and bugs. Use only relevant families, such as path/star/dense/sparse graphs, sorted/reverse/alternating arrays, duplicate-heavy data, balanced/skewed trees, boundary coordinates, extreme values, or adversarial constructions.
5. **Retain special cases as a separate required family.** Maximum difficulty does not mean deleting small or exceptional cases. Include applicable cases such as minimum legal input, singleton/empty-like states when valid, all-equal values, duplicates, ties, zero/no-solution, disconnected or degenerate structures, exact-boundary values, overflow-sensitive values, and other statement-specific corner cases. These may be small when the property itself requires a small input; label them as special-case coverage rather than pretending they are max-size tests.
6. **Keep samples immutable and first.** Original samples remain byte-for-byte unchanged and precede generated cases. Special cases and maximum tests follow according to the final ordering contract.
7. **Finish every subtask with its maximum-boundary block.** Where feasible, the final 2–3 tests of each subtask must hit the meaningful maximum limits of that subtask. In `MAX` mode, prefer more than one distinct maximum-scale shape when the problem warrants it.
8. **Do not sacrifice correctness or coverage.** Validate all candidates, use brute/reference differential checks where feasible, run relevant wrong-solution killers, benchmark under the protected execution contract, and preserve answer-distribution checks. Never fabricate outputs or hand-edit testcase files.

If a stated maximum cannot be reached safely or simultaneously, record the exact limiting constraint and the best valid maximum achieved in the report. Never silently reduce limits just to make generation easier.

## Mandatory MAX quality gate

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `MAX_QUALITY_GATE.md`.

Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration.

The scoring contract (including fixed slots and immutable samples) takes precedence. See [MAX quality gate](MAX_QUALITY_GATE.md).

## Reporting

Record `difficulty_mode: AUTO|MAX` in the problem report and task metadata. For each subtask, report its effective maximum limits, which tests reach them, which limit combinations were incompatible, and which special-case families were included. A `MAX` run is not complete unless every subtask has explicit max-limit evidence and a special-case coverage audit.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
