# Standalone Problem Statement Markdown Contract

## Purpose and output path

A successful run produces a standalone, reader-ready Markdown version of the problem statement as a third deliverable:

`outputs/<problem-id>/<problem-id>-statement.md`

This is a separate third deliverable, not a replacement for either grading archive. It is not inserted into the two ZIPs. It MUST be created only after both:

- `outputs/<problem-id>/<problem-id>-polygon.zip`
- `outputs/<problem-id>/<problem-id>-themis.zip`

have been created, reopened, and passed archive-level verification. If either ZIP fails, do not publish the Markdown file as a successful final artifact.

## Language

- Default output language: **Vietnamese**.
- If the user explicitly requests another language, use that language.
- Use the supplied statement in that language when available. Otherwise produce a faithful translation from the canonical statement and verified package text.
- Do not silently mix languages. Technical names, identifiers, filenames, literals, and code remain unchanged.

## Sources of truth

Use the following sources in this order, while investigating any disagreement rather than silently choosing one:

1. Original statement files, PDF pages, images, diagrams and explicit user-provided corrections.
2. Canonical reconstruction: `work/<problem-id>/problem.md`.
3. The corresponding statement fields/files inside the verified Polygon staging package.

The standalone Markdown must preserve the exact problem meaning. Never invent or alter:

- the story, task requirements or definitions;
- input/output format or standard-I/O versus file-I/O behavior;
- explicit input/output filenames and filename case;
- variable meanings, index ranges, constraints, bounds, units or mathematical conditions;
- scoring, subtask count, percentages, restrictions or dependencies;
- sample input/output content or official sample explanations;
- interaction protocols, notes, special conditions or output requirements.

If a source conflict cannot be resolved from authoritative material, record it and mark the problem `FAIL`; do not fabricate a resolution.

## Required Markdown structure

Use a clean, consistent structure similar to the user's STREE example. Include each section that exists in the source; do not invent absent sections.

1. Opening narrative and context, as one or more readable paragraphs.
2. `**Yêu cầu:**` — the exact task to solve.
3. `**Dữ liệu:**` — input source and complete line-by-line input specification. Put explicit filenames in inline code, e.g. `` `STREE.INP` ``. Use bullets for individual lines/records and include every bound beside the correct variable.
4. `**Kết quả:**` — output destination and complete output format, preserving exact wording, filenames and casing.
5. `**Chấm điểm:**` — every subtask in order, with its original percentage and full restriction. Omit this section only if the source has no scoring/subtasks.
6. `**Ví dụ:**` — every original sample pair, in original order. Use separate headings for the input and output filename and fenced `text` blocks, for example:

   ```markdown
   ## STREE.INP
   ```text
   <exact sample input>
   ```

   ## STREE.OUT
   ```text
   <exact sample output>
   ```
   ```

7. For each sample pair, place `**Giải thích:**` immediately after that pair when an official explanation exists. Preserve or faithfully translate the explanation and keep it paired with the correct sample. Do not invent an explanation if none is supplied.

If the source includes interaction, notes, output-format examples, special scoring details or other meaningful sections, include them in a natural position without dropping any source information. A task without subtasks must not receive invented subtasks.

## Mathematical notation and LaTeX

Use ordinary LaTeX math notation:

- Subscripts use `_` normally: `$U_i$`, `$V_i$`, `$A_{i+1}$`, `$dp_{i,j}$`.
- Superscripts use `^`: `$2^{20}$`.
- Do not write `\_` for a subscript delimiter; that changes it into a literal underscore glyph rather than a subscript.
- When the underscore itself must be displayed as a literal character, use exactly one LaTeX escape: `\_`. Never add redundant double/triple escaping such as multiple backslashes before `_`.
- Use `$...$` for inline math and `$$...$$` for display math. Keep braces and delimiters balanced.
- Escape a literal dollar sign in prose as `\$`, or use inline code where appropriate.

## Sample preservation

Samples are immutable source data:

- Preserve every sample input and output exactly, including spaces, line breaks, blank lines and final-newline state as present in the authoritative source.
- Do not regenerate samples from a solution or from generated tests when original sample files/text are available.
- Do not normalize whitespace inside sample code fences.
- Preserve the original sample order and pair each input with its corresponding output.
- Keep the labels/filenames exact, including upper/lowercase extensions.
- Place each official sample explanation immediately after its matching input/output pair.
- If the statement contains no sample, do not invent one.

## Formatting and encoding

- Write valid, readable GitHub-flavored Markdown.
- Use UTF-8 without BOM and normalize text to Unicode NFC.
- Preserve all Vietnamese diacritics.
- Use inline code for filenames, identifiers that should not be formatted as math, and literal tokens; use fenced `text` blocks for sample input/output.
- Do not place solution code, generator internals, test-generation logs, or an unsolicited editorial in the statement.
- Remove template placeholders and empty optional headings before export.
- Keep paragraphs and lists readable; do not collapse the whole statement into one paragraph.

## Images and assets

- Preserve all diagrams and images that are part of the statement.
- Copy each required image to `outputs/<problem-id>/assets/` (or another stable relative subdirectory) when the Markdown output cannot resolve the original path.
- Update the Markdown link to the matching relative asset path without altering the image itself.
- Verify every referenced asset exists and opens. Never leave a broken relative image link.

## Final verification checklist

Before recording success:

- [ ] Markdown file exists at the exact output path and is non-empty.
- [ ] Both ZIPs were already reopened and passed archive-level verification before the Markdown file was written.
- [ ] Language follows the requested/default policy.
- [ ] All authoritative statement content and applicable sections are represented.
- [ ] Input/output filenames, case, I/O mode, bounds, scoring and subtasks are unchanged.
- [ ] Every sample is exact, in original order, and correctly paired.
- [ ] Official explanations are preserved or faithfully translated; none are invented.
- [ ] LaTeX uses normal subscript syntax; literal underscores use a single `\_` only.
- [ ] Markdown fences and math delimiters are balanced.
- [ ] UTF-8 without BOM and Unicode NFC are confirmed.
- [ ] Every referenced image/resource exists.
- [ ] Path, byte size and SHA-256 hash are recorded in `work/<problem-id>/report.md`.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
