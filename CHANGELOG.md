# Changelog

## v2.9.0

- Expand the distinct WA/TLE pool (20+ generated approaches where feasible). Require 95% per non-sample scored file in MAX, seek 100%, and independently verify any unavoidable shortfall.
- MAX is now the default; AUTO requires an explicit request.
- Enforced 100% measured final-suite wrong-target coverage in MAX, with maximum-scale evidence, constant/cheap-heuristic baselines, a final verdict matrix and fail-closed regeneration.
- Added per-file logical answer statistics and rejection of all-YES/all-NO multi-answer files when both outcomes are legal; no blanket boolean exemption.
- Preserved fixed scored slots, subtask bounds, immutable samples, special cases and verified reference outputs.
- Synchronized prompts, agent rules, verifier, report/metadata and workflow with the new quality gate.

## v2.8.0

- Added `TEST_LEVEL_FIXED` for problems with exact per-test counts, explicit ordered test matrices, per-test points/time limits, or test-level score formulas.
- Established precedence: fixed test-level scoring overrides the 100-test percentage/subtask allocation policy and all generic suite expansion rules.
- Defined sample behavior: preserve samples in statement artifacts, but include them in the scored Polygon/Themis sequence only when they match an explicit official scored slot; never append an extra sample test.
- Added exact per-test scorer auditing for judge reference values (`RGK`), contestant values (`RTS`), awarded percentages and points, including branch and division-by-zero validation.
- Separated statement-defined contestant/reference/mutant time limits from the 1-second protected limit for internal helper tooling.
- Updated prompts, skills, rules, verifier, checklists, report templates, schemas, workflow and package contracts.

# Changelog

## v2.7.0

- Replaced the old dynamically optimized/multiple-of-10 testcase count policy with percentage-based allocation.
- On a 100%-score problem, 1 percentage point maps to 1 testcase: a 10% subtask receives 10 tests, 20% receives 20, and the total is 100.
- Added proportional normalization, deterministic rounding, sample preservation/counting, coverage-over-budget exceptions, and per-subtask allocation reporting.
- Special cases, brute-verified cases, wrong-solution killers and max-boundary tests are planned within each subtask's test budget.
- Updated README, prompt, AGENTS, skills, rules, workflow, verifier, package contracts, checklist and report template to remove the previous independent multiple-of-10 requirement.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
