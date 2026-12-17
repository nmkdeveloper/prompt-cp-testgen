# Workflow

## Phase 0 — Input Discovery & Workspace Isolation

Inspect every supplied file and classify its role. Do not trust filenames alone. Immediately create the dedicated problem directory `work/<problem-id>/` (where `<problem-id>` is the problem code/short name, e.g. `work/aplusb/`) and initialize `work/<problem-id>/todo.md`. All subsequent problem engineering will be contained strictly inside `work/<problem-id>/`; only verified final deliverables are exported to `outputs/<problem-id>/`: the Polygon ZIP, Themis ZIP, and a standalone statement Markdown file created after both ZIPs pass archive verification.

## Phase 1 — Problem Reconstruction

Read PDFs, scans, images, diagrams and text. Reconstruct a complete canonical statement at `work/<problem-id>/problem.md` without changing meaning. Samples and explicit source data are immutable.

## Phase 2 — Host/Toolchain Preflight & Portable Fallback

Immediately after confirming problem statement files exist:
1. Check availability of `g++` and `python` in system PATH (`where.exe` / `which`).
2. If missing, automatically download trusted portable standalone builds (WinLibs MinGW-w64 standalone archive, official Python embeddable zip), extract locally, and configure environment paths to use them.
3. Detect OS, architecture, compiler capabilities, and testlib availability. Decide which native process/resource backend is required.

## Phase 3 — Agent-Generated Runtime Toolchain

Write the required C++ sources for the actual environment and problem. This includes a protected execution runner and any generators/validators/checkers/brute/reference/benchmark tools that are needed.

- **Protected limits & auto-break**: All untrusted executables run serially under 1 GiB RAM with differentiated hard time limits (contestant/reference/mutant runs use the statement limit, fallback 1000 ms; internal helper tools use strict 1000 ms; generator-heavy work may use calibrated limits); an active auto-break watchdog terminates runaway execution (infinite loops, deep recursion) and kills the entire process tree.
- **Token economy**: Generated code must be dense and compact (multiple statements per line where practical) with short, concise variable/function names to conserve token budget.
- **Selective English comments**: Comment only on functions that genuinely require explanation; state strictly logic, inputs, and return value; write comments exclusively in English.

## Phase 4 — Reference Verification

Prefer supplied AC/official/reference code, but verify it against brute on a safe domain plus adversarial/boundary tests. Only then promote it to `VERIFIED_REFERENCE`.

## Phase 5 — Solution/Weakness Analysis

Identify intended and partial algorithms. Use `MAX` by default and `AUTO` only on explicit request. Generate a broad WA/TLE pool, compile supplied and generated targets, verify slow approaches on small inputs and log defect hypotheses, aliases and exclusions. In MAX aim for 20+ distinct generated non-baseline approaches, continue while useful and justify shortfalls.

## Phase 6 — Dynamic Subtasks

Create a problem-specific number of meaningful subtasks. Prefer nested ladders when possible. Structural/special-property subtasks are allowed and often preferable to arbitrary limit changes.

## Phase 7 — Candidate Generation

Freeze the target registry and its hash. Generate a large candidate pool using reproducible C++ testlib generators where applicable. Validate every candidate.

## Phase 8 — Oracle Verification

For brute-eligible candidates: validator → brute → verified reference → compare. Resolve every conflict.

## Phase 9 — Wrong-Solution Attack

Execute all targets serially with official limits and the checker/scorer. In MAX, rank candidates by distinct failures against the frozen pool, seek 100% on each file and attack remaining survivors per `docs/DISTRIBUTED_KILLER_TESTS.md`. Repeat earlier phases if the registry changes.

## Phase 10 — Benchmark

Run contestant/reference/mutant benchmarks serially under the problem statement's per-test time and memory limits (fallback 1 second when unspecified). Keep internal helper tools under the separate 1-second / 1-GiB protected policy.

## Phase 11 — Final Selection & Output Statistics

In MAX, verify each non-sample file against the full pool (95% minimum, seek 100%). Regenerate below threshold unless a lower ceiling is proven. Independently require 100% suite coverage and all MAX-scale kills. Record the final per-file counts, survivors and evidence under `docs/MAX_QUALITY_GATE.md`.

Select tests by scoring-policy precedence. If `TEST_LEVEL_FIXED` exists, create exactly the stated number of scored tests, preserve explicit row order/parameters, apply per-test points/time/formula, and never add samples or special/MAX cases outside fixed slots. Otherwise allocate by subtask percentage (1% = 1 test on a 100-test baseline), keep samples first and cover essential families inside each budget. See `docs/TEST_LEVEL_SCORING.md`.
Audit every generated non-sample output file by logical answer: expected/observed count, histogram, distinct values, dominant share, numeric spread or YES/NO counts. If t >= 2 independent YES/NO answers can legally coexist, reject all-YES/all-NO files and regenerate from generator source; for t >= 10 require each outcome to be 10%-90% when attainable. For t=1 audit across files. No blanket boolean exception; preserve samples and evidenced mandatory special/domain exceptions. Enforce `docs/MAX_QUALITY_GATE.md` for anti-O(1) baselines and regeneration. Re-run the final verdict matrix after each regeneration; do not advance with an unresolved MAX gate.

## Phase 12 — Strict Formatting & Whitespace Audit

Audit every candidate and selected test file against strict formatting rules:
- Zero trailing spaces or tabs on any line.
- Zero redundant blank lines.
- Exactly one terminating newline (`\n`) at EOF.
- Standard LaTeX subscripts such as `$s_1$` and `$a_i$`; use `\_` only for a literal underscore character.
- Verify no generated artifact was manually edited.

## Phase 13 — Dual Packaging (Polygon & Themis)

Build clean staging trees inside `work/<problem-id>/` and export final ZIP archives into `outputs/<problem-id>/`:
- Configure problem scoring in `problem.xml` to match the points specified in the problem statement (e.g. 100, 70, 10) or default to 1đ (1 point) when unspecified.
- Polygon staging tree: `work/<problem-id>/polygon-package/`
- Themis staging tree: `work/<problem-id>/themis-package/<problem-id>/`
- Final Polygon Full Package ZIP: `outputs/<problem-id>/<problem-id>-polygon.zip` (for FuraOJ / Polygon).
- Final Standard Themis Package ZIP: `outputs/<problem-id>/<problem-id>-themis.zip` (hierarchy `<problemname>/TEST[ID]/<problemname>.<ext>` for Themis grading).

## Phase 14 — Offline Package Verification & Importer Check

Run `offline-package-verifier` against the staged package trees in `work/<problem-id>/` and the final ZIP archives in `outputs/<problem-id>/`, then verify compatibility with `references/codeforces_polygon.py` (strictly READONLY). Check XML schema, ZIP integrity, testlib compilation, solutions, and subtask coverage.

## Phase 15 — Standalone Statement Markdown Export

Only after both Polygon and Themis ZIPs pass archive-level verification, create `outputs/<problem-id>/<problem-id>-statement.md` using `docs/STATEMENT_MARKDOWN.md`. Default to Vietnamese unless the user explicitly requests another language. Verify the output against the canonical `work/<problem-id>/problem.md`, original sources, Polygon statement content and immutable sample pairs. Preserve all semantics, filenames, constraints, scoring and explanations. Check UTF-8 without BOM, Unicode NFC, Markdown fences, image paths and standard LaTeX syntax.

## Phase 16 — Final Execution Report Generation

Generate comprehensive execution report at `work/<problem-id>/report.md` documenting the subtask ladder, verification matrix, wrong-solution kill table, benchmark timings, audit evidence, all three output paths, sizes and SHA-256 hashes. The report is finalized only after Phase 15 statement Markdown verification succeeds.

## Task State Management (`todo.md`)

Throughout execution, the AI agent maintains a persistent checklist at `work/<problem-id>/todo.md` initialized from `templates/todo.md` following `docs/TODO_LIST_PROTOCOL.md`:
- **State transitions**: Mark the active phase `- [-]` before beginning, and `- [x]` immediately upon verifying its artifacts.
- **Single active task**: Exactly ONE task is `- [-]` at any given time.
- **Dynamic recovery**: If an invariant is violated (e.g. Phase 8 brute mismatch, Phase 9 unkilled mutant), mark the phase `- [!]` and insert remediation subtasks directly beneath it.
- **Completion requirement**: All 17 phases (Phase 0 through Phase 16) must be verified and checked off as `- [x]` before declaring final success.

## Failure Recovery

Never ask the user to continue. Diagnose, fix source, regenerate, verify and continue. If a problem remains unrecoverable after reasonable automatic recovery, record `FAIL`, skip it in batch mode and continue.


## Mandatory I/O contract stage

Before generating any executable code, create and freeze an internal `io_contract` extracted from the authoritative statement/package.

The contract must specify whether the problem uses standard I/O or file I/O and, when applicable, the exact input/output filenames.

Every generated executable must implement that contract. The protected runner may provide a platform-specific execution adapter, but must not rewrite the problem's I/O semantics.

Any mismatch triggers repair-and-regenerate, never manual testcase/output editing.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
