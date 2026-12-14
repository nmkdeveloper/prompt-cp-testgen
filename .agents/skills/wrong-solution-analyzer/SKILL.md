---
name: wrong-solution-analyzer
description: Executes supplied wrong solutions and meaningful mutants, measures survival profiles across tests and subtasks, and identifies missing killer cases.
---
# Wrong Solution Analyzer

Compile and run every supplied wrong solution, generate meaningful problem-specific mutants and execute constant/cheap-heuristic baselines. Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, require 100% executed final non-sample suite kill coverage of registered meaningful wrong targets, including supplied code, generated mutants, constant and cheap-heuristic baselines, plus a final MAX-scale killer for every MAX-exposable defect. Use actual checker/scorer and problem limits; partial-scoring targets must lose full score. Report the complete verdict matrix, killed/total, survivors and MAX-only coverage. A compile error, skipped run or infrastructure failure is not a kill. Any unresolved survivor blocks PASS. Enforce `docs/MAX_QUALITY_GATE.md`.

Record for each solution:
- passed/failed test counts
- subtask survival profile
- suspected bug class
- killer tests

Any registered MAX survivor or unresolved target triggers regeneration; no PASS until the final gate is verified.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. Any executable work must use the agent-generated, OS-adapted protected toolchain with statement-defined contestant limits (fallback 1 second/1 GiB where unspecified); internal helpers retain their protected limits. Prefer C++ for executable components.
