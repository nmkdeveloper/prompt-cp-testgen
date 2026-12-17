# MAX Quality Gate — per-file output diversity and adversarial testing

This is a mandatory acceptance contract, not a quality bonus. MAX is the default; AUTO is an explicit opt-in. Per-file statistics, oracle correctness and anti-constant checks apply to both modes. MAX additionally requires a broad WA/TLE pool, per-file kill rates of at least 95% where attainable (aim for 100%), 100% suite coverage and MAX-scale evidence. Statement constraints, official samples, exact scoring slots and scoring rules remain authoritative.

## 1. MAX-scale candidate design and wrong-target registry

- Register every supplied wrong solution and generate independent, problem-specific executable mutants for plausible wrong algorithms (greedy/DP/graph mistakes, off-by-one, overflow, omitted cases, incorrect assumptions, excessive complexity). Include constant-output and cheap input-header, length, parity or threshold heuristics. For binary decisions, always test both always-YES and always-NO baselines; for numeric results test relevant constants/sentinels (e.g. 0, 1, -1). Make each baseline emit the required number and shape of answers so it cannot be killed merely by bad formatting.
- Record target ID, source hash, defect hypothesis, domain, and compilation status. Diagnose compile errors, skipped runs, tool failures and ambiguous targets; none is a kill. Exclude a proven correct/equivalent target only with documented evidence. No empty registry or silent target removal to claim 100%.
- Principal stress tests and scalable traps must use each subtask's or official slot's effective maximum valid bounds, including t, n, q, value limits and total-size budgets where applicable. Use separate max-axis constructions for incompatible limits. Preserve necessary small/special cases and immutable samples; never add or reorder official fixed scoring slots.

### Build the MAX target pool before selecting tests

1. Map the intended algorithm, partial solutions and each subtask to plausible mistakes. Implement as many **distinct runnable approaches** as the problem supports. Aim for **at least 20 generated non-baseline programs** and continue beyond 20 while meaningful gaps remain. Supplied code and mandatory baselines are additional. Record attempted families, discarded variants, reasons and evidence if fewer than 20 exist or either WA or TLE has no realistic candidate.
2. Include strong near-correct WA attempts (a broken invariant, tie policy, transition, boundary, precision or state reset) alongside fundamentally wrong approaches. For TLE, implement real slower algorithms such as repeated scans, recomputation, naive transitions and adversarial worst cases of usually fast methods. Check slow implementations against the oracle on small inputs. Also exercise plausible resource and runtime bugs. Reject artificial sleeps, deliberate crashes, malformed output, test-ID tricks and redundant easy guesses.
3. Give each target a stable ID, origin, family, predicted failure, complexity, domain and source hash. Group cosmetic clones and proven duplicates under one ID with an alias log. Run all supplied programs and substantiate any equivalence. Equal verdict vectors alone do not prove equivalence. Never prune a hard target for surviving. Record generated WA and TLE **hypotheses** separately from observed verdicts.
4. Freeze and hash the full registry before comparing candidates. Add newly discovered defects, version the registry and rerun all comparisons and final audits when it changes. Do not add easy variants to raise a percentage. Record the breadth audit in `quality_gate.target_pool_audit` and the registry hash in `quality_gate.target_registry_sha256`.

## 2. Inspect every output file, not only the suite histogram

For each candidate and every final file, parse the actual output of the verified reference according to the statement/checker semantics. Align logical answers to input cases/queries. Never count arbitrary whitespace tokens as independent answers or treat raw-string differences as errors in constructive, tolerant or multiple-valid-answer tasks.

Record test ID, subtask/slot, role, seed, input/output hashes, expected and observed logical answer counts, type, histogram, distinct count, dominant value/share, and applicable zero/no-solution counts. For binary decisions record YES and NO counts (or equivalent labels); for numeric scalar results record min/max and meaningful spread/buckets. Store complete histograms in internal artifacts when large, with concise report summaries. Aggregate by subtask, MAX subset and whole non-sample suite, including duplicate whole-output signatures where meaningful.

- A malformed output or answer-count mismatch is a correctness failure: diagnose the reference, format or runner.
- Binary decision files: for each non-sample generated test with t >= 2 independent answers where both outcomes can legally coexist at the required scale, require YES > 0 and NO > 0 in that SAME file. All t YES or all t NO => REJECT. For t >= 10, require each outcome to comprise 10%-90% inclusive when legally attainable (equivalently each count >= ceil(t/10)); otherwise document the constraint and best attainable mix. For a single-answer file (t=1), audit the distribution across eligible files/slots, requiring both outcomes when attainable. Boolean output is never a blanket exception.
- Numeric/categorical/query-answer files: reject constant multi-answer outputs whenever distinct answers can legally coexist. Before generation define measurable domain-appropriate dominance and spread criteria; exercise small, large, extreme, distinct and sentinel answers when relevant. Avoid excessive duplicate output signatures and concentrated values. Do not force meaningless numeric spread for bounded/constructive tasks; use checker/scorer-based semantic features and baselines.
- Preserve immutable samples and genuinely required degenerate/special cases. Allow a diversity exception only with evidence that the legal slot/domain or mandatory special property prevents mixing; record the reason and scope. Never relabel a weak ordinary MAX test as special to bypass this rule. Across eligible files still cover all relevant outcome families when attainable.
- A histogram is not proof of complexity. Execute constant and cheap-heuristic baselines using the real judge/checker. Do not reject a legitimate correct O(1) algorithm; reject incorrect guesses.

Examples (binary, t=10000, both labels freely attainable): 10000 YES / 0 NO => REJECT; 0 YES / 10000 NO => REJECT; 9999 YES / 1 NO => REJECT; 4827 YES / 5173 NO => passes the diversity gate only. t=1 is not a per-file failure by itself. A proven forced-all-YES special case is an audited exception, not evidence that ordinary MAX files may be homogeneous.

## 3. Executed final kill matrix

Run the verified reference and every registered meaningful wrong target serially on every final non-sample scored file with the actual checker/scorer and the statement's per-test time and memory limits. Reference must be correct on every final file, including samples. Record a complete per-target, per-test matrix of verdict, time, checker evidence and actual score where applicable. A kill is a reproducible judge-confirmed WA, TLE, RE, MLE or other genuine contestant failure. For partial-scoring problems separately verify actual loss of full score under the official scoring formula; do not count a compile error, infrastructure error, skipped run, guessed verdict or candidate-only failure.

### Whole-suite MAX requirements

- **100% final-suite kill coverage of all registered meaningful wrong targets**, or verified denial of full score for partial-scoring problems. Report exact killed/total, kill rate, zero survivors, IDs, per-target AC/fail counts, killer IDs and subtask survival/scores. Missing or unresolved evidence blocks PASS.
- For every target whose defect is exposable at legal MAX scale, require at least one executed MAX-scale final killer. Record MAX-eligible and MAX-killed counts and IDs. For a defect that only occurs in a small/special domain, document why MAX cannot trigger it and retain an executed special-case killer.
- Distribute killers across subtasks. Each target must fail somewhere in the final non-sample scored suite. Respect legitimate partial credit and all subtask domains.
- This is a measured guarantee over the registered target set, not a mathematical guarantee against arbitrary unseen incorrect programs or all O(1) algorithms. If a fixed matrix or legal constraints prevent a required kill, report the conflict and FAIL the unresolved MAX gate rather than changing constraints/scoring.

### Per-file MAX requirement

Treat one scored input file as one test, even when it contains many cases or queries. Apply this check to **every final non-sample scored file**, including smaller subtasks, traps, required special cases and fixed slots. Keep immutable samples separate. Score candidates against the same registry before selection.

- Let `N > 0` be the full number of distinct registered targets, including baselines. Use the same denominator for every file, even for algorithms that solve a restricted subtask correctly. Per-family or eligible-only rates are useful diagnostics only.
- Let `K` count distinct IDs with a confirmed failure on this file, at most once per ID. For partial credit use the official file-level loss of full credit or a genuine failing verdict. Never project a group penalty onto every file. Confirm TLE by repeating under identical official slot limits with a passing reference. Investigate unstable timings and runner failures as unresolved. Every cell must be resolved before acceptance.
- **Seek 100% on each file. Require at least 95% whenever attainable.** Use the integer comparison `100*K >= 95*N`, equivalently `K >= ceil(19*N/20)`. Only `K == N` is universal. Never round up, pool several files, count failed subcases, or substitute a suite average. File survivors may still be killed elsewhere. The separate suite requirement stays at 100%.
- Use [survivor-guided generation](DISTRIBUTED_KILLER_TESTS.md) even after reaching 95% if a stronger legal candidate is possible. Below 95%, reject and regenerate. A distributed hitting set alone cannot excuse weak files.
- Allow a below-threshold `EXCEPTION` only when a verified slot/domain restriction, mandatory property or incompatible failure conditions **prove** an upper bound `U` with `100*U < 95*N`. Record the bound, proof, surviving IDs, attempted constructions and best measured legal result. Retain the strongest feasible alternative consistent with the other hard gates. A search timeout, a small subtask label or repeated unsuccessful seeds alone never justify an exception. Never count an exception as reaching 95%. Without evidence, block PASS and apply normal recovery.

Record one row in `quality_gate.per_test_kill_statistics` per such file with test ID, N, K, percentage, survivor IDs and status. Keep all verdicts and evidence in `verification.wrong_target_verdicts` in final test metadata. Report WA/TLE/other breakdowns, weakest files, number reaching 95%, number reaching 100% and exceptions separately by subtask and overall. Store the unrounded computed rate in JSON. Round only for display and keep the exact fraction visible.

#### Independent verification

Use `schemas/report.schema.json`, `schemas/test-metadata.schema.json` and `schemas/package-verification.schema.json` for structure. The generated offline verifier must also check relationships across artifacts.

1. Rebuild the distinct target ID set from the registry and source hashes. Recount `generated_count`, `wa_hypothesis_count` and `tle_hypothesis_count` by primary defect, excluding supplied code and baselines from these three counts only. Inspect `coverage_evidence` and require `shortfall_evidence` for a pool under 20 generated approaches or a missing WA/TLE family.
2. Derive scored IDs and immutable sample matches from the official contract and package contents. Validate `difficulty_mode`, `is_sample` and file hashes against those sources. Require exactly one report row per non-sample scored ID and exactly one verdict per registered ID in each such row's matching metadata. Reject missing, duplicate, extra or unresolved entries before counting.
3. Validate `verification.time_limit_ms` against the statement and check run logs for both `runtime_ms` and, on TLE, `repeat_runtime_ms` and `repeat_verdict`. Require evidence for all verdicts. For each file derive the killed set from confirmed results. Check `target_count`, `killed_count`, the survivor complement, reported rate and status against the exact counts. A `PASS` row requires the 95% inequality. An `EXCEPTION` row requires `K <= upper_bound_kills`, a verified `bound_proof` below 95% and `search_evidence`. Reject disagreement even if the JSON validates.
4. Recompute the union of killed IDs independently, check official score losses and MAX-scale coverage, and match all suite totals to the report. Record separate `per_file_kill_gate` and `max_kill_gate` layers with evidence. Require both before MAX success.

#### Acceptance examples

| Final file or suite | Expected decision |
|---|---|
| 20/20 failures on one file | Universal |
| 19/20 failures on one file | Meets 95%, still search for 20/20 |
| 18/19 or 37/39 failures | Below 95% even if rounded to 95% |
| Two files each kill 10/20 with disjoint kills | Suite covers 100%, both files need recovery |
| Two files each kill 19/20 with the same survivor | Both meet 95%, suite fails |
| At most 18/20 can fail because two targets provably solve this required slot | Report at most 90% with the proof and best measured result, still kill both elsewhere |
| 19 failures and one missing run | Unresolved, block PASS |

## 4. Fail-closed regeneration and independent final verification

Generate -> validate -> run verified reference -> parse and audit each output -> execute targets -> select within scoring slots -> re-run and recompute both audits for the final suite. Reject weak outputs, investigate surviving targets and missing MAX evidence; revise generator logic/parameters with reproducible seeds and regenerate from source (rebuild the full candidate pool when generation logic changes). Re-run final audits after every replacement; do not reuse stale results. Never edit input/output artifacts or weaken reference/checker/scoring to force a histogram or verdict.

Keep per-file statistics, target registry, complete verdict matrix, input/source hashes, regeneration history and summary inside work/<problem-id>/, outside clean final ZIPs. The offline verifier independently recomputes statistics from actual packaged answers and validates the final execution evidence against the final inputs/checker. Verify reference, all required evidence and every applicable gate before PASS. If reasonable automatic recovery is exhausted, mark FAIL with blockers and survivor IDs and do not publish a successful package.
