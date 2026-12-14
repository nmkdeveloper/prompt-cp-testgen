# Distributed Killer Tests

## Goal

The final test suite must contain specialized tests that cause known wrong solutions to receive a non-AC verdict while the verified intended/reference solution receives AC.

Accepted wrong-solution outcomes:

- WA
- TLE
- RE

## Distribution rule

Do not put all killer tests in one contiguous block such as at the end of the test set.

Instead:

- distribute killers across different subtasks;
- place some killers among small/medium tests;
- place some among structural/adversarial tests;
- preserve sample-first ordering;
- preserve the max-boundary tests at the end of every subtask.

The final selection algorithm should treat killer tests as hard constraints on the final test set, not merely as an optional category.

## Per-wrong-solution requirement

In MAX mode, require an executed final non-sample suite kill rate of 100% for all registered meaningful supplied/generated wrong targets (including constant/cheap-heuristic baselines), plus a MAX-scale killer for each MAX-exposable defect. Every survivor or missing result blocks PASS. Use actual checker verdicts and official scoring; prefer universal killers, otherwise a distributed hitting set. Enforce `docs/MAX_QUALITY_GATE.md`.

A useful killer satisfies:

```text
verified reference → AC
wrong solution → WA/TLE/RE
```

The exact wrong verdict should be recorded when deterministic.

## Universal killers

Search for inputs on which:

```text
reference → AC
W01 → non-AC
W02 → non-AC
W03 → non-AC
...
```

These are valuable because one test can eliminate many wrong solutions.

Do not require a universal killer to exist. If none exists, construct a distributed hitting set covering 100% of registered meaningful targets in MAX.

## Hitting-set objective

A final set of killer tests should cover all meaningful wrong solutions with as few redundant tests as practical.

Example:

```text
T17 → kills W01 W04 W07
T29 → kills W02 W03
T44 → kills W05 W07 W08
T63 → kills W06
```

## Never prove by inspection

A killer is valid only after execution. The agent must not claim that a test kills a wrong solution merely because the failure seems obvious from source inspection.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
