# Polygon Golden Package Profile

This document records the structural profile observed from the user-provided reference package and used by `polygon-package-builder`.

The reference package is treated as a **structural golden template**, not as a source of problem-specific data.

## Root-level pattern

Typical root artifacts in the reference package:

```text
problem.xml
check.cpp
check.exe
doall.sh
doall.bat
wipe.sh
wipe.bat
files/
statements/
statement-sections/
solutions/
stresses/
scripts/
tests/
tags
```

Root checker mirrors and binaries are conditional: include them when the target profile uses them.

## Files area

The reference package uses:

```text
files/
├── testlib.h
├── problem.tex
├── tutorial.tex
├── statements.ftl
├── olymp.sty
├── check.cpp
├── check.exe
├── validator.cpp
├── validator.exe
├── generator sources
├── generator binaries
└── tests/
    ├── checker-tests/
    └── validator-tests/
```

For testlib-based C++ files the required include is:

```cpp
#include "testlib.h"
```

The final package should contain the actual `testlib.h` used by the build when the target profile requires testlib.

## Statements

Default languages for generated packages are:

```text
english
vietnamese
```

### Vietnamese Unicode Support (NFC & UTF-8)

All Vietnamese statement files (`statements/vietnamese/`), properties JSON, and XML name tags must fully support Vietnamese characters and diacritics:
- **Encoding**: Strict UTF-8 without BOM.
- **Normalization**: Unicode Normalization Form C (NFC) must be enforced via `unicodedata.normalize('NFC', text)`. Decomposed characters (NFD) can cause tone mark detachment or broken rendering in Pandoc and web browsers.
- **Diacritics Preservation**: Never strip, drop, or transliterate Vietnamese letters (`đ, Đ, ư, ơ, ê, ô, ă, â` and all accented vowels).
- **Sanitization Boundary**: The disallowed character set `{ '“', '”', '‘', '’', '−', 'ﬀ', 'ﬁ', 'ﬂ', 'ﬃ', 'ﬄ' }` must never affect Vietnamese letters or accents.
- **Standard LaTeX math**: Use normal subscript syntax (`$s_1$`, `$a_i$`, `$dp_{i,j}$`); do not escape `_` when it denotes a subscript. Use a single `\_` only to render a literal underscore character.

Recommended structure, matching the reference package:

```text
statements/
├── english/
│   ├── problem.tex
│   ├── tutorial.tex
│   ├── problem-properties.json
│   ├── example.01
│   └── example.01.a
├── vietnamese/
│   ├── problem.tex
│   ├── tutorial.tex
│   ├── problem-properties.json
│   ├── example.01
│   └── example.01.a
├── .html/
│   ├── english/
│   └── vietnamese/
└── .pdf/
    ├── english/
    └── vietnamese/
```

Also mirror the section-based statement structure:

```text
statement-sections/
├── english/
└── vietnamese/
```

The exact set of `tutorial`, `notes`, `legend`, `input`, `output`, and example section files is derived from the reconstructed problem rather than invented.

## Tests

For ordinary subtask-scored problems, use percentage-based test allocation: on a 100-test baseline, 1% = 1 test, allocated per subtask with samples and essential test types within each budget. If the source defines `TEST_LEVEL_FIXED`, its exact test count/matrix and per-test score policy override this baseline; do not append samples beyond the matrix. See `TEST_LEVEL_SCORING.md`.

```text
01 ... NN
01.a ... NN.a
```

The first tests are the original samples, preserved exactly. The sample order and contents are immutable.

### Output Distribution Statistics & Anti-O(1) Protection

- Audit each logical output file and the aggregate suite under `docs/MAX_QUALITY_GATE.md`: reject all-YES/all-NO multi-answer generated files when both outcomes can legally coexist; require 10%-90% each for t >= 10 when attainable, with only evidenced mandatory exceptions. Regenerate from source, never edit answers.
- MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`. Recompute both audits on the final selected files.

### Strict Whitespace & Formatting Hygiene

- All test inputs and outputs (`01`..`NN`, `01.a`..`NN.a`) must adhere strictly to statement specifications.
- Absolutely ZERO trailing whitespace (no trailing spaces ` ` or tabs `\t` on any line).
- Absolutely ZERO redundant newlines (no consecutive empty lines `\n\n`, exactly one trailing newline `\n` at EOF).
- Output generator routines must avoid trailing spaces before line breaks (e.g. `cout << a[i] << (i + 1 == n ? '\n' : ' ');`).

## Solutions

The reference package stores solutions as:

```text
solutions/
├── source.cpp
├── source.cpp.desc
├── source.exe
└── ...
```

The `.desc` files record the solution filename, tag and author metadata. The generated package should keep descriptors consistent with their sources.

Prefer C++ solutions. Supplied AC/reference code remains the preferred implementation only after independent verification with brute force and adversarial tests.

## Stresses

When stress tests are useful, mirror:

```text
stresses/
├── 001
├── 002
└── ...
```

Stress artifacts are package content only when the target profile/problem uses them.

## Scripts

The reference package contains both Unix and Windows control scripts under `scripts/` and at the root. Generate the corresponding scripts yourself for the target problem/toolchain rather than copying generic implementations from this skills bundle.

Typical responsibilities include:

- input generation
- answer generation
- input-via-file(s)/stdout helpers
- checker tests
- validator tests
- full package build (`doall`)
- cleanup (`wipe`)

## `problem.xml`

The descriptor must be internally consistent with every packaged path and artifact.

### Fura Online Judge Default Limits & Scoring

Unless explicitly specified otherwise in the reconstructed problem statement, standard package defaults conforming to Fura Online Judge (`references/codeforces_polygon.py`, strictly READONLY) are:

- **Time limit**: Default **1s** only when the statement is silent (`<time-limit>1000</time-limit>` milliseconds). Preserve an explicit statement limit (e.g. 10s = 10000 ms). FuraOJ parses this as seconds: `float(testset.find('time-limit').text) / 1000` = `1.0`s.
- **Memory limit**: Default **1 GB RAM** (`<memory-limit>1073741824</memory-limit>` bytes). FuraOJ parses this into kilobytes: `int(testset.find('memory-limit').text) // 1024` = `1048576` KB (1024 MB).
- **Points**: Equal to points explicitly stated in the problem statement (e.g. 100, 70, 10). If not specified in the statement, default to **1đ** (1 point). For non-batched/standard tests, FuraOJ's importer sets `last_case.points = 1` if `total_points == 0`, giving 1 point total for solving the problem. For subtasks, point allocations should sum to the statement points or 1đ default.

For the main final testset, use the dynamically selected optimal test set covering all subtasks and test types. `%02d` is preferred because it matches the reference profile.

Do not invent undocumented Polygon XML elements. For groups, points policies, dependencies or other advanced features, use verified Polygon package syntax from trusted source material or existing known-good packages.

## Fura Online Judge Importer Reference

The authoritative importer implementation is maintained at `references/codeforces_polygon.py`.

**CRITICAL NOTICE**:
The reference `references/codeforces_polygon.py` is strictly **READONLY**. Never modify, delete, or add files to this file. It is used exclusively as a behavioral reference.

## Golden-template principle

The agent should reproduce the **shape** of the reference package as closely as possible while still obeying the actual problem statement.

Do not copy:

- the reference problem's samples
- its constraints
- its checker logic
- its generator logic
- its tags
- its solutions
- its answers

Only the package structure and proven file-role conventions are reusable.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
