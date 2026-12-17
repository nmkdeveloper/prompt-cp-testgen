---
name: polygon-package-builder
description: Builds clean Polygon and Themis packages from verified generated artifacts and exports two ZIP files containing only the files required by each target package format.
---
# Package Builder (Polygon + Themis)

Create clean staging directories inside `work/<problem-id>/`. Use an allowlist, not a recursive zip of the whole workspace.

Every successful problem run generates two distinct distribution archives directly inside `work/<problem-id>/`:
1. **Polygon Full Package ZIP**: `work/<problem-id>/<problem-id>-polygon.zip` (for FuraOJ / Polygon).
2. **Themis Package ZIP**: `work/<problem-id>/<problem-id>-themis.zip` (for Themis grading software).


Exclude internal analysis, logs, reports, candidate pools, provenance, caches, temporary files and unrelated source files.

Run the offline-package-verifier after staging and again after ZIP creation for both packages. Verify both ZIPs open and contain the required files before declaring success. Never use ZIP readability alone as proof of package validity.


## Execution constraints

Run this skill as part of a single-agent, strictly serial workflow. Do not spawn subagents and do not execute multiple OJ tasks concurrently. Any executable work must use the agent-generated, OS-adapted protected toolchain with separate helper and official contestant limits per `config/execution-limits.yaml`. Prefer C++ for executable components.


## FuraOJ golden-template mode

Use the user-supplied Polygon Full Package as the golden structural template. Reproduce its package grammar and relationships as closely as possible while replacing only problem-specific content.

### FuraOJ default import limits & scoring

When building the package and generating `problem.xml`, use the standard Fura Online Judge defaults:
- **Default Memory Limit**: **1 GB RAM** (`<memory-limit>1073741824</memory-limit>` bytes, parsed by FuraOJ's importer as `1048576` KB = 1024 MB).
- **Default Time Limit**: **1s time** (`<time-limit>1000</time-limit>` milliseconds, parsed by FuraOJ's importer as `1.0` second).
- **Problem Score / Default Points**: When importing via Polygon package, problem score equals the points explicitly specified in the problem statement. If not specified in the statement, default to **1đ** (1 point: for standard unbatched tests, FuraOJ's importer sets `last_case.points = 1` when `total_points == 0`, giving 1 point total for passing all tests; if subtasks are specified, ensure subtask points sum to the statement points or 1đ default).

### Default languages

Use these two statement languages by default:

- `english`
- `vietnamese`

Use directory names and `problem.xml` language attributes matching these identifiers.

### Expected package areas

When applicable, the package should mirror the golden sample's areas:

```text
problem.xml
check.cpp / check.exe                 # root mirrors when required
doall.sh / doall.bat
wipe.sh / wipe.bat
files/
  testlib.h
  problem.tex
  tutorial.tex
  statements.ftl
  olymp.sty
  check.cpp / validator.cpp / generators
  corresponding target binaries
  tests/checker-tests/
  tests/validator-tests/
statements/
  english/
  vietnamese/
  .html/english/
  .html/vietnamese/
  .pdf/english/
  .pdf/vietnamese/
statement-sections/
  english/
  vietnamese/
solutions/
stresses/
scripts/
tests/
tags
```

The exact presence of an artifact is conditional on whether the problem actually uses that component and whether the target profile requires it. Do not add meaningless placeholder binaries or unrelated files.

### Test descriptor

For a successful problem, `problem.xml` must declare selected final tests (contiguous `01`..`NN`). Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10. Require the final quality gates in `docs/MAX_QUALITY_GATE.md` before publication, and reference:

```text
tests/%02d
tests/%02d.a
```

or the exact equivalent required by the verified target profile.
Every test input and answer file must strictly conform to problem specifications with zero trailing whitespace, zero redundant blank lines, and exactly one terminating newline (`\n`) at EOF.

### C++ / testlib

If `testlib.h` is used by any packaged C++ generator, validator or checker, include the actual version used by the build in `files/testlib.h`, and every such source must contain:

```cpp
#include <testlib.h>
```

Never use a quoted include.

### Generated scripts and binaries

The agent must write the package's C++ and script content itself. It may generate both `.sh` and `.bat` control scripts when the golden profile uses both. Binaries must correspond exactly to their declared source paths and binary types in `problem.xml`.

Do not lie about binary types. If the target package requires a platform-specific binary that cannot be produced reliably on the current machine, use verified cross-compilation if available; otherwise mark the problem FAIL rather than inserting a fake or incompatible binary.

### TeX, LaTeX, Markdown & Character Sanitization (Crash & Conflict Prevention)

Before finalizing statement files and packaging:
1. **Character Sanitization (`DMOJ_PROBLEM_STATEMENT_DISALLOWED_CHARACTERS`)**:
   Scan all names and statement fields in `problem.xml`, `problem-properties.json`, and `.tex` files.
   Zero occurrences of disallowed characters `{ '“', '”', '‘', '’', '−', 'ﬀ', 'ﬁ', 'ﬂ', 'ﬃ', 'ﬄ' }` are permitted.
   - Replace curly double quotes `“`, `”` with ASCII `"`.
   - Replace curly single quotes `‘`, `’` with ASCII `'`.
   - Replace Unicode minus `−` with ASCII `-`.
   - Expand ligatures `ﬀ`, `ﬁ`, `ﬂ`, `ﬃ`, `ﬄ` to `ff`, `fi`, `fl`, `ffi`, `ffl`.
2. **Vietnamese Unicode Support (NFC & UTF-8)**:
   - Full native preservation of Vietnamese Unicode in `statements/vietnamese/` and `problem.xml`. Never strip, remove, or corrupt Vietnamese tone marks or letters (`đ, Đ, ư, ơ, ê, ô, ă, â` and all accented vowels).
   - Encode all statement files strictly in **UTF-8 without BOM**.
   - Normalize all text with **Unicode NFC** (`unicodedata.normalize('NFC', text)`) to ensure diacritics are precomposed and render correctly across Pandoc, KaTeX, and web browsers.
3. **LaTeX & Math Delimiters**:
   - Strictly use `$ ... $` for inline math and `$$ ... $$` for display math.
   - Escape literal dollar signs as `\$`.
   - **Subscript Underscore Escaping (`$s\_1$` mandatory)**: All math subscripts MUST escape underscores with backslash (`$s\_1$`, `$a\_i$`, `$dp\_{i, j}$` instead of raw `$s_1$`, `$a_i$`) to prevent the markdown parser from interpreting underscores as italic emphasis.
   - Ensure all math environments and braces are balanced.
4. **Image & Resource Paths**:
   - Ensure every image linked via `![image](<path>)` or `<img src="<path>">` exists within the statement directory.

### Themis Package Layout & Staging

In parallel with the Polygon package, stage the Themis package in a clean staging directory `work/<problem-id>/themis-package/<problemname>/`:
```text
<problemname>/
  TEST01/
    <problemname>.<ext_inp>
    <problemname>.<ext_out>
  TEST02/
    <problemname>.<ext_inp>
    <problemname>.<ext_out>
  ...
  TEST[NN]/
    <problemname>.<ext_inp>
    <problemname>.<ext_out>
```

- `<problemname>`: problem code / short name (e.g. `SUM`, `solve`, `socdist`).
- `TEST[ID]`: directory name formatted as `TEST01`, `TEST02`, ... `TESTNN` (%02d pattern, or %03d if tests >= 100).
- `<problemname>.<ext_inp>` & `<problemname>.<ext_out>`: exact filenames and extensions specified in problem statement (or `<problemname>.INP` / `<problemname>.OUT` for standard I/O).
- All files must be byte-for-byte identical to Polygon tests and follow strict whitespace rules (zero trailing spaces, zero redundant empty lines, exact 1 newline at EOF).
- Zip directly into `work/<problem-id>/<problem-id>-themis.zip`.

### Final verification

After staging:

1. Validate every `problem.xml` path.
2. Verify language directories and statement files.
3. Verify TeX, LaTeX, Markdown formatting and zero disallowed characters.
4. Verify all final test/answer pairs exist and match in Polygon package.
5. Verify strict I/O formatting: zero trailing whitespace on any line, no redundant blank lines, and exactly one terminating newline (`\n`) at EOF across all test inputs and outputs.
6. Verify checker/validator resources and tests.
7. Verify every declared source/binary pair exists and corresponds to the intended artifact.
8. Verify all `solution .desc` files are consistent with their source filenames/tags.
9. Verify no internal workspace files are included.
10. Verify Themis package layout (`<problemname>/TEST[ID]/<problemname>.<ext>`) and byte-for-byte fidelity against Polygon tests.
11. Open and structurally inspect both Polygon and Themis ZIPs before success.


## FuraOJ importer compatibility is mandatory

Do not declare package success from Polygon-like structure alone. Before final ZIP success, run the agent-generated offline verifier against:

1. Polygon package structure,
2. the user-supplied golden package, and
3. the Fura Online Judge importer logic (`references/codeforces_polygon.py`).

**CRITICAL NOTICE ON IMPORTER CODE**:
The local reference `references/codeforces_polygon.py` contains the Fura Online Judge importer codebase snapshot.
**IT IS STRICTLY READONLY**. Never write to, modify, or delete `references/codeforces_polygon.py`. All package creation and testing must reside strictly within this workspace.

The staged package must satisfy the actual access patterns of `PolygonImporter` and prevent upload conflicts or page crashes:
- `time-limit` defaults to 1000 ms (1s) and `memory-limit` defaults to 1073741824 bytes (1 GB); limits must remain within FuraOJ supported range.
- Points equal the points specified in the problem statement, or default to 1đ (1 point); total points must be strictly > 0.
- All text fields in `statement/<language>/problem-properties.json` (`legend`, `input`, `output`, `interaction`, `scoring`, `sampleTests`, `notes`, `tutorial`) must be present, valid UTF-8, and free of disallowed characters.
- Problem code must be clean lowercase alphanumeric (`^[a-z0-9]+$`), length <= 20.
- Problem name must be non-empty, length <= 100, and free of disallowed characters.

The package must be importable without triggering failures such as `KeyError: 'legend'`.


## I/O contract — immutable

The original I/O mechanism is part of the problem specification. Never convert file I/O to stdin/stdout or vice versa. Preserve exact input/output filenames and case. Preserve `problem.xml` judging `input-file`/`output-file` values and `problem-properties.json` `inputFile`/`outputFile` values. If standard I/O is specified, do not invent filenames. If file I/O is specified, generated solution/brute/benchmark/protected execution must use the exact filenames. Any mismatch requires a source-level fix and regeneration.

## Bilingual tutorial — required

The successful default package contains both English and Vietnamese tutorials whenever tutorials are supported. Preserve supplied tutorial text in its source language and faithfully translate the missing default language. Keep problem.xml, tutorial files and problem-properties.json synchronized.


## I/O MUST NOT BE NORMALIZED

The package builder must not decide that stdin/stdout is "more standard" and rewrite a source problem to use it.

The builder must first create an immutable `io_contract` from the authoritative statement and the supplied Polygon package.

The contract includes:
- io_method: `standard` or `file`;
- exact input filename, or null;
- exact output filename, or null;
- original `judging` attributes;
- original `problem-properties.json` `inputFile`/`outputFile`.

The final package must preserve that contract exactly.

Generated solution/brute/benchmark programs must be written to match that contract. Runtime wrappers may stage files internally but must not alter the observable problem I/O.

If the source uses standard I/O, do not add filenames.
If the source uses file I/O, do not replace the filenames with generic names such as `input.txt`, `output.txt`, `input.inp`, or `output.out`.

## TUTORIALS ARE TWO-LANGUAGE ARTIFACTS

When tutorials are supported by the golden profile, the builder must produce both English and Vietnamese tutorials.

Keep:
- `problem.xml` tutorial entries for both languages;
- `statements/english/tutorial.tex`;
- `statements/vietnamese/tutorial.tex`;
- `statement-sections/english/tutorial.tex`;
- `statement-sections/vietnamese/tutorial.tex`;
- both languages' `problem-properties.json` `tutorial`.

A supplied tutorial must be preserved in its source language. If the other default language is missing, create a faithful translation. Both tutorials must be included; the importer imports primary tutorials and stores additional languages via solution translations.
