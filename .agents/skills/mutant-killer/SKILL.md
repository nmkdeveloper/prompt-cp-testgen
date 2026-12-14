---
name: mutant-killer
description: Generates targeted counterexamples for surviving wrong solution classes and closes test-suite blind spots through iterative kill-and-regenerate loops.
---
# Mutant Killer

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, require 100% executed final non-sample suite kill coverage of registered meaningful wrong targets, including supplied code, generated mutants, constant and cheap-heuristic baselines, plus a final MAX-scale killer for every MAX-exposable defect. Use actual checker/scorer and problem limits; partial-scoring targets must lose full score. Report the complete verdict matrix, killed/total, survivors and MAX-only coverage. A compile error, skipped run or infrastructure failure is not a kill. Any unresolved survivor blocks PASS. Enforce `docs/MAX_QUALITY_GATE.md`.

For each meaningful surviving wrong solution:
1. Analyze the behavior on passed and failed tests.
2. Infer the missing distinction.
3. Construct a targeted candidate input.
4. Validate it.
5. Run reference/brute where applicable.
6. Run the target wrong solution.
7. Keep it if it kills the target and adds coverage; ensure the final file passes the output quality gate and is at effective MAX scale when the defect is MAX-exposable.

Do not modify existing `.in/.out` artifacts manually.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. Any executable work must use the agent-generated, OS-adapted protected toolchain with the statement-defined contestant limits (fallback 1 second/1 GiB where unspecified); internal helpers retain their protected limits. Prefer C++ for executable components.


## Universal and distributed killer search

The goal is not merely to maximize the number of mutants killed somewhere in the suite. Search for compact specialized inputs with strong discriminatory power.

Priorities:

1. Find inputs where the verified reference is AC and every known wrong solution is non-AC.
2. If impossible, find a distributed hitting set that covers every meaningful target; in MAX this is mandatory before PASS.
3. Spread those tests across test IDs and relevant subtasks instead of clustering all killers at the end.

Accepted wrong-solution failure outcomes are WA, TLE, and RE. Any unexpected AC must trigger counterexample search.
