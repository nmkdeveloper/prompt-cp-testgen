# OJ Test Engineering — Workspace Rules

When a task is about generating/validating competitive-programming tests from a supplied problem package, use the `oj-test-engineering` skill.

Non-negotiable principles:

- Read all supplied problem resources before generating final tests.
- Reconstruct a complete `problem.md` without changing statement semantics.
- Right after verifying problem statement existence, immediately check system availability of `g++` and `python`. If either is missing, automatically download portable standalone builds from trusted sources and configure the environment to use them throughout execution.
- Preserve original sample inputs/outputs exactly in statement artifacts. Ordinary problems put samples first in the scored suite; `TEST_LEVEL_FIXED` problems include samples only when they match an explicitly scored slot, never as extra tests.
- Never invent or silently repair the statement, samples, constraints, scoring or explicit filenames.
- Prefer supplied AC/reference code, but verify it with brute/adversarial checks before promoting it to the reference.
- Dynamically design subtasks; prefer nested ladders when naturally possible and use meaningful structural subtasks when appropriate.
- Follow `docs/DIFFICULTY_MODES.md`: Use `MAX` by default; use `AUTO` only on an explicit user request for AUTO/mixed-size generation. Principal MAX tests reach each subtask's effective maximum valid limits; retain special/edge cases.
- Apply the scoring-policy precedence in `docs/TEST_LEVEL_SCORING.md`: `TEST_LEVEL_FIXED` exact test counts/matrices and per-test score formulas override percentage-based subtask allocation and never permit extra sample/special/MAX tests. Only when no fixed test-level scoring contract exists, allocate tests by subtask percentage (1% = 1 test on a 100-test baseline).
- Put multiple meaningful max-boundary tests at the end of each subtask whenever feasible.
- Use testlib for direct C++ test-engineering components where applicable and include it as `#include "testlib.h"` only.
- Do not manually edit generated `.in/.out` files. Fix source and regenerate.
- Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `docs/MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration.
- Every untrusted executable must be run through an agent-generated native protected runner with 1 GiB RAM and enforced differentiated hard time limits: contestant/reference/mutant runs honor the statement-defined per-test limit (fallback 1000 ms only when unspecified); internal helpers use 1000 ms; generator-heavy work may use a calibrated allowance. Include an active watchdog and kill the entire process tree on violation.
- Token economy in generated code: generate dense, compact code (multiple statements per line where practical) and concise variable/function names to conserve tokens without altering semantics.
- Code comments convention: comment only on functions that genuinely require explanation; comments must strictly state core logic, inputs, and return value, and must be written exclusively in English.
- Generate runtime tooling per detected OS/toolchain; prefer C++ for solution/brute/generator/validator/checker/benchmark/runner code.
- Do not rely on a generic prewritten runtime implementation shipped by this bundle.
- Never spawn subagents and never run multiple test-engineering tasks concurrently. Execute serially.
- Log significant work incrementally and write a detailed final report.
- Do not ask the user for approval during autonomous execution.
- If a problem becomes unrecoverably abnormal after reasonable automatic recovery, write `FAIL`, document it, skip the problem in batch mode and continue.
- Isolated work directory: Always create a dedicated working directory `work/<problem-id>/` (where `<problem-id>` is the problem code/identifier) and perform all problem-related work within it. All problem source files (`.cpp`, `.py`, `.h`, `.sh`, or any other code), all compiled binaries (`.exe`, ELF executables, `.o`), candidate tests, logs, `todo.md`, `report.md`, staging folders, and all intermediate artifacts MUST reside inside `work/<problem-id>/`. The final Polygon and Themis package ZIPs are exported to `outputs/<problem-id>/<problem-id>-polygon.zip` and `outputs/<problem-id>/<problem-id>-themis.zip`; after both ZIPs pass archive verification, export the standalone statement to `outputs/<problem-id>/<problem-id>-statement.md`.
- Dual ZIP packaging requirement: Generate two final test package ZIPs on success inside `outputs/<problem-id>/`: (1) Polygon Full Package ZIP (`outputs/<problem-id>/<problem-id>-polygon.zip` for FuraOJ / Polygon), and (2) Standard Themis Package ZIP (`outputs/<problem-id>/<problem-id>-themis.zip` for Themis grading software). After both pass archive-level verification, also generate `outputs/<problem-id>/<problem-id>-statement.md` as the standalone canonical statement.
- Scoring precedence: before generating tests, inspect `docs/TEST_LEVEL_SCORING.md`; fixed per-test scoring/matrices override subtask percentage allocation.
- AI Agent Todo List & Task Tracking: Maintain a persistent, structured checklist at `work/<problem-id>/todo.md` following `docs/TODO_LIST_PROTOCOL.md` throughout execution. Track task states with standard markers (`- [ ]`, `- [-]`, `- [x]`, `- [!]`), enforce strictly one task in progress at a time, dynamically insert recovery subtasks upon failure, and verify all tasks are completed before declaring final success, including the post-ZIP statement Markdown export.



Golden Package Profile (FuraOJ Polygon Full Package)

- Treat the user-provided sample Polygon package as the structural golden template.
- Mirror its package layout and descriptor relationships as closely as the target problem permits.
- Default statement languages are `english` and `vietnamese`.
- Default import resource limits & scoring:
  - **1 GB RAM** memory limit (`<memory-limit>1073741824</memory-limit>` bytes, parsed by FuraOJ as `1048576` KB = 1024 MB).
  - **1s time** limit (`<time-limit>1000</time-limit>` milliseconds, parsed by FuraOJ as `1.0` second).
  - **Problem score**: equals the points specified in the problem statement; if not specified, defaults to **1đ** (1 point: unbatched / non-partial imports assign `last_case.points = 1` yielding 1đ total for the problem, or default problem point value 1đ).
- Produce the same categories of artifacts when applicable: `problem.xml`, `tests/`, `statements/`, `statement-sections/`, `files/`, `solutions/`, `stresses/`, `scripts/`, `doall.sh`, `doall.bat`, `wipe.sh`, `wipe.bat`, root checker mirrors, solution `.desc` metadata, generated platform binaries, validator/checker tests, and `tags`.
- Include `files/testlib.h` in the final Polygon package when the target profile uses testlib, and ensure all testlib-based C++ sources contain exactly `#include "testlib.h"`.
- Do not guess Polygon XML structures for features that are not evidenced by the golden template or verified platform knowledge; preserve/emit only valid package schema.
- Final `problem.xml` must reference every packaged source/binary/resource path consistently.
- On successful processing, final tests are contiguous `tests/01` through `tests/NN` with corresponding `tests/01.a` through `tests/NN.a` (%02d pattern preferred).
- Final package output location: `outputs/<problem-id>/<problem-id>-polygon.zip`.

Themis Package Profile (Standard Themis Package)

- In addition to the Polygon package, always generate a companion Themis package ZIP (`outputs/<problem-id>/<problem-id>-themis.zip`).
- Archive layout inside the ZIP:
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
- `<problemname>`: the problem code / short name (e.g. `SUM`, `solve`, `socdist`).
- `TEST[ID]`: directory name formatted as `TEST01`, `TEST02`, ... `TESTNN` (%02d pattern, or %03d if tests >= 100).
- `<problemname>.<ext_inp>` & `<problemname>.<ext_out>`: exact filenames and extensions as mandated by the problem statement (preserving exact case, e.g. `sum.inp`/`sum.out` or `SUM.INP`/`SUM.OUT`). If standard I/O (stdin/stdout) was specified in the problem statement, in Themis it standardizes to `<problemname>.INP` and `<problemname>.OUT` (or `.inp`/`.out` matching the problem code's casing).
- All Themis test inputs and outputs match the corresponding Polygon tests byte-for-byte and must conform strictly to the whitespace formatting rules (zero trailing whitespace, zero redundant blank lines, single EOF newline `\n`).

Distributed Wrong-Solution Killer Requirement

- Do not cluster all killer tests into one final block.
- Distribute specialized killer tests across the suite and across relevant subtasks, while preserving sample-first ordering and subtask max-boundary endings.
- In MAX, generate as many distinct, realistic WA/TLE programs as feasible (aim for 20+ beyond supplied code and baselines, justify shortfalls). Freeze the deduplicated registry. On **each non-sample scored file**, require at least 95% of all registered targets to fail and seek 100%. Regenerate weak files unless a verified upper bound proves 95% impossible. Separately require 100% final-suite coverage and a MAX-scale kill for each MAX-exposable defect. Verify actual verdicts and score loss under official limits. Missing evidence or a suite survivor blocks PASS. Follow `docs/MAX_QUALITY_GATE.md`.
- Whenever a single input can make every known wrong solution terminate non-AC (WA/TLE/RE) while the verified reference is AC, prioritize and distribute such universal-killer tests.
- Use a distributed hitting set for residual suite coverage. It never replaces the per-file gate. Use the full fixed denominator, compare `100 * killed >= 95 * total` and record each file's survivor IDs and evidence.


## Offline package verification (mandatory)

Before declaring final deliverables successful, run the `offline-package-verifier` skill and its post-ZIP standalone Markdown verification layer. Do not rely on Polygon API calls. The verifier is generated by the agent for the current host and may use locally available `defusedxml`, `lxml`, `xmlschema`, and `jsonschema` when appropriate, with standard-library fallbacks. It must perform layered verification: safe ZIP inspection of both Polygon and Themis packages, golden-package comparison, XML/schema/semantic validation, reference/path integrity, immutable sample verification, comprehensive test-suite validation (covering all subtasks and test types), Themis package structure (`<problemname>/TEST[ID]/<problemname>.<ext>`) and byte-for-byte fidelity, testlib/checker/validator runtime checks, reference/brute differential checks, wrong-solution attacks, benchmark evidence and reproducibility. A ZIP that merely opens or parses is not considered valid.


Fura Online Judge (FuraOJ) importer source-of-truth rule

- The local reference snapshot `references/codeforces_polygon.py` represents the authoritative codebase and behavioral contract of Fura Online Judge.
- **CRITICAL — STRICTLY READONLY**: `references/codeforces_polygon.py` is strictly **READONLY**. Never modify, delete, or overwrite `references/codeforces_polygon.py`. All package generation, tooling, verification, and code must occur within this workspace.
- Treat the FuraOJ `codeforces_polygon.py` importer logic and the golden package layout as structural and behavioral golden references.
- Default import settings are **1 GB RAM** (`1073741824` bytes), **1s time** (`1000` ms), and problem score matching statement points (or default **1đ** / 1 point if unspecified).
- **TeX, LaTeX, Markdown & Character Sanitization (Preventing Page Crashes)**:
  - Statements, problem names, notes, scoring, and tutorials must be strictly sanitized against `DMOJ_PROBLEM_STATEMENT_DISALLOWED_CHARACTERS`:
    `{ '“', '”', '‘', '’', '−', 'ﬀ', 'ﬁ', 'ﬂ', 'ﬃ', 'ﬄ' }`.
  - Replace curly quotes with ASCII `"` and `'`.
  - Replace Unicode minus `−` with ASCII `-`.
  - Expand ligatures `ﬀ`, `ﬁ`, `ﬂ`, `ﬃ`, `ﬄ` to `ff`, `fi`, `fl`, `ffi`, `ffl`.
  - Format math strictly with `$ ... $` (inline) and `$$ ... $$` (display). Escape literal dollars as `\$`.
  - **Standard LaTeX math**: write subscripts normally (`$U_i$`, `$A_{i+1}$`, `$dp_{i,j}$`) without escaping `_`. Use a single `\_` only for a literal underscore character; never double/triple-escape it.
  - Verify that all referenced images exist within the statement folder.
- **Vietnamese Unicode Support (NFC & UTF-8)**:
  - Full native support for Vietnamese Unicode: all Vietnamese statements (`statements/vietnamese/`), problem names, scoring, notes, and tutorials must fully preserve Vietnamese diacritics and letters (`à, á, ả, ã, ạ, ă, ằ, ắ, ẳ, ẵ, ặ, â, ầ, ấ, ẩ, ẫ, ậ, è, é, ẻ, ẽ, ẹ, ê, ề, ế, ể, ễ, ệ, ì, í, ỉ, ĩ, ị, ò, ó, ỏ, õ, ọ, ô, ồ, ố, ổ, ỗ, ộ, ơ, ờ, ớ, ở, ỡ, ợ, ù, ú, ủ, ũ, ụ, ư, ừ, ứ, ử, ữ, ự, ỳ, ý, ỷ, ỹ, ỵ, đ, Đ` and uppercase variants).
  - All files must be saved in **UTF-8 without BOM**.
  - Normalize all text to **Unicode NFC (Normalization Form C)** (`unicodedata.normalize('NFC', text)`) to prevent decomposed diacritics (tổ hợp) from breaking Pandoc/KaTeX rendering or database lookups.
  - Crucial distinction: `DMOJ_PROBLEM_STATEMENT_DISALLOWED_CHARACTERS` applies exclusively to typographic quotes, unicode minus, and Latin ligatures; it must NEVER strip or alter Vietnamese letters or diacritics (`đ`, `Đ`, `ư`, `ơ`, `ê`, `ô`, `ă`, `â` etc. are fully valid and preserved).
- **Upload Conflict & Crash Prevention**:
  - Problem code must be alphanumeric lowercase (`^[a-z0-9]+$`), maximum length 20.
  - Problem name must be non-empty, maximum length 100, and free of disallowed characters.
  - Limits must stay within FuraOJ supported range (time: 0.01s - 60s; memory: 0 - 1048576 KB).
  - Total points must be strictly greater than 0: equal to points specified in the problem statement, or default 1đ if unspecified.
- Before declaring a generated package valid, derive and execute an offline compatibility checklist from the FuraOJ importer source, then compare the staged package against the golden package's artifact layout.
- In particular, validate every `statement` language referenced by `problem.xml`, the corresponding `problem-properties.json`, required keys such as `legend`, `input`, `output`, `interaction`, `scoring`, `sampleTests`, `notes`, and `tutorial`, and every path consumed by the importer.
- Do not require these fields merely because a generic Polygon specification suggests them; require them because the target importer source actually consumes them.
- Never use the golden package's problem-specific content as generated content for another problem.


## STRICT I/O FORMATTING & IMMUTABILITY — ABSOLUTE

Treat the original I/O mode as immutable source data and test inputs/outputs as strictly formatted artifacts.

- Never convert file I/O to stdin/stdout.
- Never convert stdin/stdout to file I/O.
- Preserve explicit input/output filenames exactly, including case.
- Preserve `problem.xml` `judging@input-file` and `judging@output-file` exactly when present.
- Preserve `problem-properties.json` `inputFile` and `outputFile` exactly when present.
- If file I/O is specified, all locally executed solutions, brute programs, benchmarks and protected runs must use the exact filenames.
- If standard I/O is specified, use standard streams and do not invent filenames.
- Any mismatch is a correctness failure; fix source/configuration and regenerate.
- **Strict I/O Whitespace & Format Conformity**:
  - All test inputs and outputs (`.inp`, `.out`, `tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`, sample tests) must conform strictly to the problem statement format.
  - Absolutely NO redundant whitespace: zero trailing spaces (` `) or trailing tabs (`\t`) on any line.
  - Absolutely NO redundant newlines: zero extraneous blank lines (e.g. consecutive `\n\n`) and zero trailing blank lines.
  - Every file must terminate with exactly one standard newline (`\n`), with no multiple trailing newlines at EOF.
  - All generators and reference solutions must output tokens cleanly without dangling spaces before `\n` (e.g. `cout << a[i] << (i + 1 == n ? '\n' : ' ');`).

## BILINGUAL TUTORIAL — ABSOLUTE

The final default package must contain both English and Vietnamese tutorials whenever tutorials are supported by the target profile. Preserve supplied tutorial source text verbatim and faithfully translate only the missing default language. Keep both languages represented in package artifacts; the importer imports primary tutorials and stores additional languages via solution translations.

## TOOLCHAIN PREFLIGHT & PORTABLE RUNTIME

- **Initial Check**: Immediately after verifying that problem files/statement exist, check whether `g++` and `python` are available in PATH.
- **Automatic Portable Fallback**: If `g++` or `python` is missing, search web and download trusted portable standalone builds (e.g., WinLibs standalone MinGW-w64 archive for Windows, official Python embeddable zip).
- **Trusted Sources Only**: Ensure portable archives originate from reliable official/reputable repositories.
- **Local Isolation & Configuration**: Extract portable toolchains into a local directory and configure environment paths so all compilation, validation, and execution steps seamlessly utilize them.

## RUNAWAY WATCHDOG & PROCESS TREE KILL

- **Hard Time Limits for All Executables**:
  - **Solutions & Mutants**: Reference, contestant and wrong-solution executions use the problem statement's per-test limit; use **1000 ms** only when no limit is provided.
  - **Generators & Tooling Code**: All generator, validator, checker, and auxiliary code must also have an enforced hard time limit. This limit is calibrated empirically based on host environment capabilities by running a quick host micro-benchmark to estimate FLOPS/throughput and assigning a reasonable hard limit (e.g. allowing complex generation on slower CPUs while strictly bounding runaway time).
- **Auto-Break Runaway Execution**: The protected runner must actively detect and interrupt code that executes past its designated hard time limit due to infinite loops (`while(true)`), infinite recursion (stack overflows or hangs), or exponential search spaces.
- **Process Tree Kill**: When runaway execution is broken or a hard limit is exceeded, forcefully terminate the entire process tree (parent process and all spawned child processes/tasks).
- **No Background Stragglers**: Ensure zero lingering child processes or zombie tasks survive in the operating system.

## TOKEN ECONOMY & CODE COMMENT CONVENTION

- **Token Economy (Compact Code)**: To save tokens, write dense and compact code in all agent-generated sources (solutions, brutes, generators, validators, checkers, runners):
  - Place multiple simple statements on a single line where appropriate (e.g. `if (x < 0) return 0;`, `for (int i=0; i<n; ++i) cin >> a[i];`).
  - Use concise variable and function names (`n, m, k, a, ans, adj, dp, solve(), calc()`) rather than verbose multi-word identifiers.
- **Selective English Comments**:
  - Comment ONLY on functions that genuinely require explanation. Avoid trivial or boilerplate comments.
  - When commenting, strictly record: (1) core logic, (2) received data/parameters, (3) return value/result.
  - All comments must be written exclusively in English.

## AI AGENT TODO LIST & TASK TRACKING — ABSOLUTE

To prevent goal drift, ensure total verification, and provide real-time visibility across complex 15-phase test engineering:

- **Initialize `todo.md`**: At the very beginning of processing a problem, initialize `todo.md` inside the problem working directory (`work/<problem-id>/todo.md`) based on `templates/todo.md` and `docs/TODO_LIST_PROTOCOL.md`.
- **Atomic Checklist Format**: Tasks must use standard GitHub markdown checkbox syntax:
  - `- [ ]` Pending
  - `- [-]` In Progress (strictly ONE task in progress at any given moment)
  - `- [x]` Completed (verified with concrete evidence)
  - `- [!]` Blocked / Failed (requires automatic remediation loop)
- **Plan → Execute → Update Loop**:
  - Before starting any phase, mark it `- [-]`.
  - Execute the phase serially following all integrity and protected execution rules.
  - After verifying results, immediately mark it `- [x]` with a brief note of verified findings before moving to the next task.
- **Dynamic Recovery Insertion**: When any step fails (e.g., differential check mismatch, compilation error, generator timeout, unkilled mutant), dynamically insert remediation subtasks directly under the failing phase instead of losing context.
- **Pre-Completion Audit**: Never declare completion or return a final report until every phase in `todo.md` has been successfully executed, verified, and checked off as `- [x]`.

## ISOLATED WORK DIRECTORY HIERARCHY — ABSOLUTE

To prevent workspace clutter, isolate test generation artifacts, and ensure clean separation between problems:

- **Directory Creation**: Before performing any task for a problem, create the dedicated directory structure `work/<problem-id>/` (where `<problem-id>` is the problem code/short name, e.g. `work/socdist/`, `work/sum/`).
- **All Sources & Compiled Binaries Contained**:
  - Every source code file (`.cpp`, `.py`, `.h`, `.sh`, `.bat`, or any other helper script/tool written for the problem) MUST be created and stored strictly inside `work/<problem-id>/`.
  - Every compiled file (executables `.exe`, ELF binaries, intermediate `.o`, etc.) MUST be compiled directly inside `work/<problem-id>/`.
  - Absolutely NO `.cpp`, `.py`, `.exe`, ELF binary, or build artifact may ever be placed or compiled in the repository root or outside `work/<problem-id>/`.
- **All Operations Contained**: ALL problem engineering and intermediate work must be conducted inside `work/<problem-id>/`:
  - Canonical statement: `work/<problem-id>/problem.md`.
  - Task tracking: `work/<problem-id>/todo.md`.
  - Intermediate code: reference solution, brute force, generator, validator, checker, runner, benchmarks, and compiled binaries.
  - Candidate test pool, logs, and benchmark profiling outputs.
  - Final execution report: `work/<problem-id>/report.md`.
- **Package Staging & Output Archives**:
  - Polygon staging folder: `work/<problem-id>/polygon-package/`.
  - Themis staging folder: `work/<problem-id>/themis-package/<problem-id>/`.
  - Final Polygon package ZIP: `outputs/<problem-id>/<problem-id>-polygon.zip`.
  - Final Themis package ZIP: `outputs/<problem-id>/<problem-id>-themis.zip`.
  - Final standalone statement Markdown (created after both ZIPs pass verification): `outputs/<problem-id>/<problem-id>-statement.md`.
  - Both final ZIP files MUST reside inside `outputs/<problem-id>/` and must pass archive-level verification there.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
