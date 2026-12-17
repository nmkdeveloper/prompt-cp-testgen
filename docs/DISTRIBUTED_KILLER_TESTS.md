# Distributed Killer Tests

## Goal

Build files that the verified reference passes and as many realistic wrong or slow programs as possible fail. Count confirmed WA, TLE, RE, MLE, other genuine contestant failures and official loss of credit.

## Distribution rule

- Distribute killers throughout the suite and across relevant subtasks.
- Include structural traps and target required small and special cases within their legal domains.
- Preserve fixed scoring slots, ordinary sample-first ordering and applicable max-boundary endings.

## Per-wrong-solution requirement

In MAX, defeat every distinct registered target on the final scored non-sample suite. Include supplied programs, generated variants and cheap baselines. Require a MAX-scale kill for each MAX-exposable defect. A suite survivor or missing verdict blocks PASS.

## Universal killers

A universal file defeats every target with the verified reference passing. In MAX, require at least 95% on each scored non-sample file whenever possible, and prefer 100%. The [MAX quality gate](MAX_QUALITY_GATE.md) defines the fixed denominator and evidence required for exceptions. Independently cover every target somewhere in the suite.

## Survivor-guided generation

1. Freeze the diverse WA/TLE pool before ranking. For each slot, generate different legal shapes, run the validator and verified oracle, check output diversity, then execute the full pool serially. Store the set of failing IDs for each candidate.
2. Start with high-coverage candidates. Inspect every surviving implementation. Derive a counterexample from its assumptions or a worst-case input for its expensive path. Vary seeds, ordering, ties, value extremes, repeated operations and structural parameters as appropriate.
3. When the format allows multiple cases, combine complementary triggers within one file under all total-size bounds. For a single instance, embed compatible structures or vary the construction to activate several defects at once. Keep the slot's effective maximum whenever possible. Regenerate from source and run the combined input from scratch. Failures on separate inputs do not establish a combined verdict.
4. Prioritize replacements for the weakest files. Preserve validity, required coverage, diversity, scoring and every unique suite/MAX-scale kill. Try coordinated swaps or regenerate when a replacement would lose one. Among feasible selections, maximize the weakest file's kill count, then the number of universal files, then total kills and structural variety. Avoid duplicate inputs.
5. Repeat for remaining survivors even above 95%. Log comparisons, seeds, gains, constraints and stopping reasons. Recheck the complete final matrix after selection or replacement. A plateau alone cannot waive the 95% requirement.

## Hitting-set objective

Use a hitting set for residual coverage after enforcing the per-file gate. For example, let every file below also kill the same 132 targets. The list shows the additional kills among eight remaining targets, so even the weakest file kills 133/140 (95%).

| File | Additional targets killed | Total failures |
|---|---|---|
| T17 | W01, W04, W07 | 135/140 |
| T29 | W02, W03 | 134/140 |
| T44 | W05, W07, W08 | 135/140 |
| T63 | W06 | 133/140 |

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
