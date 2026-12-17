# Failure, Recovery and Batch Policy

## Never stop early

Do not pause for user approval. Repair ordinary failures automatically and continue.

Recovery pattern:

```text
FAIL -> CLASSIFY -> DIAGNOSE -> FIX SOURCE -> REGENERATE -> REVALIDATE -> CONTINUE
```

Typical recoverable failures include compile errors, invalid generated inputs, brute/reference mismatch, weak wrong-solution coverage, weak stress cases, packaging mistakes and low answer diversity.

## MAX quality recovery

MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`.
Audit each logical output file and the aggregate suite under `docs/MAX_QUALITY_GATE.md`: reject all-YES/all-NO multi-answer generated files when both outcomes can legally coexist; require 10%-90% each for t >= 10 when attainable, with only evidenced mandatory exceptions. Regenerate from source, never edit answers.
In MAX, expand a thin or duplicate-heavy target pool and rerun the full matrix. Target each surviving approach on files below 100%. Reject any file below 95% without a proven ceiling and documented best legal alternative. Unresolved suite survivors, missing evidence or weak output after reasonable regeneration block PASS. Preserve official slots and report the exact blocker.

## FAIL condition

If abnormal behavior remains after all reasonable automated recovery strategies, write the literal word:

```text
FAIL
```

into the problem's final report. Explain the blocking condition, attempted recoveries and exact last known state. Do not fabricate a package.

## Batch mode

When multiple problems are present:

```text
problem A -> success -> package
problem B -> FAIL -> report -> SKIP
problem C -> continue
```

One failed problem must not stop the remaining problems.
