# OJ Test Engineering — Antigravity + Cursor

A specification-first, autonomous competitive-programming test-engineering skill bundle for Antigravity and Cursor. It reconstructs problems from PDFs/images/files, verifies supplied solutions, designs dynamic subtasks, generates and audits tests, benchmarks code, and produces verified Polygon and Themis packages plus a standalone statement Markdown.

## v2.9.0 — MAX by default, 95–100% per file and 100% suite coverage

- Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation.
- In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.
- Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `docs/MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration.
- Full policy: [MAX quality gate](docs/MAX_QUALITY_GATE.md). The bundle generates problem-specific runtime tools; the guarantee is over executed registered targets, not all conceivable wrong code.

## v2.8.0 — fixed test-level scoring and sample exclusion from scored matrices (historical)

- Introduced `AUTO` and `MAX` testcase-generation modes; v2.9.0 supersedes the original default.
- Kept source, binaries, intermediate tests, logs, reports and staging under `work/<problem-id>/`; exported verified Polygon and Themis ZIPs plus a standalone canonical statement Markdown file to `outputs/<problem-id>/`.
- Added `TEST_LEVEL_FIXED` for problems with an exact scored-test count, per-test limits/points, explicit test matrices, or per-test scoring formulas.
- Fixed-count test matrices override percentage-based subtask allocation and never gain extra sample/special/MAX tests. Samples remain unchanged in the statement but enter the scored suite only when they match an official slot.
- Added formula/branch auditing, per-test RGK/RTS/points reporting, and statement-defined contestant time-limit handling.

## Important architectural change

This bundle intentionally ships **no pre-written runtime Python/C++ implementation** for the protected runner, generators, validators, checkers, brute solvers, benchmark executables, or solution runners.

The agent must inspect the actual operating system/toolchain and **write the required code itself**, with C++ as the preferred language for executable components. This avoids hard-coded assumptions and allows native optimization for Windows, Linux, macOS, FreeBSD, and other detected systems.


## Agent-generated runtime tooling

The bundle contains no ready-made runtime Python/C++ implementation. The agent must detect the actual host and write the required executable tooling itself. Prefer C++20, falling back to C++17.

Typical generated files include `protected_runner.cpp`, `generator_*.cpp`, `validator.cpp`, `brute.cpp`, `reference.cpp` when a new reference is required, `wrong_*.cpp`, `checker.cpp` and `benchmark.cpp`. Supplied AC/reference code is reused only after verification.

The generated protected runner must enforce 1024 MiB RAM and 1000 ms wall/CPU time for internal helper tools (generators, validators, orchestration and verification tools), and must kill the complete process tree on violation. Contestant/reference/mutant executions and package time limits must honor the problem statement's limit (default 1 second only when the statement is silent). Use native OS APIs rather than assuming Linux behavior.

## Supported surfaces

- Google Antigravity: `.agents/skills/`, `.agents/rules/`, `AGENTS.md`
- Cursor: `.cursor/rules/`; shared skills live in `.agents/skills/`

## Core workflow

```text
Problem Input Package
        ↓
Input Discovery
        ↓
Problem Reconstruction
        ↓
problem.md
        ↓
Detect OS/toolchain
        ↓
Agent generates native C++ toolchain
        ↓
Verify supplied AC/reference code
        ↓
Brute verification
        ↓
Dynamic subtask design
        ↓
Large candidate pool
        ↓
Wrong-solution attack
        ↓
Benchmark
        ↓
Select optimal final tests
        ↓
Final audit
        ↓
Build & verify Polygon and Themis ZIPs
        ↓
Export canonical statement Markdown
        ↓
Three final deliverables (in outputs/<problem-id>/)
```

## Isolated Work Directory Hierarchy

For every target problem, all operations and intermediate files are strictly isolated inside `work/<problem-id>/` (where `<problem-id>` is the problem code/short name):
- Canonical statement: `work/<problem-id>/problem.md`
- Task tracking: `work/<problem-id>/todo.md`
- Intermediate code, runners, binaries, and candidate tests
- Package staging: `work/<problem-id>/polygon-package/` and `work/<problem-id>/themis-package/<problem-id>/`
- Final report: `work/<problem-id>/report.md`
- Final Polygon ZIP: `outputs/<problem-id>/<problem-id>-polygon.zip`
- Final Themis ZIP: `outputs/<problem-id>/<problem-id>-themis.zip`
- Final standalone statement: `outputs/<problem-id>/<problem-id>-statement.md`

## Scoring modes

Before test selection, detect `TEST_LEVEL_FIXED` for explicitly fixed per-test scoring/count/matrix rules. It overrides percentage-based subtask allocation and does not allow extra sample tests outside the official scored slots. Otherwise, the percentage-based policy from v2.7 remains active. Full rules: [`docs/TEST_LEVEL_SCORING.md`](docs/TEST_LEVEL_SCORING.md).

## Difficulty modes

Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation. MAX skips gradual size ramps and reaches each subtask's own effective maximum limits; special/edge cases remain audited. See [difficulty modes](docs/DIFFICULTY_MODES.md) and [MAX quality gate](docs/MAX_QUALITY_GATE.md).

## Final outputs

A successful run leaves all generated code, binaries, candidate tests, logs, reports and package staging under `work/<problem-id>/`. The three final deliverables are exported to `outputs/<problem-id>/`. The Markdown statement is created only after both ZIPs have been built and passed archive-level verification:

- `outputs/<problem-id>/<problem-id>-polygon.zip`
- `outputs/<problem-id>/<problem-id>-themis.zip`
- `outputs/<problem-id>/<problem-id>-statement.md`

Both ZIPs are reopened and checked after export. The standalone statement is then generated from the canonical statement, checked for semantic/sample fidelity and Markdown/LaTeX integrity, and its path, size and SHA-256 hash are recorded in the work report.

## Toolchain Preflight & Portable Fallback

Immediately after confirming problem statement existence, the system verifies `g++` and `python` availability:
- If either tool is absent from PATH, automatically search and download trusted portable standalone distributions (e.g. WinLibs standalone MinGW-w64 for Windows, official Python embeddable zip).
- Extract them into a local directory and configure the environment to use them for all subsequent compilation and execution phases.

## Hard execution policy & runaway watchdog

Every untrusted executable in the testing workflow runs through an agent-generated protected runner with:

- **1 GiB RAM**
- **Problem-defined hard limit for solutions and mutants** (reference solution, contestant solutions, brute/reference comparisons and wrong-solution WA/TLE/RE runs); use 1000 ms only when the statement gives no time limit
- **Calibrated hard limit for generators and tooling** derived empirically from a host FLOPS micro-benchmark
- **active runaway auto-break watchdog** to interrupt infinite loops (`while(true)`), infinite recursion, and hanging tasks past their hard time limit
- **process-tree kill on limit violation or auto-break** (forcefully killing parent and all descendant tasks)
- **serial execution only**

When a limit is exceeded or runaway code is detected, the protected runner must kill the complete process tree and log the reason. No timed-out or runaway process may continue in the background.

Windows should prefer native Job Objects; Linux should use native POSIX/Linux resource controls and process groups; macOS and FreeBSD should use the resource/process APIs actually available on the detected system. If a platform cannot provide reliable enforcement, the agent must not silently run unprotected; after reasonable recovery it must mark the problem `FAIL`.

## Token economy & English code comments

- **Token Economy**: All generated C++/Python code should be written compactly, placing multiple simple statements on a single line where practical, and using concise variable and function names (`n, m, k, a, ans, adj, dp, solve(), calc()`) to minimize token overhead.
- **Selective Comments**: Add comments only to functions that genuinely require explanation. When commenting, state strictly: (1) core logic, (2) received parameters/inputs, (3) return value/result. All comments must be written exclusively in English.

## No subagents / no concurrency

The workflow is explicitly single-agent and serial. Do not spawn subagents or run multiple test-engineering tasks simultaneously. This is intentional for deterministic logs, reproducible benchmarking, and controlled resource usage.

## Testlib

For C++ testlib code, use the quoted include form exactly:

```cpp
#include "testlib.h"
```

Do not use `#include <testlib.h>`. Make sure the header is resolvable from the source directory or configured include paths.
The agent locates/uses the installed testlib rather than assuming a bundled snapshot.

## Immutable statement and samples

Original statement content and samples are authoritative. The agent may normalize formatting when creating `problem.md`, but must never change meaning, constraints, examples, sample inputs, sample outputs, scoring or explicit filenames.

Samples are always preserved exactly in statement artifacts. Whether a sample is also a scored package testcase depends on the scoring model: ordinary problems keep samples first; `TEST_LEVEL_FIXED` problems include a sample only when it matches an explicitly listed scored slot. See [`docs/TEST_LEVEL_SCORING.md`](docs/TEST_LEVEL_SCORING.md).

## Generated artifacts are immutable

Never manually edit generated `.in`/`.out` artifacts. If something is wrong, fix the generator/oracle/reference/validator/checker/source and regenerate.

## Difficulty modes

Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation. See [difficulty modes](docs/DIFFICULTY_MODES.md).

## Dynamic subtasks

Subtask count is not fixed. If the problem has no useful subtasks, the agent designs meaningful subtasks from constraints, complexity thresholds, structural properties, mathematical properties and special cases. Prefer nested ladders when naturally possible. Each subtask ends with multiple meaningful max-boundary tests when feasible.

## Final test count policy

First detect whether the statement defines `TEST_LEVEL_FIXED` (an exact scored-test count together with per-test scoring/points, an ordered per-test matrix, or a custom per-test scoring formula; an ordinary time limit alone does not trigger it). If so, generate exactly the official number of scored tests, preserve any enumerated row order and parameters, apply the score formula per test, and do not add samples or special cases outside those slots. Otherwise use percentage-based allocation: on a 100%-score problem, 1% = 1 testcase (10% = 10 tests); allocate subtask budgets by their score percentages. See [`docs/TEST_LEVEL_SCORING.md`](docs/TEST_LEVEL_SCORING.md) and [`docs/TEST_DESIGN.md`](docs/TEST_DESIGN.md).

## Reference priority

Provided AC/accepted/reference code is prioritized but never trusted blindly. Verify it with brute force on a safe small domain and with adversarial/boundary checks before promoting it to `VERIFIED_REFERENCE`. Once verified, reuse it rather than rewriting it unnecessarily.

## Answer policy & Output distribution statistics

Answers are generated only from the verified reference/oracle. Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `docs/MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration. Never edit answers manually.

## Logging and final report

Write logs incrementally as work happens. At the end create a detailed `report.md` containing input discovery, problem reconstruction, subtask design, generated candidate counts, brute/reference verification, wrong-solution results, benchmark data, final test composition, answer distribution, failures/recoveries, and package status.

## FAIL policy

Do not fabricate success. If a problem remains unrecoverable after reasonable automatic attempts, write the literal `FAIL`, document the cause, skip that problem in batch mode, and continue to the next problem.

## Files in this bundle

- `.agents/skills/` — shared skills
- `.agents/rules/` — Antigravity rules
- `.cursor/rules/` — Cursor rules
- `docs/` — detailed contracts and platform/toolchain guidance
- `schemas/` — machine-readable report/manifest/toolchain schemas
- `templates/` — report templates
- `vendor/testlib/README.md` — dependency guidance, no frozen testlib source

No generic runtime source is shipped. The agent generates it per problem and per platform.

## Polygon golden-package profile

The final package builder is configured around the user-supplied Polygon Full Package as a structural golden template for target compatibility. The goal is not to reproduce one problem's content; it is to reproduce the same *package grammar and artifact relationships*.

Default statement languages:

- `english`
- `vietnamese`

For each language, generate the statement-side artifacts required by the target profile when the necessary toolchain is available: `statements/<language>/problem.tex`, `statements/<language>/tutorial.tex`, `statements/<language>/problem-properties.json`, sample files, `statement-sections/<language>/...`, and generated HTML/PDF counterparts when supported by the local Polygon-compatible build workflow.

The package should also mirror the golden sample's operational areas when applicable:

- `problem.xml`
- `tests/01` ... `tests/NN` and corresponding `.a` answer files
- `files/` resources, checker, validator, generators, `testlib.h`, checker/validator test suites and required binaries
- `solutions/` source, `.desc` metadata, and target binaries
- `stresses/`
- `scripts/`
- `doall.sh`, `doall.bat`, `wipe.sh`, `wipe.bat`
- `tags`
- root checker mirror files when the target profile requires them

The agent must generate all problem-specific C++ and script content itself. The bundle contains no generic runtime implementation to copy. The sample package is a structural oracle, not a source of problem-specific code.

## Standard Themis package profile

In addition to the Polygon package, the agent generates a companion Themis package ZIP inside `outputs/<problem-id>/` (`outputs/<problem-id>/<problem-id>-themis.zip`):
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
- `<problemname>`: problem task code.
- `TEST[ID]`: directory name formatted as `TEST01`, `TEST02`, ... `TESTNN` (%02d pattern, or %03d if tests >= 100).
- `<problemname>.<ext_inp>` & `<problemname>.<ext_out>`: exact filenames and extensions specified in problem statement (or `<problemname>.INP` / `<problemname>.OUT` for standard I/O).
- Byte-for-byte fidelity with Polygon tests and strict whitespace hygiene.

## Specialized killer tests

Use a common pool of supplied programs, generated approaches and baselines. With 40 distinct targets, 38 confirmed failures on **one file** meet the 95% threshold. Search for a legal input that defeats all 40. A second file that defeats the same 38 still leaves two suite survivors. Conversely, complementary weak files can defeat everyone across the suite and still fail the per-file check.

Use [survivor-guided generation](docs/DISTRIBUTED_KILLER_TESTS.md) and report exact fractions, surviving IDs, verified exceptions and whole-suite results separately. Distribute killers across subtasks and the final suite, preserving official scored slots.


## Offline package verification (mandatory)

Before declaring final packages successful, run the `offline-package-verifier` skill. Do not rely on Polygon API calls. The verifier is generated by the agent for the current host and may use locally available `defusedxml`, `lxml`, `xmlschema`, and `jsonschema` when appropriate, with standard-library fallbacks. It must perform layered verification: safe ZIP inspection of both Polygon and Themis packages, golden-package comparison, XML/schema/semantic validation, reference/path integrity, immutable sample verification, comprehensive test-suite validation (covering all subtasks and test types), Themis package structure (`<problemname>/TEST[ID]/<problemname>.<ext>`) and byte-for-byte fidelity, testlib/checker/validator runtime checks, reference/brute differential checks, wrong-solution attacks, benchmark evidence and reproducibility. A ZIP that merely opens or parses is not considered valid.

## Offline package verification (new in v2.3.0)

The bundle now includes `offline-package-verifier`. It is a mandatory pre-release gate and does not depend on Polygon API. The agent must generate the verifier for the current host and use the strongest available local stack: safe ZIP inspection of both packages, `defusedxml`/`lxml` when installed, `xmlschema` when a trusted local XSD exists, `jsonschema` for trusted JSON schemas, golden-package structural comparison, semantic `problem.xml` checks, path/resource integrity, immutable sample verification, compile/runtime checks, testlib checker/validator tests, reference/brute differential testing, wrong-solution testing, benchmarking and reproducibility checks.

A package is not PASS merely because its ZIP opens or `problem.xml` parses. All mandatory layers must pass.


## Supplied FuraOJ importer reference
 
This bundle ships a read-only reference artifact under `references/`:

- `codeforces_polygon.py` — the supplied importer behavior snapshot (strictly READONLY).

The agent must research this before package generation. The importer represents the behavioral contract for target package ingestion.


## v2.4.2 — I/O immutability and bilingual tutorial hardening

### Sacred I/O contract

The package builder MUST NOT normalize, reinterpret, or replace the problem's input/output mechanism.

Before generating any solution, brute, generator, checker, validator, benchmark, or statement artifact, inspect and record the I/O contract from the original statement and supplied package.

Preserve exactly:
- whether the problem uses standard input/output or file I/O;
- explicit input filename;
- explicit output filename;
- filename case;
- all input/output semantics;
- `judging@input-file` and `judging@output-file` when present;
- `problem-properties.json` `inputFile` and `outputFile` values when present.

If both `judging@input-file` and `judging@output-file` are empty, that means standard I/O. Do NOT add invented filenames.

If file I/O is specified, generated executable tests MUST use those exact filenames. Do not convert file I/O into stdin/stdout.

If standard I/O is specified, do not invent file names.

### Strict I/O Formatting & Whitespace Hygiene

All test inputs and outputs (`.inp`, `.out`, `tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`) must adhere strictly to the problem statement format:
- **Zero trailing whitespace**: absolutely NO trailing spaces (` `) or trailing tabs (`\t`) on any line.
- **Zero redundant blank lines**: absolutely NO consecutive newline characters (`\n\n`) and NO trailing blank lines.
- **Exact single newline at EOF**: every file must terminate with exactly one standard newline (`\n`).
- **Clean output formatting in loops**: C++ generators and reference solutions must output delimiters cleanly without dangling spaces before `\n` (e.g. `cout << a[i] << (i + 1 == n ? '\n' : ' ');`).

An I/O mismatch or formatting violation is a correctness failure and must be fixed at the source and regenerated.

### Standard LaTeX Math Syntax

- Use standard LaTeX subscripts directly: `$U_i$`, `$A_{i+1}$`, `$dp_{i,j}$`. Do **not** escape `_` when it denotes a subscript.
- Use a single backslash escape `\_` only when an actual underscore character must be rendered literally (for example, inside a mathematical identifier). Never double-escape or triple-escape that literal underscore.
- Use `$...$` for inline math and `$$...$$` for display math. Escape a literal dollar sign as `\$` and keep all math delimiters, braces and environments balanced.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
