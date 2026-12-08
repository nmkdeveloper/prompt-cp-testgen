# Changelog

## v2.6.0

- Standardized testlib C++ includes to the required quoted form `#include "testlib.h"`; the angle-bracket form is disallowed.
- Removed the previous rule that escaped LaTeX subscript underscores. Standard subscript notation is now required (`$U_i$`, `$A_{i+1}$`, `$dp_{i,j}$`); a single `\_` is reserved for a literal underscore character.
- Added a third final deliverable: `outputs/<problem-id>/<problem-id>-statement.md`.
- The standalone statement Markdown is generated only after the Polygon and Themis ZIPs have both been created, reopened and passed archive-level verification.
- Added a standard Vietnamese-first Markdown statement layout based on the user's example, with strict preservation of semantics, constraints, scoring, filenames, samples, explanations and image resources.
- Extended workflow phases, todo templates, verification checklist, report template and report schema to audit and record all three outputs.

## v2.5.0
- Added explicit AUTO/MAX testcase difficulty modes. MAX mode drives principal stress cases to each subtask's effective maximum limits rather than using a smooth size ramp, while retaining independently audited special/edge cases.
- Exported verified Polygon and Themis ZIPs to `outputs/<problem-id>/`; `work/<problem-id>/` is reserved for source, intermediates, logs, reports and staging.
- Added staged-package and final-output-archive verification requirements, plus output path/hash reporting.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

When the user requests MAX difficulty, trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
