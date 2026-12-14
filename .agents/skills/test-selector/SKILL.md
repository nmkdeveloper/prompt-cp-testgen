---
name: test-selector
description: Selects an optimal, reasonable number of final tests from a verified candidate pool (covering all subtasks and essential test types) using coverage, subtask boundaries, wrong-solution kills, stress value, answer diversity and redundancy reduction.
---
# Test Selector

Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10. Cover all subtasks and essential test families.

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, require 100% executed final non-sample suite kill coverage of registered meaningful wrong targets, including supplied code, generated mutants, constant and cheap-heuristic baselines, plus a final MAX-scale killer for every MAX-exposable defect. Use actual checker/scorer and problem limits; partial-scoring targets must lose full score. Report the complete verdict matrix, killed/total, survivors and MAX-only coverage. A compile error, skipped run or infrastructure failure is not a kill. Any unresolved survivor blocks PASS. Enforce `docs/MAX_QUALITY_GATE.md`.

Hard priorities (all applicable quality gates are hard requirements):
1. correctness
2. preserved samples
3. subtask separation and maximum-boundary requirements
4. wrong-solution killing
5. structural/constraint/performance coverage
6. answer diversity & output distribution statistics
7. redundancy reduction

## Output Distribution Statistics & Regeneration Loop
Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.
Recompute the final target matrix after any replacement; fail if a required gate cannot be resolved.

Samples remain immutable; ordinary suites place them first, fixed scoring uses matching official slots only. Where feasible, place multiple meaningful maximum-boundary tests at the end of each subtask.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. All code and test generation artifacts must reside strictly inside `work/<problem-id>/`. Any executable work must use the agent-generated, OS-adapted protected toolchain with 1 GiB RAM and 1 second limits. Prefer C++ for executable components.


Generated testcase integrity: never edit `.in`, `.out`, or sample artifacts directly. All test inputs and outputs must adhere strictly to statement formatting with zero trailing spaces, zero redundant blank lines, and exactly one terminating newline at EOF. Any correction must modify the generator/oracle/source and regenerate.
