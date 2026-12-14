# Final FuraOJ Importer Contract

The final target is a Fura Online Judge compatible Polygon Full Package, not merely a ZIP that looks plausible.
The authoritative importer is in Fura Online Judge (`references/codeforces_polygon.py`, strictly READONLY).

## Default Resource Limits & Scoring

Unless overridden by the reconstructed problem statement, standard package defaults are:
- **Memory Limit**: **1 GB RAM** (`<memory-limit>1073741824</memory-limit>` bytes, imported into FuraOJ as 1048576 KB = 1024 MB).
- **Time Limit**: Default **1s** only when unspecified (`<time-limit>1000</time-limit>` milliseconds); preserve statement-defined values such as 10s (`10000` ms).
- **Points**: Equal to points explicitly stated in the problem statement (e.g. 100, 70, 10). If not specified in the statement, default to **1đ** (1 point: unbatched non-partial imports assign `last_case.points = 1`, giving 1đ total for the problem).

## Immutable I/O

The original I/O mode is sacred. Never convert:
- file I/O -> stdin/stdout;
- stdin/stdout -> file I/O.

Preserve exact explicit input/output filenames and relevant XML/properties values.

## Default languages

Use:
- `english`
- `vietnamese`

For tutorials, keep both languages whenever tutorials are supported.

## Vietnamese Unicode & Character Sanitization

- Fully support Vietnamese Unicode across statements, problem names, notes, and tutorials.
- All files must be encoded in **UTF-8 without BOM**.
- All text must be normalized to **Unicode NFC (Form C)** to ensure diacritics are precomposed and render correctly.
- Preserve all Vietnamese letters and diacritics (`đ, Đ, ư, ơ, ê, ô, ă, â` and all accented vowels); sanitization against disallowed punctuation must never strip or alter Vietnamese letters.
- **Standard LaTeX math**: Write subscripts normally (`$s_1$`, `$a_i$`, `$dp_{i,j}$`). Do not escape `_` when it denotes a subscript. Use a single `\_` only when a literal underscore character must be rendered.

## Strict I/O Formatting & Whitespace Hygiene

- All test inputs and outputs (`.inp`, `.out`, `tests/01`..`tests/NN`, `tests/01.a`..`tests/NN.a`) must adhere strictly to statement specifications.
- Absolutely ZERO trailing spaces or tabs on any line.
- Absolutely ZERO redundant newlines (no consecutive empty lines `\n\n`, exactly one trailing newline at EOF).
- Test count follows `TEST_LEVEL_FIXED` exact counts/matrices when present; otherwise use score-percentage allocation (1% = 1 testcase on a 100-test baseline; 10% = 10, 20% = 20). Do not independently force multiples of 10.
- Audit each logical output file and the aggregate suite under `docs/MAX_QUALITY_GATE.md`: reject all-YES/all-NO multi-answer generated files when both outcomes can legally coexist; require 10%-90% each for t >= 10 when attainable, with only evidenced mandatory exceptions. Regenerate from source, never edit answers.
- MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`.

## Importer compatibility

The offline verifier must model the Fura Online Judge importer (`judge/utils/codeforces_polygon.py`), including:
- `problem.xml`;
- `time-limit` (statement-defined in milliseconds; default 1000 ms = 1s only when unspecified);
- `memory-limit` (default 1073741824 bytes = 1 GB);
- `points` (default 1đ);
- `testset` `tests`;
- input/answer path patterns;
- Full Package test 1;
- checker type and source;
- statement nodes;
- `problem-properties.json`;
- required fields such as `legend`, `input`, `output`, `interaction`, `scoring`, `sampleTests`, `notes`, and `tutorial`;
- tutorial entries and language paths;
- image/resource paths;
- main solution source path when used.

## Final verdict

PASS only after structural, semantic, source-integrity, runtime and importer-compatibility checks succeed.
