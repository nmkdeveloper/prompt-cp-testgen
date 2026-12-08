# Test-Level Scoring and Fixed Test Matrices

## Purpose and precedence

Some problems do not award points by subtasks. Detect `TEST_LEVEL_FIXED` when the statement explicitly fixes the number of scored tests together with per-test scoring/points, provides an ordered per-test parameter/result matrix, or defines a custom score formula evaluated independently for each test. A per-test runtime limit by itself is ordinary and does **not** trigger this mode; it must still be honored in either mode.

`TEST_LEVEL_FIXED` has higher priority than percentage-based subtask allocation, dynamic test-count optimization, `AUTO`/`MAX` suite expansion, generic sample-first insertion, and the default 100-test baseline. Do not apply subtask percentages to such a problem unless the statement separately and explicitly defines both systems and explains how they interact. Do not synthesize subtasks merely to allocate tests.

## Extract the official test contract

Read the entire scoring section and record, without reinterpretation:

- exact official testcase count;
- per-test time limit and memory limit, when stated;
- maximum points per test and total maximum problem points;
- every enumerated test row, its order, all listed parameter values, and any judge/reference value shown beside it;
- definitions of judge-side `RGK`, contestant-side `RTS`, and every branch of the scoring formula;
- rounding, clamping, tolerances, and any other score-combination rule stated by the problem.

For a table such as `(p1,p2):RGK` (for example, `(10,2):4`), preserve the tuple and the value after the colon as separate metadata fields. Treat each listed tuple as one official test slot in source order. Do not assume `RGK` is the program's expected stdout: determine from the statement/checker whether it is a judge-side reference metric, an output value, or another quantity. Never replace a listed value with a guessed value.

If the statement enumerates exactly 12 scored tests, the final scored suite must contain exactly 12 tests in the listed order. If it specifies 10 seconds per test, set the contestant/problem test time limit to 10 seconds (10000 ms) in the generated package and use that limit for contestant/reference/mutant test execution and benchmark comparisons, regardless of whether the test-count mode is fixed. The 1 GiB / 1-second protected limit remains in force for the agent's helper tools, generators, validators and orchestration code; it must not silently shorten a statement-defined contestant time limit.

When the statement gives a fixed scored count but no explicit row-by-row matrix, generate exactly that count of final scored tests and satisfy all stated per-test constraints. When it supplies an ordered row-by-row matrix, generate one final test for each row, preserve row order and all values, and do not append generic special, sample, killer, or MAX tests as extra scored cases. Improve coverage within the available slots only.

## Per-test score calculation

Transcribe the exact scoring formula into a local scorer/audit routine and test every branch against hand-constructed `RGK`/`RTS` pairs. Keep the formula symbolic and numerically faithful; do not simplify away conditions, clamp differently, change exponents, or use a different denominator.

For a scoring rule of this form:

- if `RGK > 0`, the awarded percentage is `100% * min(1, (RGK / RTS)^2)`;
- if `RGK = 0` and `RTS = 0`, the awarded percentage is `100%`;
- if `RGK = 0` and `RTS != 0`, the awarded percentage is `50% * max(0, 1 - RTS / N)`.

Apply the branches exactly as written in the source. In the `RGK > 0` branch, `RTS = 0` makes the displayed ratio undefined; do not silently divide by zero or invent a result. Inspect the official checker/scorer or authoritative clarification and implement its actual defined behavior. If it cannot be established, record the scoring audit as unresolved and do not claim a verified scoring implementation.

Convert the awarded percentage to points using the stated per-test maximum. For example, with 0.5 maximum points per test and 12 tests, the maximum total is 6 points. Sum per-test scores only according to the source's aggregation rule.

Run the verified reference/oracle through every final test and confirm all listed judge/reference values. Also run targeted scorer checks for each branch (positive judge reference, zero reference with zero contestant value, zero reference with positive contestant value, clamp-to-zero, and full-score cases as applicable). Record expected judge value, observed judge value, contestant value, computed percentage, and awarded points per test.

## Samples under a fixed scored matrix

Original sample material is always immutable in the reconstructed statement and standalone statement Markdown. Do not alter, delete, rewrite, or reorder sample examples in statement artifacts.

However, a sample is **not automatically an extra scored testcase**. When the statement defines an exact scored matrix/count, include a sample in the Polygon/Themis scored test sequence only if it matches one of the explicitly defined scored slots according to all parameters that identify that slot. Reuse that slot; do not duplicate the sample or add an extra test. If no sample matches a scored slot, omit it from the scored `.in/.out` sequence. Do not add a 13th sample test to a 12-test problem.

Where the target importer requires statement sample metadata, preserve the original sample in the statement/sample metadata area without treating it as an additional scored test. Use only importer-supported package scoring constructs for fractional/per-test points; validate them through the read-only importer contract. If the target importer cannot faithfully represent the stated scoring, report that incompatibility rather than flattening or approximating the score. Keep statement samples and scored test files as distinct concepts in the report and verifier. For ordinary problems without `TEST_LEVEL_FIXED`, the existing sample-preservation and percentage-allocation policy continues to apply.

## Interaction with difficulty modes and coverage

`MAX` never changes the official fixed testcase count. For a fixed matrix, maximize stress within each listed slot's legal parameters; do not add extra maximum tests. If the fixed matrix itself names parameter values, those values are authoritative and must not be increased. Retain special-case, brute-force, adversarial and performance coverage through the available slots; document any coverage that cannot fit rather than changing the official count.

## Required report fields

The final report must state:

- `scoring_mode: TEST_LEVEL_FIXED`;
- exact official and generated testcase counts (they must match);
- per-test time limit, per-test maximum points and total maximum points;
- ordered matrix rows and preserved judge/reference values;
- sample count in the statement, sample count matched to scored slots, and samples omitted from the scored sequence with reasons;
- exact score formula and branch-by-branch scorer audit;
- per-test reference/scoring verification and total awarded points for the reference solution;
- any unresolved scorer semantics or coverage limitations.

The percentage-based subtask test-count rule remains the fallback only when no fixed test-level scoring contract is present.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
