---
name: test-auditor
description: Performs the final correctness, integrity, coverage, answer-diversity, benchmark and artifact audit before Polygon packaging.
---
# Test Auditor

Verify:
- Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.
- Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10.
- samples unchanged; scored sample placement obeys active scoring mode
- all tests pass validator
- reference passes all tests
- brute/reference agree wherever applicable
- subtask boundary tests exist where feasible
- In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.
- Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.
- Independently recompute per-file statistics from packaged output bytes and verify final verdict evidence against the selected file hashes.
- problem score equals statement points or 1đ default
- benchmark requirements completed where applicable
- generated artifacts were not manually edited
- strict I/O whitespace formatting: zero trailing spaces on any line, zero redundant blank lines, and exactly one terminating newline (`\n`) at EOF across all test inputs and outputs
- LaTeX math subscript escaping: all math subscripts escape underscores (`$s\_1$`, `$a\_i$`, `$dp\_{i, j}$` instead of `$s_1$`), zero disallowed characters, Unicode NFC normalized
- both Polygon and Themis packages staged and verified (Themis structure: `<problemname>/TEST[ID]/<problemname>.<ext>` matching Polygon test contents byte-for-byte)

Write findings incrementally to logs, invoke the offline-package-verifier, and summarize the complete verification matrix in `work/<problem-id>/report.md`. Do not declare PASS from structural inspection alone.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. All code, compiled binaries, logs, and packages must reside strictly inside `work/<problem-id>/`. Any executable work must use the agent-generated, OS-adapted protected toolchain with separate helper and official contestant limits per `config/execution-limits.yaml`. Prefer C++ for executable components.


Generated testcase integrity: never edit `.in`, `.out`, or sample artifacts directly. Any correction must modify the generator/oracle/source and regenerate.
