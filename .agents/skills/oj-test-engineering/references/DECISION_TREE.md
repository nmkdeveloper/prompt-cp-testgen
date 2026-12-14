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
- In MAX, require 100% executed final non-sample suite kill coverage of registered meaningful wrong targets, including supplied code, generated mutants, constant and cheap-heuristic baselines, plus a final MAX-scale killer for every MAX-exposable defect. Use actual checker/scorer and problem limits; partial-scoring targets must lose full score. Report the complete verdict matrix, killed/total, survivors and MAX-only coverage. A compile error, skipped run or infrastructure failure is not a kill. Any unresolved survivor blocks PASS. Enforce `docs/MAX_QUALITY_GATE.md`.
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
