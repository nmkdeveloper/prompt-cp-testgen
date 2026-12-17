# Decision Tree

## Statement source

- PDF/image/text supplied -> reconstruct `problem.md` first.
- Multiple conflicting sources -> investigate; never silently rewrite samples.

## Reference

- Supplied AC/official/reference -> verify first, then reuse.
- Brute available -> determine safe domain and differential-test.
- No reliable reference -> derive independently, cross-check where practical.

## Subtasks

- Useful supplied subtasks -> preserve/audit.
- No useful subtasks -> design a dynamic number.
- Nested restrictions natural -> prefer a ladder.
- Structural distinction is more meaningful -> use structural subtask.

## Test generation

- Generate a large candidate pool.
- Reserve immutable samples first.
- Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.
- Reserve max-boundary tests for the end of each subtask where scoring allows.
- Use brute on safe small cases.
- In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.
- Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`.
- Benchmark worst-case structures.
- Dynamically calculate and select optimal final tests (covering all subtasks and test types).

## Packaging

- Package both Polygon Full Package ZIP and standard Themis Package ZIP (`<problemname>/TEST[ID]/<problemname>.<ext>`).
- Verify both packages with offline-package-verifier before release.

## Failure

- Recover automatically when reasonable.
- Never manually patch generated files.
- If unrecoverable -> `FAIL`, detailed report, skip in batch mode.
