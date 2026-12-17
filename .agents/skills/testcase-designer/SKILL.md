---
name: testcase-designer
description: Designs reproducible competitive-programming test families and large candidate pools, balancing boundary, structural, adversarial, performance and wrong-solution coverage.
---
# Testcase Designer

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

Generate far more than 100 candidates when useful. Derive families from the actual problem instead of applying a blind fixed list.

Use testlib-based C++ generators when appropriate. Generators must be deterministic/reproducible by seed and parameters.

Candidate roles may include minimal, boundary, brute-small, structural, adversarial, maximum, stress and wrong-solution killer cases.

## Output Spectrum Diversity & Anti-O(1) Design
- Design generator parameters and probability distributions so generated testcases yield broad spectrum diversity across valid outputs (some small, some medium, some large, boundary extremes, and a small fraction of valid zero/no-solution outputs when applicable).
- Avoid generating tests that overwhelmingly produce identical answers (e.g. all 0, all -1, all 1, or constant values), preventing trivial constant / $O(1)$ guess algorithms from passing.
- Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.

Never manually edit generated test data. Fix the generator and regenerate instead.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. All code, generator sources, binaries, and test artifacts must be located strictly inside `work/<problem-id>/`. Any executable work must use the agent-generated, OS-adapted protected toolchain with statement-defined solution and mutant limits (fallback 1000 ms and 1 GiB) and a separately calibrated generator limit. Prefer C++ for executable components.


## Specialized and distributed killer tests

Do not reserve one contiguous range of final test IDs solely for wrong-solution killers.

Distribute killers throughout the suite and relevant subtasks. Combine traps and performance stresses in the same file, including max-boundary files, where legal. Preserve fixed slots and all required boundary positions.

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

For every meaningful wrong solution, create an executed counterexample that causes one of:

- WA
- TLE
- RE, MLE or other verified failure, including official score loss

while the verified reference solution receives AC under the protected execution contract.

Follow `docs/DISTRIBUTED_KILLER_TESTS.md`. Re-execute every target on merged inputs before counting any kill.

A test counts as a killer only after execution confirms the required verdicts. Do not infer verdicts without running the programs.


## Strict I/O Formatting & Whitespace Hygiene

Generators and test-design scripts must produce test data conforming strictly to the problem statement format:
- **Zero trailing whitespace**: absolutely NO trailing spaces (` `) or trailing tabs (`\t`) on any line.
- **Zero redundant newlines**: absolutely NO consecutive newline characters (`\n\n`) and NO trailing blank lines.
- **Exact single newline at EOF**: every input file must end with exactly one standard newline (`\n`).
- **Clean output formatting in loops**: C++ generator loops must output delimiters cleanly without dangling spaces before `\n` (e.g. `for (int i = 0; i < n; ++i) cout << a[i] << (i + 1 == n ? '\n' : ' ');`).


## I/O contract — immutable

The original I/O mechanism is part of the problem specification. Never convert file I/O to stdin/stdout or vice versa. Preserve exact input/output filenames and case. Preserve `problem.xml` judging `input-file`/`output-file` values and `problem-properties.json` `inputFile`/`outputFile` values. If standard I/O is specified, do not invent filenames. If file I/O is specified, generated solution/brute/benchmark/protected execution must use the exact filenames. Any mismatch requires a source-level fix and regeneration.

## Bilingual tutorial — required

The successful default package contains both English and Vietnamese tutorials whenever tutorials are supported. Preserve supplied tutorial text in its source language and faithfully translate the missing default language. Keep problem.xml, tutorial files and problem-properties.json synchronized.
