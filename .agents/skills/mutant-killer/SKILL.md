---
name: mutant-killer
description: Generates targeted counterexamples for surviving wrong solution classes and closes test-suite blind spots through iterative kill-and-regenerate loops.
---
# Mutant Killer

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

For each surviving target on each file, even if already killed elsewhere in the suite:
1. Analyze the behavior on passed and failed tests.
2. Infer the missing distinction.
3. Construct a targeted candidate input.
4. Validate it.
5. Run reference/brute where applicable.
6. Run the target and then the full pool. Confirm TLE with a repeat using the official per-file limit.
7. Keep it if it kills the target and adds coverage; ensure the final file passes the output quality gate and is at effective MAX scale when the defect is MAX-exposable.

Do not modify existing `.in/.out` artifacts manually.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. Any executable work must use the agent-generated, OS-adapted protected toolchain with the statement-defined contestant limits (fallback 1 second/1 GiB where unspecified); internal helpers retain their protected limits. Prefer C++ for executable components.


## Universal and distributed killer search

Follow `docs/DISTRIBUTED_KILLER_TESTS.md`. Combine complementary WA triggers and worst-case workloads within legal bounds. Regenerate and measure the complete file. Never infer a union of verdicts. Start with the weakest files and seek universal kills even after 95%. Preserve unique kills through coordinated swaps. Use a distributed hitting set for any remaining suite survivors. Record every proven constraint that prevents the minimum and the strongest verified alternative.
