# Final Verification Checklist

Before declaring a Polygon package successful, the agent must check every applicable item.

## Archive

- [ ] ZIP opens and all entries can be read.
- [ ] No duplicate members.
- [ ] No absolute or traversal paths.
- [ ] No forbidden workspace artifacts.

## Golden package compatibility

- [ ] Root/package areas follow the supplied golden template where applicable.
- [ ] `problem.xml` references real resources.
- [ ] `files/testlib.h` is present when required.
- [ ] Checker/validator/solution source and binary relationships are consistent.

## Statement

- [ ] `problem.md` exists.
- [ ] PDF/images/source materials were inspected.
- [ ] No semantic changes to the original statement.
- [ ] Original samples are unchanged.
- [ ] Sample order is unchanged.
- [ ] Default package languages are `english` and `vietnamese`.

## TeX, LaTeX & Markdown Verification (Crash Prevention)

- [ ] Disallowed characters check: ZERO occurrences of `{ '“', '”', '‘', '’', '−', 'ﬀ', 'ﬁ', 'ﬂ', 'ﬃ', 'ﬄ' }` across all XML, JSON, TeX, and Markdown files.
- [ ] Smart quotes normalized to ASCII `"` and `'`.
- [ ] Unicode minus `−` normalized to ASCII `-`.
- [ ] Ligatures expanded to ASCII (`ff`, `fi`, `fl`, `ffi`, `ffl`).
- [ ] Vietnamese Unicode supported: all Vietnamese letters and diacritics (`đ, Đ, ư, ơ, ê, ô, ă, â` and all accented vowels) preserved without loss.
- [ ] UTF-8 without BOM confirmed for all statement and descriptor files.
- [ ] Unicode NFC normalization confirmed (`unicodedata.normalize('NFC', text)`).
- [ ] Zero mojibake or replacement characters (`\ufffd`).
- [ ] Math delimiters: `$ ... $` for inline, `$$ ... $$` for display.
- [ ] Literal dollar signs escaped as `\$`.
- [ ] Standard LaTeX syntax: subscripts use ordinary `_` notation (e.g. `$s_1$`, `$a_i$`, `$dp_{i,j}$`); `\_` is used once only for a literal underscore character.
- [ ] Pandoc conversion dry-run passes without error.
- [ ] All image references (`![image](...)` and `<img>`) exist in statement directories.

## FuraOJ Importer Compatibility & Upload Safety

- [ ] Problem code: lowercase alphanumeric `^[a-z0-9]+$`, max 20 characters.
- [ ] Problem name: non-empty, max 100 characters.
- [ ] Memory limit: default 1 GB RAM (`<memory-limit>1073741824</memory-limit>` bytes = 1048576 KB, within range).
- [ ] Time limit matches the statement, including per-test limits (e.g. 10s = `<time-limit>10000</time-limit>` ms); the protected helper runner retains its separate 1s limit.
- [ ] Points: matches points specified in problem statement or defaults to 1đ (total problem points strictly > 0).
- [ ] All 8 keys present in `problem-properties.json` (`legend`, `input`, `output`, `interaction`, `scoring`, `sampleTests`, `notes`, `tutorial`).
- [ ] Full package check: test 1 input and answer exist at resolved paths.
- [ ] Batches/groups: non-empty, valid points policy, valid dependencies.
- [ ] `references/codeforces_polygon.py` treated strictly as READONLY.

## Tests & Strict I/O Whitespace Formatting

- [ ] Scoring mode identified before generation: `TEST_LEVEL_FIXED` exact test count/matrix/formula if present; otherwise percentage allocation (1% = 1 test on a 100-test baseline).
- [ ] Output distribution statistics: statistical frequency of non-sample outputs demonstrates broad spectrum diversity (some small, some large, anti-O(1) protection); if outputs overly cluster on identical values (excluding samples and YES/NO tasks), generator was modified and candidate tests regenerated from scratch.
- [ ] Samples are unchanged in statement artifacts. Ordinary scored suites place them first; `TEST_LEVEL_FIXED` includes only samples matching explicit scored slots and does not exceed the fixed count.
- [ ] Every input has an answer.
- [ ] Strict I/O whitespace compliance: all test inputs and outputs (`tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`, `.inp`, `.out`) adhere strictly to problem format.
- [ ] ZERO trailing spaces or tabs on any line in any test input/output file.
- [ ] ZERO redundant newlines (no consecutive empty lines `\n\n`) and exactly one terminating newline at EOF.
- [ ] Every final test passes validation.
- [ ] Every subtask ends with max-boundary tests when feasible.
- [ ] Difficulty mode is recorded as `AUTO` or `MAX`.
- [ ] If `MAX` was requested: each subtask reports its effective maximum valid limits and test IDs that reach them; incompatible limit combinations are explained.
- [ ] Applicable special/edge families (minimum/singleton, duplicates/ties, zero/no-solution, degenerate structures, extreme values, and problem-specific cases) are audited separately from maximum-size stress tests.
- [ ] Killer tests are distributed across the suite.
- [ ] Answer duplication is minimized without weakening coverage.
- [ ] Natural zero/no-solution cases are represented when applicable.

## Code verification

- [ ] Supplied AC/reference code was verified before reuse.
- [ ] Brute/reference agreement was checked on the safe brute domain.
- [ ] Wrong solutions were run serially.
- [ ] Meaningful wrong solutions have specialized killers.
- [ ] Reference passes all final tests.
- [ ] Benchmark/stress behavior was checked.
- [ ] Testlib sources use exactly `#include "testlib.h"`.

## Generation integrity

- [ ] No final `.in/.out` was manually edited.
- [ ] Any correction was made at source and regenerated.
- [ ] Generated tests are reproducible from generator + seed/parameters.

## Execution safety

- [ ] 1 GiB RAM limit configured.
- [ ] 1 second wall limit configured.
- [ ] CPU limit enforced where reliable.
- [ ] Process tree is killed on violation.
- [ ] No background test process survives.
- [ ] No subagents.
- [ ] No concurrent OJ task execution.

## Reporting

- [ ] Incremental logs were written throughout.
- [ ] Final report contains the complete verification matrix.
- [ ] All recovery attempts are documented.
- [ ] Any unresolved problem is marked literally `FAIL`.

## Packaging & Statement Export (Three Deliverables)

- [ ] Isolated problem work directory created (`work/<problem-id>/`).
- [ ] Clean staging directories inside work folder (`work/<problem-id>/polygon-package/` and `work/<problem-id>/themis-package/<problem-id>/`).
- [ ] Allowlist packaging only.
- [ ] Polygon Full Package ZIP created inside output folder (`outputs/<problem-id>/<problem-id>-polygon.zip`).
- [ ] Themis Package ZIP created inside output folder (`outputs/<problem-id>/<problem-id>-themis.zip`).
- [ ] Themis archive contains `<problemname>/TEST[ID]/<problemname>.<ext>` hierarchy.
- [ ] Themis test files match Polygon tests byte-for-byte with strict whitespace conformity.
- [ ] Both ZIPs inside `outputs/<problem-id>/` can be reopened and pass offline package verification without errors.
- [ ] After both ZIPs pass, `outputs/<problem-id>/<problem-id>-statement.md` exists and matches the canonical statement and package statement.
- [ ] Final Markdown has all applicable sections (requirement, input, output, scoring/subtasks, samples, explanations), exact sample data, valid image assets, UTF-8 without BOM and Unicode NFC.
- [ ] Output paths, byte sizes and SHA-256 hashes are recorded in `work/<problem-id>/report.md`.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
