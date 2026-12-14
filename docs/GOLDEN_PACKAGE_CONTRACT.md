# Golden Package Contract

This is a lightweight, problem-agnostic contract extracted from the user-supplied Polygon Full Package sample. It describes structure and relationships, not problem-specific content.

## Observed root categories

```text
problem.xml
check.cpp / check.exe (when mirrored)
doall.sh / doall.bat
wipe.sh / wipe.bat
files/
statements/
statement-sections/
solutions/
stresses/
scripts/
tests/
tags
```

## Observed `problem.xml` relationships

The sample uses relationships for:

- `<names>` / language-specific names
- `<statements>` and optional `<tutorials>`
- `<judging>` → `<testset>` → `<test-count>` / path patterns / `<tests>`
- `<files>` → resources / attachments / executables
- `<assets>` → checker / validators / solutions
- `<properties>`
- `<stresses>`
- `<tags>`

The verifier should validate all paths referenced by these relationships when those elements occur in the target package.

## Observed test layout

The golden sample uses `%02d` for the primary input/answer path patterns and stores tests as paired files such as:

```text
tests/01
tests/01.a
...
tests/36
tests/36.a
```

The workflow dynamically calculates the optimal number of final tests on success (covering all subtasks and essential test types), so the target package should use the same contiguous `%02d` convention for `01` through `NN` unless verified target syntax requires another equivalent pattern.

## Observed statement layout

The sample contains source, HTML and PDF statement artifacts plus `statement-sections`. The generated target defaults to exactly two languages:

```text
english
vietnamese
```

When a target problem requires a tutorial, properties JSON, examples, or specific statement sections, generate them consistently across the configured languages. Do not copy the sample's Russian language merely because the golden sample uses it.

## Observed testlib layout

The sample stores `files/testlib.h` and testlib-based checker/validator sources under `files/`. When testlib is used, the target package should include the actual header needed by the generated package and the C++ sources must use:

```cpp
#include "testlib.h"
```

## Observed checker/validator test suites

The sample includes:

```text
files/tests/checker-tests/
files/tests/validator-tests/
```

When checker/validator self-tests are used, the verifier must execute and confirm their declared outcomes.

## Observed solutions/stresses

The sample has a `solutions/` directory with source/binary/`.desc` artifacts and a `stresses/` directory referenced by `problem.xml`. Include these only when the target package actually uses them.

## Golden principle

Copy structure, not content. Never copy the golden problem's samples, answers, constraints, checker logic, generators, tags, or solutions into another problem.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.

## MAX quality gate before publication

MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`.
Keep internal audit artifacts outside the final ZIPs; the package answer bytes must match the audited outputs.
