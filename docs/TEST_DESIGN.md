## Scoring-Model Selection (REQUIRED)

Before allocating tests, detect `TEST_LEVEL_FIXED` using [`TEST_LEVEL_SCORING.md`](TEST_LEVEL_SCORING.md). A fixed scored-test count, explicit per-test matrix, per-test time/points or per-test scoring formula overrides every percentage/subtask allocation rule. In that mode create exactly the specified number of scored tests; do not append samples, special cases, killers or MAX tests beyond the fixed count. Samples remain intact in the statement and enter the scored sequence only when they match an explicit scored slot.

If no fixed test-level contract exists, apply the percentage policy below.

## Percentage-Based Test Count (FALLBACK)

The final testcase count is determined by the problem's scoring percentages, not by a free-form "optimal count" or a multiple-of-10 rule.

- For a 100%-score problem, use a baseline of exactly 100 final testcases: 1 percentage point = 1 testcase.
- Assign each scored subtask a testcase budget equal to its score percentage: a 10% subtask receives 10 tests, a 20% subtask receives 20 tests, and so on. The sum of subtask budgets must equal 100 when the statement's percentages sum to 100.
- If the statement uses a total score other than 100, normalize proportionally: `tests_for_subtask = round(total_test_budget * subtask_percentage / total_percentage)`, with a default total budget of 100; adjust rounding deterministically so the sum matches the total budget.
- For ordinary percentage/subtask-scored problems, preserve every official sample first and byte-for-byte; count it toward an applicable budget when reliably assigned.
- For `TEST_LEVEL_FIXED`, follow `docs/TEST_LEVEL_SCORING.md`: samples remain unchanged in statement artifacts but are not extra scored tests; include only if they match one of the official scored slots.
- Within each subtask's budget, mix relevant special/edge cases, small/brute-verified cases, adversarial killers, and max-limit tests. In `MAX` mode, principal stress tests must reach that subtask's effective maximum limits; do not use gradual escalation as a substitute.
- A testcase may be credited to one subtask group for counting/reporting even if it also passes later subtasks. Use the intended subtask grouping and Polygon scoring/batching consistently.
- Do not force test counts to multiples of 10 independently of scoring percentages. Non-100 totals, missing/ambiguous subtask percentages, or indivisible rounding must be resolved proportionally and documented.
- Report each subtask's percentage, target test count, actual test count, sample tests included, special-case families, and max-boundary tests. Verify the sum and explain any deviation.

# Test Design Policy

## Dynamic optimal final size

The final test count is allocated by scoring percentage: on a 100-test baseline, each 1% earns 1 testcase (10% = 10 tests). Allocate final testcase counts by scoring percentage: 1 percentage point = 1 test for a 100-point/100% problem (10% = 10 tests, 20% = 20 tests, totaling 100). Do not independently force multiples of 10. Candidate generation is not capped. The final selected test suite MUST completely cover all subtasks as well as all essential test types:
1. Samples first for ordinary percentage/subtask suites (byte-for-byte unchanged); fixed-matrix suites follow the explicit sample-slot matching rule.
2. Minimal/boundary tests.
3. Brute-verified small cases.
4. Structural and mathematical edge cases.
5. Distributed adversarial killers targeting wrong solutions (WA/TLE/RE).
6. 2–3 maximum-boundary tests ending each subtask.
7. Valid zero/no-solution edge cases when naturally applicable.

## Sample reservation

All original samples remain byte-for-byte unchanged in statement artifacts. For ordinary suites they are first in the scored suite; for `TEST_LEVEL_FIXED` they are included only when one exactly matches a scored slot.

## Subtasks

The subtask count is dynamic. A subtask is meaningful only when it defines a non-trivial algorithmic/structural capability boundary. Do not create arbitrary subtasks solely to manufacture more groups.

When possible:

```text
ST1 ⊆ ST2 ⊆ ... ⊆ FULL
```

and size/value maxima should not overlap the minimum of the next subtask when the problem naturally supports such nesting.

## End-of-subtask boundary rule

Each subtask ends with approximately 2–3 maximum-boundary tests where feasible. These tests must reach the meaningful maximum limits of that subtask and vary structure when possible.

## Test families

Derive families from the actual problem, including only those that are relevant:

- minimal/basic
- boundary
- small/brute
- monotone/reverse
- duplicate-heavy
- sparse/dense
- graph shape extremes
- special mathematical structures
- adversarial constructions
- overflow-sensitive values
- maximum constraints
- complexity worst cases
- wrong-solution targeted killers

## Answer diversity & Output distribution statistics

Answers must come from the verified reference/oracle. Never manually alter or fabricate outputs.

- **Statistical Distribution Audit**: Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `docs/MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration.
- **Spectrum Diversity & Anti-O(1)**: The output distribution must exhibit broad spread across the valid output domain (some small, some medium, some large, boundary extremes, and a small fraction of valid zero/no-solution cases when applicable). Avoid generating testsets where answers overwhelmingly cluster on a constant value (e.g., all 0, all -1, all 1), which could permit trivial constant/$O(1)$ guessing solutions to pass.
- **Generator Modification & Regeneration Loop**: Reject weak generated files, modify generator parameters/logic and regenerate from source; rebuild the candidate pool when logic changes. Recompute the full final audit and kill matrix after replacements. Never edit outputs.

## Selection

Think of candidate selection as a set-cover problem over:

- sample preservation
- subtask separation
- boundary coverage
- structural coverage
- wrong-solution kills
- performance stress
- answer diversity
- redundancy reduction

Correctness is a hard constraint, not a score bonus. In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`. Optimize the weakest file first, then universal kills, using [survivor-guided generation](DISTRIBUTED_KILLER_TESTS.md).


## Requested difficulty mode

Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation. Principal MAX stress cases must reach each subtask's effective maximum limits, with special/edge cases retained. Keep samples first in ordinary suites; TEST_LEVEL_FIXED preserves exact scored slots. See [difficulty modes](DIFFICULTY_MODES.md).


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
