# OJ Test Engineering Report

## Final status

**STATUS: {{STATUS}}**

## Problem

- Problem: {{PROBLEM}}
- Input source: {{INPUT_SOURCE}}
- Reconstructed statement: `problem.md`
- Samples: {{SAMPLE_COUNT}}
- Subtasks: {{SUBTASK_COUNT}}
- Scoring mode: {{SCORING_MODE}}
- Final tests: {{FINAL_TEST_COUNT}} (official target: {{OFFICIAL_TEST_COUNT}})
- Difficulty mode: {{DIFFICULTY_MODE}} (MAX by default; AUTO only when explicitly requested)
- Problem score: {{PROBLEM_SCORE}} (statement points or 1đ default)
- Candidate tests generated: {{CANDIDATE_COUNT}}
- Brute-verified candidates: {{BRUTE_VERIFIED_COUNT}}

## Reference

| Candidate | Type | Verified | Brute scope | Adversarial | Benchmark |
|---|---|---|---:|---|---|
| {{REFERENCE_SOURCE}} | {{REFERENCE_TYPE}} | {{REFERENCE_STATUS}} | {{BRUTE_SCOPE}} | {{ADVERSARIAL_STATUS}} | {{BENCHMARK_STATUS}} |

## Test count allocation by active scoring mode

| ID | Score mode / percentage | Target tests | Actual tests | Sample slot match | Special-case coverage | Max-boundary tests | Deviation reason |
|---|---:|---:|---:|---:|---|---:|---|
| {{TEST_ALLOCATION_ROWS}} |

## Test-Level Scoring Audit (when `TEST_LEVEL_FIXED`)

- Scoring mode: {{SCORING_MODE}}
- Official tests / generated tests: {{OFFICIAL_TEST_COUNT}} / {{FINAL_TEST_COUNT}}
- Per-test time limit: {{PER_TEST_TIME_LIMIT}}
- Per-test maximum / total maximum points: {{PER_TEST_MAX_POINTS}} / {{TOTAL_MAX_POINTS}}
- Scorer formula and branch audit: {{SCORER_FORMULA_AUDIT}}
- RGK/RTS/reference/awarded-points matrix: {{RGK_RTS_MATRIX}}
- Samples included as official slots / omitted from scored suite: {{SAMPLE_SLOT_MATCHES}} / {{SAMPLES_OMITTED}}

## Subtasks

| ID | Restriction | Effective maximum limits | Tests reaching maxima | Special-case families | Status |
|---|---|---|---|---|---|
| {{SUBTASK_ROWS}} |

## Wrong solutions / mutants

| ID | Type / defect | AC count | WA/TLE/RE/MLE count | Subtask survival / score | Killer IDs | MAX killer IDs | Status |
|---|---|---:|---:|---|---|---|---|
| {{WRONG_ROWS}} |

- Registered meaningful targets / killed: {{TARGET_COUNT}} / {{KILLED_COUNT}}
- Suite kill rate (%): {{KILL_RATE_PERCENT}} (MAX requires 100%)
- Survivor IDs / unresolved targets: {{SURVIVOR_IDS}} / {{UNRESOLVED_TARGET_IDS}}
- MAX-eligible targets / MAX-killed: {{MAX_ELIGIBLE_COUNT}} / {{MAX_KILLED_COUNT}}
- MAX survivor IDs: {{MAX_SURVIVOR_IDS}}
- Target registry, source hashes and exclusion evidence: {{TARGET_REGISTRY_PATH}}
- Complete final per-test verdict/score matrix and hash: {{VERDICT_MATRIX_PATH}} / {{VERDICT_MATRIX_SHA256}}
- Constant and cheap-heuristic baseline audit: {{BASELINE_STATUS}}

## MAX per-file kill rates

- Registry SHA-256 and audit of families, aliases, rejected variants and stopping reasons — {{TARGET_REGISTRY_SHA256}} / {{TARGET_POOL_AUDIT}}
- Distinct generated non-baselines (goal 20+), WA / TLE hypotheses, evidence for gaps — {{GENERATED_COUNT}} / {{WA_HYPOTHESES}} / {{TLE_HYPOTHESES}} / {{SHORTFALL_EVIDENCE}}

| Test ID | Subtask / slot | K / full N | Rate | WA / TLE / other failures | Surviving IDs | Status | Bound, proof and search evidence if below 95% |
|---|---|---|---|---|---|---|---|
| {{PER_TEST_KILL_ROWS}} |

- By subtask and overall, show weakest IDs, total files, files reaching 95%, universal files and exceptions — {{PER_FILE_KILL_SUMMARY}}
- Repeat-run evidence for timeouts and official limits — {{TLE_EVIDENCE}}
- Independent per-file verification (use exact counts) — {{PER_FILE_KILL_GATE}}

## Answer distribution & Output statistics

| Test ID | Subtask / role | Expected / actual answers | YES / NO (if binary) | Distinct | Dominant share | Min / max (if numeric) | Status / exception evidence |
|---|---|---|---|---:|---:|---|---|
| {{PER_TEST_OUTPUT_STAT_ROWS}} |

- Full histograms, test hashes and aggregate statistics: {{OUTPUT_STATISTICS_PATH}}
- Regeneration count / history: {{REGENERATION_COUNT}} / {{REGENERATION_HISTORY_PATH}}
- Per-file output quality gate: {{OUTPUT_AUDIT_STATUS}}
- MAX quality gate: {{MAX_QUALITY_GATE_STATUS}}


- Unique answers: {{UNIQUE_ANSWERS}}
- Duplicate-answer tests: {{DUPLICATE_ANSWER_TESTS}}
- Zero/no-solution cases: {{ZERO_CASES}}
- Output distribution statistics: {{OUTPUT_DISTRIBUTION_AUDIT}}
- Generator regeneration loop triggered: {{GENERATOR_REGENERATION_TRIGGERED}}
- Distribution notes: {{ANSWER_DISTRIBUTION}}

## Verification

- Test count matches active scoring mode (`TEST_LEVEL_FIXED` exact count/matrix or percentage allocation): {{TEST_COUNT_POLICY_STATUS}}
- Per-test scoring formula and branch audit (if applicable): {{TEST_LEVEL_SCORING_STATUS}}
- Test-level matrix, RGK/RTS and per-test points/time (if applicable): {{TEST_LEVEL_AUDIT_STATUS}}
- Output statistics & anti-O(1) diversity: {{OUTPUT_DIVERSITY_STATUS}}
- Problem score matches statement/default: {{PROBLEM_SCORE_STATUS}}
- Validator: {{VALIDATOR_STATUS}}
- Reference on all final tests: {{REFERENCE_FINAL_STATUS}}
- Brute/reference differential: {{BRUTE_FINAL_STATUS}}
- Wrong-solution audit: {{WRONG_STATUS}}
- Independent recomputation of final packaged statistics and verification of final verdict matrix: {{FINAL_EVIDENCE_STATUS}}
- Applicable quality gates under `docs/MAX_QUALITY_GATE.md`: {{QUALITY_GATE_STATUS}}
- Benchmark: {{BENCHMARK_STATUS}}
- Manual testcase editing detected: {{MANUAL_EDIT_STATUS}}
- Strict I/O whitespace compliance: {{IO_WHITESPACE_STATUS}}
- Standard LaTeX syntax (subscripts, literal underscores, balanced delimiters): {{LATEX_STATUS}}
- TeX/Markdown/Characters sanitization: {{STATEMENT_SANITIZATION_STATUS}}
- Vietnamese Unicode (NFC/UTF-8): {{VIETNAMESE_UNICODE_STATUS}}

## Packaging & Final Statement (Three Deliverables)

- Polygon staging: `{{PACKAGE_DIR}}`
- Polygon ZIP: `{{POLYGON_ZIP_PATH}}`
- Themis staging: `{{THEMIS_PACKAGE_DIR}}`
- Themis ZIP: `{{THEMIS_ZIP_PATH}}`
- Polygon package audit: {{POLYGON_PACKAGE_STATUS}}
- Themis package audit: {{THEMIS_PACKAGE_STATUS}}
- Polygon output ZIP SHA-256: {{POLYGON_ZIP_SHA256}}
- Themis output ZIP SHA-256: {{THEMIS_ZIP_SHA256}}
- Standalone statement Markdown: `{{STATEMENT_MD_PATH}}`
- Statement Markdown size: {{STATEMENT_MD_SIZE}}
- Statement Markdown SHA-256: {{STATEMENT_MD_SHA256}}
- Statement Markdown audit: {{STATEMENT_MD_STATUS}}
- Output directory: `outputs/<problem-id>/`

## Recovery / anomalies

{{RECOVERY_LOG}}

## Notes

{{NOTES}}


## I/O Contract

| Field | Value |
|---|---|
| I/O method | standard / file |
| Input filename | exact source value or N/A |
| Output filename | exact source value or N/A |
| `judging@input-file` preserved | PASS/FAIL |
| `judging@output-file` preserved | PASS/FAIL |
| `problem-properties.json` I/O preserved | PASS/FAIL |
| Generated solution/brute/benchmark I/O matches | PASS/FAIL |

## Tutorial Languages

| Language | Statement | Tutorial | `problem-properties.json` tutorial | XML tutorial entry |
|---|---|---|---|---|
| English | PASS/FAIL | PASS/FAIL | PASS/FAIL | PASS/FAIL |
| Vietnamese | PASS/FAIL | PASS/FAIL | PASS/FAIL | PASS/FAIL |


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
