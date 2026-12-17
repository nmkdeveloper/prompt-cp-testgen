---
name: wrong-solution-analyzer
description: Executes supplied wrong solutions and meaningful mutants, measures survival profiles across tests and subtasks, and identifies missing killer cases.
---
# Wrong Solution Analyzer

Compile and run every supplied wrong solution, generate meaningful problem-specific mutants and execute constant/cheap-heuristic baselines. Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

Map plausible wrong algorithms, near-correct variants and genuine complexity bottlenecks by family. Include several independent WA and TLE approaches when possible. Verify slow variants on small inputs. Reject cosmetic duplicates, sleeps, forced crashes and malformed-output padding. Log original sources, aliases, hypotheses, discarded variants and any gaps in `target_pool_audit`. Reconfirm TLE under identical judge limits with a passing reference.

Record for each solution:
- passed/failed test counts
- subtask survival profile
- suspected bug class
- killer tests

Record the complete target-by-file table. For each file report distinct failures / full pool, exact threshold result, survivors and observed WA/TLE counts. Feed every survivor back into construction. Any registered MAX suite survivor or unresolved target triggers regeneration; no PASS until the final gate is verified.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. Any executable work must use the agent-generated, OS-adapted protected toolchain with statement-defined contestant limits (fallback 1 second/1 GiB where unspecified); internal helpers retain their protected limits. Prefer C++ for executable components.
