# Packaging Policy (Polygon, Themis & Standalone Statement)

## Required final outputs

Every successful problem run generates three final deliverables directly inside `outputs/<problem-id>/`:

1. **Polygon Full Package ZIP**: `outputs/<problem-id>/<problem-id>-polygon.zip` (for FuraOJ / Polygon).
2. **Standard Themis Package ZIP**: `outputs/<problem-id>/<problem-id>-themis.zip` (for Themis grading software).
3. **Canonical problem statement Markdown**: `outputs/<problem-id>/<problem-id>-statement.md` (Vietnamese by default, unless the user explicitly requests another language).

The standalone Markdown file is generated **after** both ZIPs have been built, reopened and passed archive-level verification. Follow `docs/STATEMENT_MARKDOWN.md` and use `work/<problem-id>/problem.md` as the canonical semantic source.

## Output directory and export sequence

- Keep all problem-specific source code, executables, candidate tests, logs, reports, and package staging trees under `work/<problem-id>/`.
- Create `outputs/<problem-id>/` only for the three final deliverables and an optional concise delivery manifest.
- Do not place final ZIPs in the repository root or leave the canonical deliverables only in `work/`.
- Build both staging trees under `work/<problem-id>/` and run the offline verifier against the staged package contents.
- Create `outputs/<problem-id>/<problem-id>-polygon.zip` and `outputs/<problem-id>/<problem-id>-themis.zip`; reopen and verify those exact archives.
- Only after **both** ZIPs pass archive-level verification, generate `outputs/<problem-id>/<problem-id>-statement.md` from the canonical statement. The statement Markdown must not be used as a substitute for either package's own statement artifacts.
- Verify the exported Markdown against the original source, canonical `problem.md`, Polygon statement content and immutable samples. Check section completeness, sample pairing, UTF-8 without BOM, Unicode NFC, standard LaTeX, and image-resource paths.
- Record all three exact paths, sizes and SHA-256 hashes in `work/<problem-id>/report.md`. If either ZIP fails, do not publish the Markdown as a successful final deliverable; record `FAIL` and the reason.

## Clean build

Build both packages in clean staging directories inside `work/<problem-id>/` (`work/<problem-id>/polygon-package/` and `work/<problem-id>/themis-package/<problem-id>/`). Never zip the whole workspace directory.

## Allowlist principle

Include only files required by each target package format.

Exclude:

- logs
- reports
- candidate pools
- internal analysis
- provenance
- temporary build outputs
- generated runtime tooling not required by Polygon or Themis
- caches
- unrelated source files

## Themis package structure

The companion Themis archive layout:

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

- `<problemname>`: the problem code / short name (e.g. `SUM`, `socdist`, `solve`).
- `TEST[ID]`: directory name formatted as `TEST01`, `TEST02`, ... `TESTNN` (%02d pattern, or %03d if tests >= 100).
- `<problemname>.<ext_inp>` & `<problemname>.<ext_out>`: exact filenames and extensions as mandated by the problem statement (preserving exact case, e.g. `sum.inp`/`sum.out` or `SUM.INP`/`SUM.OUT`). If standard I/O is specified, use the package profile's corresponding `<problemname>.INP` / `<problemname>.OUT` convention without changing the original statement or executable I/O semantics.
- Test contents correspond byte-for-byte to verified Polygon tests and answers.
- Strict I/O whitespace formatting rules apply equally: zero trailing spaces/tabs, zero redundant blank lines, and exactly one terminating newline (`
`) at EOF.

## Samples

Keep statement samples and explanations exactly as supplied. For ordinary suites, package samples first and then generated tests. For `TEST_LEVEL_FIXED`, do not add a statement sample as an extra scored test unless it matches a fixed scored slot; preserve sample metadata separately when required by the importer.

## Artifact immutability

Final `.in/.out` files are generated artifacts. Any correction is made by changing the source generator/oracle/reference logic and regenerating.

## Agent-generated runtime code

The agent may create `protected_runner.cpp`, generators, validators, brute/reference programs, wrong-solution mutants, benchmarks and checkers in the problem working directory `work/<problem-id>/`. These are internal implementation artifacts unless the target package explicitly requires them.

## Final checks

- Both Polygon and Themis ZIPs open successfully and pass offline archive verification.
- Required package paths exist in both packages.
- Final test count follows the active scoring mode: exact count/matrix for `TEST_LEVEL_FIXED`, otherwise subtask percentage allocation.
- Sample tests are first only for ordinary suites; fixed-matrix suites include only samples that match official slots.
- Themis layout and byte-for-byte fidelity against Polygon tests are verified.
- No accidental internal files are present in either ZIP.
- Test files and answers correspond one-to-one with zero whitespace violations.
- The standalone statement Markdown is generated only after both ZIPs pass; it matches the canonical statement and includes all applicable statement sections, examples, explanations and image assets.
- All three final deliverables have recorded paths, sizes and SHA-256 hashes.

## Golden template mode

When a user supplies a reference Polygon package, use it as a structural golden template. Mirror the observed package grammar as closely as possible for the target site.

The default statement language set is:

- english
- vietnamese

The final package should preserve the sample package's useful artifact categories (including C++/scripts/testlib resources) when the target problem actually uses them.

Do not copy the sample problem's content. Copy only its structural conventions.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.

## MAX quality gate before publication

MAX is the default (AUTO explicit opt-in). Require 100% executed final non-sample registered wrong-target kill coverage and MAX-scale killers for all MAX-exposable defects, with zero unresolved survivors. Verify real checker/scorer results, anti-constant baselines, per-file statistics and regeneration evidence under `docs/MAX_QUALITY_GATE.md`.
Keep internal audit artifacts outside the final ZIPs; the package answer bytes must match the audited outputs.
