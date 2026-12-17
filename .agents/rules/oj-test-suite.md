---
trigger: always_on
description: "Always-on requirements for dynamic optimal final tests, subtasks, boundary cases and answer diversity."
---
# OJ Test Suite Requirements

- Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.
- In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

- Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10. Cover all subtasks and essential test families.
- Samples are immutable; ordinary suites place samples first, fixed scoring uses only matching official slots.
- Every subtask ends with approximately 2–3 maximum-boundary tests whenever feasible.
- Subtask count is dynamic.
- Prefer nested subtasks when natural; structural subtasks are allowed when they create real capability boundaries.
- Brute/reference differential testing is required where practical.
- Wrong-solution survival must be measured and targeted.
- Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.
- Include a small fraction of valid zero/no-solution cases when naturally applicable.
- Problem score: when importing via Polygon package, problem score equals the points specified in the problem statement; if not specified, default to 1 point (1đ).
- All test inputs and outputs must strictly conform to problem format with zero trailing spaces, no redundant blank lines, and exactly one trailing newline at EOF.
