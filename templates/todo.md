# Problem Execution Todo List: {{problem_name}}

- [ ] Phase 0: Input Discovery & Classification
- [ ] Phase 1: Problem Statement Reconstruction (`problem.md`)
- [ ] Phase 2: Toolchain Preflight & Portable Fallback (`g++`, `python`)
- [ ] Phase 3: Native protected runner with official contestant limits, separate helper limits and process-tree watchdog
- [ ] Phase 4: Reference Verification & Safe Brute Force Oracle Domain
- [ ] Phase 5: Select MAX unless AUTO explicitly requested. Map algorithms and generate a diverse WA/TLE pool (MAX goal 20+ distinct non-baselines, justify any gaps)
- [ ] Phase 6: Design dynamic subtasks and audit legal maxima
- [ ] Phase 7: Freeze and hash the deduplicated registry, generate and validate candidates
- [ ] Phase 8: Oracle Differential Verification (Brute vs Reference)
- [ ] Phase 9: Execute the frozen pool, rank candidate files and combine compatible attacks
- [ ] Phase 10: Benchmark & Performance Sensitivity Profiling
- [ ] Phase 11: Verify scoring, output diversity and baselines. In MAX seek 100% per non-sample file, regenerate below 95% unless proven impossible, require 100% suite coverage and MAX-scale kills
- [ ] Phase 12: Strict Formatting & Whitespace Audit (test files, Markdown, standard LaTeX)
- [ ] Phase 13: Dual Packaging & Export to outputs/<problem-id>/ (Polygon + Themis ZIPs)
- [ ] Phase 14: Independently recompute per-file and suite results, audit exceptions and verify both archives
- [ ] Phase 15: Export Canonical Statement Markdown (after both ZIPs pass verification)
- [ ] Phase 16: Final Execution Report Generation (`report.md`)


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
