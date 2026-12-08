# FuraOJ Importer Behavior Contract

This contract is derived from the Fura Online Judge importer at `references/codeforces_polygon.py`.

**CRITICAL NOTICE — IMPORTER CODE IS READONLY**:
The reference file `references/codeforces_polygon.py` is strictly **READONLY**. Do not write, modify, or delete `references/codeforces_polygon.py`. It serves solely as an authoritative behavioral reference.

## Default Resource Limits & Scoring

When generating a Polygon package for Fura Online Judge, use these standard defaults unless the problem statement explicitly defines otherwise:

- **Time Limit**: Default **1s** (`1000` ms in `problem.xml`). FuraOJ parses this as:
  `self.meta['time_limit'] = float(testset.find('time-limit').text) / 1000` -> `1.0` second.
- **Memory Limit**: Default **1 GB RAM** (`1073741824` bytes in `problem.xml`). FuraOJ parses this as:
  `self.meta['memory_limit'] = int(testset.find('memory-limit').text) // 1024` -> `1048576` KB (1024 MB).
- **Points**: Equal to points explicitly stated in the problem statement (e.g. 100, 70, 10). If not specified in the statement, default to **1đ** (1 point).
  In FuraOJ's importer, if testcases have 0 points (or unbatched non-partial):
  `if not self.meta['partial'] and last_case is not None: last_case.points = 1`
  awarding exactly 1đ for solving the problem. If subtasks or statement points are used, subtask point values should sum to the problem's statement points or default 1đ.

## Hard package assumptions observed in the importer

- `problem.xml` must exist.
- A `<testset name="tests">` must exist.
- `<tests>` must contain at least one test.
- `input-path-pattern` must resolve test 1 to an existing ZIP member; the importer uses this as the Full Package check.
- `answer-path-pattern` must resolve each test answer to an existing ZIP member.
- Statement nodes are expected as `<statement type="application/x-tex" ...>`.
- For every statement path, `<statement-folder>/problem-properties.json` must exist.
- `legend`, `input`, `output`, `interaction`, `scoring`, `sampleTests`, `notes`, and `tutorial` are directly accessed by the importer.
- Custom checkers must be C++ testlib checkers.
- Interactive interactor sources must be C++.
- The importer reads solution source paths for `<solution tag="main">` when configured to append the main solution to the tutorial.
- The importer maps Polygon time limit from milliseconds to DMOJ seconds and memory from bytes to kilobytes.

## Statement Character & Markdown Rendering Constraints (Crash Prevention)

In Fura Online Judge (`judge/models/problem.py`), problem name, description, translations, and editorial content are validated by `disallowed_characters_validator`:
- Prohibited characters: `DMOJ_PROBLEM_STATEMENT_DISALLOWED_CHARACTERS = {'“', '”', '‘', '’', '−', 'ﬀ', 'ﬁ', 'ﬂ', 'ﬃ', 'ﬄ'}`.
- If ANY of these characters exist in `name` or `description`, Django raises a `ValidationError`, which can break import or crash site views.
- **Normalization required**:
  - `“` and `”` -> `"`
  - `‘` and `’` -> `'`
  - `−` (U+2212) -> `-`
  - `ﬀ`, `ﬁ`, `ﬂ`, `ﬃ`, `ﬄ` -> `ff`, `fi`, `fl`, `ffi`, `ffl`
- **Math Formatting**:
  - Pandoc filter converts inline math to `$ ... $` and display math to `$$ ... $$`.
  - Escaped dollars: Currency or literal `$` in text must be escaped as `\$`.
  - **Standard LaTeX math**: Use ordinary subscript syntax (`$s_1$`, `$a_i$`, `$dp_{i,j}$`). Do not escape `_` when it is a subscript delimiter. A literal underscore character may be written with one `\_`; never add redundant escape layers.
  - LaTeX macros supported by FuraOJ's Lua filter: `\bf`, `\it`, `\tt`, `\t`, `\text`, `\textbf`, `\textit`.
- **Image Assets**:
  - Markdown `![image](<path>)` and `<img src="<path>">` are extracted and re-uploaded via Django storage. If the file `<path>` is missing from the ZIP, extraction fails and image rendering breaks.
- **Vietnamese Unicode Support (NFC & UTF-8)**:
  - Statements in Vietnamese (`vietnamese`) and Vietnamese problem names must be fully preserved with complete tone marks and diacritics (`đ, Đ, ư, ơ, ê, ô, ă, â` and all accented vowels).
  - All files must be saved in **UTF-8 without BOM**.
  - Text must be normalized to **Unicode NFC** (`unicodedata.normalize('NFC', text)`) to avoid detached diacritics (tổ hợp) that break Pandoc and web browsers.
  - The disallowed characters filter strictly targets typographic symbols and ligatures; it must NEVER alter or strip Vietnamese characters.

## Strict I/O Formatting & Whitespace Constraints

All test files (`.inp`, `.out`, `tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`) must adhere strictly to statement formatting:
- Absolutely ZERO trailing whitespace (no trailing spaces ` ` or tabs `\t` on any line).
- Absolutely ZERO redundant newlines (no empty lines `\n\n`, exactly one trailing newline `\n` at EOF).
- Token outputs must not include trailing spaces before newline (e.g. `cout << a[i] << (i + 1 == n ? '\n' : ' ');`).
- **Test Count Policy**: Detect `TEST_LEVEL_FIXED` first. Exact test-level count/matrix and per-test scoring override percentage/subtask allocation. Only ordinary subtask-scored problems use the 100-test baseline (1% = 1 testcase); samples are not extra scored tests under a fixed matrix.
- **Output Distribution Statistics & Regeneration**: Statistically audit output distributions across non-sample tests. If outputs cluster excessively on identical values (excluding problem-specific structural formats like boolean YES/NO), modify generator code and regenerate candidate tests from scratch until diversity is achieved across the spectrum.

## Upload Conflict & Page Crash Prevention

- **Problem Code**: Must be lowercase alphanumeric `^[a-z0-9]+$`, length <= 20. If code exists in database without `--update`, importer aborts with `ImportPolygonError`.
- **Memory Limit Bounds**: FuraOJ enforces `DMOJ_PROBLEM_MAX_MEMORY_LIMIT = 1048576` KB (1 GB). The default `1073741824` bytes maps to `1048576` KB. Packages must not specify memory limits beyond this.
- **Time Limit Bounds**: FuraOJ validates `time_limit` within `[0.01, 60.0]` seconds. The default `1000` ms maps to `1.0` second.
- **Total Points Requirement**: In `judge/utils/problem_data.py`, `ProblemDataCompiler.generate` asserts `total_points > 0`. An empty score or non-positive total points raises `ProblemDataError('Total points must be greater than 0.')`, failing the import. Default score is 1đ.

## Consequence for package generation

A package that is syntactically a ZIP and resembles a Polygon package is not enough. The final package must survive the actual importer access patterns.

The agent must create an offline preflight verifier that models these accesses and fails before upload if the package would hit an uncaught `KeyError`, missing path, missing checker, invalid testset or similar importer failure.


## I/O preservation rule

The importer reads the `judging` input-file/output-file attributes and only configures file I/O when both are non-empty. The package generator must preserve the source values exactly rather than forcing a local stdin/stdout convention. Separately preserve `problem-properties.json` inputFile/outputFile metadata.

## Bilingual tutorial rule & multilingual editorial import

The target package must provide tutorials for both default languages (`vietnamese` and `english`). In `codeforces_polygon.py`:
- All statement tutorials are extracted from `problem-properties.json` `tutorial` and converted to markdown via Pandoc.
- Tutorials are mapped to site languages (`default_lang_map = {'vietnamese': 'vi', 'english': 'en', 'russian': 'ru'}`).
- If Vietnamese (`vi`) is present, it is saved into the primary `Solution(content=...)`, while other languages (such as English `en`) are saved as `SolutionTranslation(solution=..., language='en', content=...)`. If `vi` is absent, the primary tutorial is English (`en`) and other languages are added as translations.
- When `<solution tag="main">` is present, its source code is formatted in a markdown spoiler block (`<blockquote class="spoiler">\n```<lang>\n...\n```\n</blockquote>`) and appended to the main tutorial as well as all tutorial translations.
- Keep both languages represented and synchronized in package artifacts (`statements/`, `statement-sections/`, and `problem.xml`).


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
