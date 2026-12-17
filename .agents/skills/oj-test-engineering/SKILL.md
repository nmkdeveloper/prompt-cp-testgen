---
name: oj-test-engineering
description: Autonomous, single-agent, serial competitive-programming test engineering from a PDF/image/file problem package. Reconstructs problem.md without changing source semantics, generates an OS-adapted C++ toolchain including protected execution, verifies reference code with brute force, designs dynamic subtasks, attacks wrong solutions, benchmarks, dynamically selects optimal tests covering all subtasks and test types, logs every step, and builds a clean Polygon package.
---
# OJ Test Engineering

Use the full pipeline in `../../../docs/WORKFLOW.md` and enforce `../../../AGENTS.md`, `../../../docs/GENERATED_TOOLCHAIN.md`, `../../../docs/OS_EXECUTION.md`, and `../../../docs/SERIAL_EXECUTION.md`.

## Non-negotiable execution model
- Single agent only. Never spawn subagents.
- Serial only. Never run multiple test-engineering tasks concurrently.
- Do not rely on generic pre-written runtime source. Generate the required code for the actual OS/toolchain.
- Prefer C++20, then C++17.
- Use official per-test time and memory limits for solutions, references and mutants (fallback 1000 ms and 1 GiB when unspecified). Apply separate protected helper limits per `config/execution-limits.yaml`. Kill the full process tree on violation.
- Testlib C++ include must be `#include <testlib.h>`.

## Mandatory quality policy

Use MAX by default; AUTO is explicit opt-in only. Follow `docs/DIFFICULTY_MODES.md` and `docs/MAX_QUALITY_GATE.md` from the repository root.

In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.

## Required order
1. Discover every input file and classify its role. Immediately create the dedicated working directory `work/<problem-id>/` (where `<problem-id>` is the problem code/short name) and initialize `work/<problem-id>/todo.md`.
2. Reconstruct `problem.md` inside `work/<problem-id>/problem.md` from authoritative sources without semantic changes.
3. Immediately check system availability of `g++` and `python`. If either is missing, automatically download portable standalone builds from trusted sources, extract locally, and configure environment paths to use them.
4. Preserve all original samples exactly; detect TEST_LEVEL_FIXED before allocating scored samples.
5. Resolve canonical filenames when unspecified.
6. Detect OS, architecture, compiler, C++ standard, process/resource facilities, testlib availability, and run a host micro-benchmark to estimate FLOPS/performance for generator hard limit calibration.
7. Generate the minimal native C++ toolchain required for the problem inside `work/<problem-id>/`, including a protected runner enforcing official slot limits for solutions/mutants and the calibrated hard limit for generators, with an active runaway auto-break watchdog.
8. Verify any supplied AC/official/reference code before trusting or reusing it.
9. Determine the safe brute domain and run differential checks serially.
10. Analyze intended, partial and wrong solution classes. Build a diverse registry per `wrong-solution-analyzer` and freeze it before ranking.
11. Resolve difficulty (MAX unless explicit AUTO), scoring mode and dynamic subtasks; calculate effective maxima for each slot/subtask.
12. Design problem-specific test families.
13. Generate a large candidate pool with reproducible provenance.
14. Validate candidates and run brute/reference/wrong-solution checks serially.
15. Benchmark performance-sensitive structures under the same protected limits.
16. Combine targeted counterexamples for file survivors per `docs/DISTRIBUTED_KILLER_TESTS.md`. Confirm TLE by rerunning at the official limit.
17. Select final tests within the active scoring contract. Follow the scoring policy in `docs/TEST_LEVEL_SCORING.md`: exact official scored count/order/matrix and matching sample slots in TEST_LEVEL_FIXED; otherwise percentage allocation (1% = 1 test on a 100-test baseline), samples first. Do not independently force multiples of 10.
18. Audit each final generated non-sample output by logical answer count, histogram, distinct count, dominant share, numeric spread or YES/NO counts, plus suite/subtask totals. Reject all-YES/all-NO multi-answer files when both outcomes can legally coexist; for t >= 10 require 10%-90% of each when attainable. Audit t=1 across files. Record evidenced mandatory special/domain exceptions only, never blanket boolean exemptions. Fix generator source and regenerate; never edit answers. Enforce `docs/MAX_QUALITY_GATE.md`. Re-run the complete final target matrix after every replacement.
19. Re-run final validation and produce incremental logs/final report at `work/<problem-id>/report.md`.
20. Build clean Polygon and Themis packages directly inside `work/<problem-id>/` (producing `work/<problem-id>/<problem-id>-polygon.zip` and `work/<problem-id>/<problem-id>-themis.zip`).
21. Run the offline-package-verifier against both staged packages and final ZIPs in `work/<problem-id>/`. Do not use Polygon API as the authoritative verification path.
22. Only declare success after all mandatory offline verification layers pass; otherwise record FAIL and skip in batch mode.

## Generated code policy
The agent writes all problem-specific executable code itself unless a supplied implementation is explicitly being reused after verification. This includes generators, validators, brute solvers, benchmark programs, checkers, mutants and the protected execution harness.

- **Token Economy**: Generated code must be dense and compact (multiple simple statements per line where practical) and use concise variable/function names (`n, m, k, a, ans, adj, dp, solve(), calc()`) to minimize token overhead.
- **Selective English Comments**: Comment only on functions that genuinely require explanation; state strictly logic, received inputs, and return value; write all comments exclusively in English.

Do not include a generic runner implementation from the bundle.

## Hard integrity rules
- Never invent or silently alter the statement.
- Never modify original sample input/output.
- Never manually edit generated `.in/.out`.
- If generated data is wrong, fix source and regenerate.
- Active runaway auto-break with hard time limits: official per-test limits for solutions and mutants, separate protected limits for helpers and calibrated heavy generators. Actively interrupt runaway code (infinite loops `while(true)`, infinite recursion) past the hard limit and forcefully kill the entire process tree.
- Strict I/O whitespace compliance: all test inputs and outputs (`tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`, `.inp`, `.out`) must adhere strictly to statement specifications with zero trailing spaces, no redundant blank lines, and exactly one terminating newline at EOF.
- LaTeX math subscript escaping (`$s\_1$` mandatory): all subscripts in math expressions must escape underscores with backslash (`$s\_1$`, `$a\_i$`, `$dp\_{i, j}$`) to avoid Markdown parser italic corruption.

## Final conditions
Success requires the active scoring contract, preserved samples, complete subtask/special-case coverage, verified reference/brute evidence, protected execution, answer audit, all applicable MAX quality gates, reports, and PASS from the offline verifier on both ZIPs. ZIP readability alone is never sufficient.

If recovery is exhausted, write `FAIL` in the report and skip the problem in batch mode.


## Golden-package output contract (FuraOJ / Polygon profile)

The final package must mirror the user-supplied Polygon Full Package structure as closely as possible and comply with the Fura Online Judge importer (`references/codeforces_polygon.py`).

**CRITICAL NOTICE ON IMPORTER CODE**:
The local reference `references/codeforces_polygon.py` contains the Fura Online Judge importer codebase snapshot.
**IT IS STRICTLY READONLY**. Never write to, modify, or delete `references/codeforces_polygon.py`. All package generation, code, and verification must happen within this workspace.

Default resource limits and scoring for `problem.xml`:
- **Default Memory Limit**: **1 GB RAM** (`<memory-limit>1073741824</memory-limit>` bytes, parsed by FuraOJ as `1048576` KB = 1024 MB).
- **Default Time Limit**: **1s time** (`<time-limit>1000</time-limit>` milliseconds, parsed by FuraOJ as `1.0` second).
- **Problem Score / Default Points**: When importing via Polygon package, problem score equals the points explicitly specified in the problem statement. If not specified in the statement, default to **1đ** (1 point: unbatched non-partial imports assign `last_case.points = 1` giving 1đ total for the problem, or default problem point value 1đ).

Default statement languages are exactly:

- `english`
- `vietnamese`

If one of the two default languages is absent from the supplied statement, create a faithful translation from the canonical reconstructed statement without altering semantics, constraints, samples or I/O rules. If both are supplied, preserve them as authoritative source variants.

Where the golden package contains them and the target profile supports them, generate and package:

- `problem.xml`
- `tests/01` ... `tests/NN` and `.a` answers
- `statements/english/` and `statements/vietnamese/`
- `statement-sections/english/` and `statement-sections/vietnamese/`
- `statements/.html/english/` and `statements/.html/vietnamese/`
- `statements/.pdf/english/` and `statements/.pdf/vietnamese/`
- `files/` including `testlib.h`, checker, validator, generators, resources and required binaries
- `files/tests/checker-tests/` and `files/tests/validator-tests/` when used
- `solutions/` with source, `.desc` metadata and target binaries when required
- `stresses/`
- `scripts/`
- `doall.sh`, `doall.bat`, `wipe.sh`, `wipe.bat`
- root checker mirror files when required
- `tags`

Do not invent unsupported Polygon XML elements. If a feature is not present in the golden sample, rely on verified Polygon schema knowledge or existing package examples rather than guessing.

## Themis package output contract (Themis CP profile)

In addition to the Polygon package, always generate a companion Themis package ZIP inside `work/<problem-id>/` (`work/<problem-id>/<problem-id>-themis.zip`):
- Internal layout:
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
- `<problemname>`: the problem code / short name.
- `TEST[ID]`: directory name formatted as `TEST01`, `TEST02`, ... `TESTNN` (%02d pattern, or %03d if tests >= 100).
- `<problemname>.<ext_inp>` & `<problemname>.<ext_out>`: exact filenames and extensions specified in problem statement (or `<problemname>.INP` / `<problemname>.OUT` for standard I/O).
- All files must be byte-for-byte identical to Polygon tests and follow strict whitespace rules (zero trailing spaces, zero redundant empty lines, exact 1 newline at EOF).

## Distributed killer-test contract

Killer tests are not allowed to exist only in one contiguous block near the end of the testset. The final selection must distribute specialized tests across the suite and across relevant subtasks while preserving sample-first ordering and the requirement that each subtask ends with max-boundary tests whenever feasible.

For each meaningful wrong solution:

1. Analyze its failure condition.
2. Construct a specialized counterexample.
3. Verify the reference solution gets AC.
4. Verify the wrong solution gets a non-AC result: WA, TLE, RE, MLE or official loss of credit.
5. Count distinct failures over the full registry for each file. Improve the weakest files first and recheck every affected verdict.
6. Scatter selected killer tests throughout the final suite rather than clustering them.

Attempt to construct universal-killer tests on which all known wrong solutions are non-AC while the verified reference is AC. If this is not possible, use a distributed hitting set; in MAX it must cover 100% of registered meaningful targets with executed final evidence.

Do not label a killer as successful based on theory alone; execute it.


## Offline package verification contract

Before success, invoke the `offline-package-verifier` skill. The verifier must be generated for the actual environment and may use locally available Python libraries such as `defusedxml`, `lxml`, `xmlschema`, and `jsonschema` when appropriate, with correct standard-library fallbacks. It must validate the package in layers: safe ZIP inspection, golden-template comparison, XML/schema/semantic validation, referential integrity, sample/statement immutability, comprehensive test-suite integrity (covering all subtasks and test types), testlib/checker/validator runtime checks, reference/brute/wrong-solution checks, protected execution, benchmark evidence and reproducibility. Do not use Polygon API as the authoritative verifier.


## I/O contract — immutable & strictly formatted

The original I/O mechanism is part of the problem specification. Never convert file I/O to stdin/stdout or vice versa. Preserve exact input/output filenames and case. Preserve `problem.xml` judging `input-file`/`output-file` values and `problem-properties.json` `inputFile`/`outputFile` values. If standard I/O is specified, do not invent filenames. If file I/O is specified, generated solution/brute/benchmark/protected execution must use the exact filenames. All test inputs and outputs must adhere strictly to the problem format with zero trailing spaces, no redundant blank lines, and exactly one trailing newline at EOF. Any mismatch requires a source-level fix and regeneration.

## Bilingual tutorial — required

The successful default package contains both English and Vietnamese tutorials whenever tutorials are supported. Preserve supplied tutorial text in its source language and faithfully translate the missing default language. Keep problem.xml, tutorial files and problem-properties.json synchronized.
