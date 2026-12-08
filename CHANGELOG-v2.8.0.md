# Changelog

## v2.8.0

- Added `TEST_LEVEL_FIXED` for problems with exact per-test counts, explicit ordered test matrices, per-test points/time limits, or test-level score formulas.
- Established precedence: fixed test-level scoring overrides the 100-test percentage/subtask allocation policy and all generic suite expansion rules.
- Defined sample behavior: preserve samples in statement artifacts, but include them in the scored Polygon/Themis sequence only when they match an explicit official scored slot; never append an extra sample test.
- Added exact per-test scorer auditing for judge reference values (`RGK`), contestant values (`RTS`), awarded percentages and points, including branch and division-by-zero validation.
- Separated statement-defined contestant/reference/mutant time limits from the 1-second protected limit for internal helper tooling.
- Updated prompts, skills, rules, verifier, checklists, report templates, schemas, workflow and package contracts.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
