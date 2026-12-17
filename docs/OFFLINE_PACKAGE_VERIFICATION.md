# Offline Polygon Package Verification

This workflow verifies a generated Polygon Full Package without relying on Polygon API calls.

## Verification stack

Use the strongest locally available combination:

1. Safe ZIP/archive inspection with Python `zipfile` and filesystem checks.
2. XML parsing with `defusedxml` or `lxml` when available.
3. XML Schema validation with `xmlschema` or `lxml` only when a trusted local XSD is available.
4. JSON Schema validation with `jsonschema` for generated JSON artifacts when a trusted schema exists.
5. Structural comparison against the user-provided golden package.
6. Referential and semantic checks for `problem.xml` and package contents.
7. Native compile/runtime checks using the agent-generated protected runner.
8. Testlib validator/checker self-tests.
9. Reference/brute differential testing.
10. Independently recompute per-file and suite answer statistics, verify anti-constant baseline executions and the complete final wrong-target verdict matrix under `docs/MAX_QUALITY_GATE.md`.
    MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`.
    For MAX, independently recompute the `per_file_kill_gate` layer using `docs/MAX_QUALITY_GATE.md`. Check the registry hash, alias proofs, distinct generated WA/TLE approaches and shortfall evidence. Match each non-sample scored ID to one complete row, including small subtasks and fixed slots. Confirm verdicts, repeated timeouts and scorer evidence using the packaged bytes and official limits. Recompute K and N, survivor IDs and `100*K >= 95*N` without rounding. Check all claimed ceilings and best alternatives. Reject missing or duplicate IDs, stale hashes, unverified exceptions or mismatched fields. Separately verify the suite union, MAX-scale witnesses and actual score loss under `max_kill_gate`. Both layers require PASS with evidence.
11. Benchmarking and reproducibility checks.

No single library is authoritative. The strongest result comes from multiple independent layers.

## Python library guidance

The agent should inspect the host before coding the verifier. If these packages are installed, prefer them where appropriate:

- `defusedxml` — safe XML parsing.
- `lxml` — XML/XPath processing and schema validation when an XSD is available.
- `xmlschema` — XSD-driven validation when a trusted XSD is available.
- `jsonschema` — validation of JSON artifacts against a trusted schema.

Do not install or require a package merely to make the verifier appear stronger. If a dependency is missing, use a correct standard-library fallback when possible and record the fallback in the log.

`polyconv` or other conversion/import utilities must not be treated as the authoritative Polygon package validator unless their capabilities have been independently verified for the exact package features being tested.

## Golden package as structural oracle

The supplied sample package is the primary structural reference for target compatibility.

Use it to learn package conventions such as:

```text
problem.xml
check.cpp / check.exe
files/
statements/
statement-sections/
solutions/
stresses/
scripts/
tests/
tags
doall.sh
 doall.bat
wipe.sh
wipe.bat
```

The exact presence of each artifact remains problem-dependent. The verifier must not require files that the target package does not need.

The golden package's problem-specific samples, constraints, checker logic, generator logic, answers and tags are not copied into new problems.

## Recommended verification gate

```text
ZIP SAFE
   ↓
GOLDEN STRUCTURE OK
   ↓
XML / SCHEMA OK
   ↓
ALL REFERENCES RESOLVE
   ↓
SAMPLES IMMUTABLE
   ↓
FINAL TESTS OK
   ↓
TESTLIB / CHECKER / VALIDATOR OK
   ↓
REFERENCE OK
   ↓
BRUTE DIFFERENTIAL OK
   ↓
PER-FILE OUTPUT DIVERSITY PASSED
   ↓
MAX TARGET POOL AND PER-FILE RATES VERIFIED (95% MINIMUM OR PROVEN EXCEPTION, 100% GOAL)
   ↓
FINAL WRONG-TARGET MATRIX VERIFIED (MAX: 100% SUITE COVERAGE)
   ↓
BENCHMARK OK
   ↓
REPRODUCIBILITY OK
   ↓
PACKAGE PASS
```

Any mandatory failure blocks `PASS`.
