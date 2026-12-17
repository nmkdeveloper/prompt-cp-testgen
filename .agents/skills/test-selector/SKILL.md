---
name: test-selector
description: Selects an optimal, reasonable number of final tests from a verified candidate pool (covering all subtasks and essential test types) using coverage, subtask boundaries, wrong-solution kills, stress value, answer diversity and redundancy reduction.
---
# Test Selector

Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10. Cover all subtasks and essential test families.

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

Hard priorities (all applicable quality gates are hard requirements):
1. correctness
2. preserved samples
3. subtask separation and maximum-boundary requirements
4. per-file kill rate, complete suite coverage and MAX-scale evidence
5. structural/constraint/performance coverage
6. answer diversity & output distribution statistics
7. redundancy reduction

Use the frozen pool and exact integer comparison `100 * killed >= 95 * total` for each MAX file. Follow `docs/DISTRIBUTED_KILLER_TESTS.md` to strengthen the weakest files, maximize universal killers and preserve sole witnesses via coordinated swaps. Keep lower-rate files only with a verified ceiling below 95% and documented search evidence.

## Output Distribution Statistics & Regeneration Loop
Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.
Recompute the final target matrix after any replacement; fail if a required gate cannot be resolved.

Samples remain immutable; ordinary suites place them first, fixed scoring uses matching official slots only. Where feasible, place multiple meaningful maximum-boundary tests at the end of each subtask.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. All code and test generation artifacts must reside strictly inside `work/<problem-id>/`. Any executable work must use the agent-generated, OS-adapted protected toolchain with separate helper and official contestant limits per `config/execution-limits.yaml`. Prefer C++ for executable components.


Generated testcase integrity: never edit `.in`, `.out`, or sample artifacts directly. All test inputs and outputs must adhere strictly to statement formatting with zero trailing spaces, zero redundant blank lines, and exactly one terminating newline at EOF. Any correction must modify the generator/oracle/source and regenerate.
