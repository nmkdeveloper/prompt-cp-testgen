# Problem Execution Todo List: {{problem_name}}

- [ ] Phase 0: Input Discovery & Classification
- [ ] Phase 1: Problem Statement Reconstruction (`problem.md`)
- [ ] Phase 2: Toolchain Preflight & Portable Fallback (`g++`, `python`)
- [ ] Phase 3: Native Protected Runner Generation (1000ms / 1GB RAM / Watchdog)
- [ ] Phase 4: Reference Verification & Safe Brute Force Oracle Domain
- [ ] Phase 5: Solution Analysis & Algorithmic Capability Boundaries
- [ ] Phase 6: MAX-by-default difficulty selection (AUTO only if explicit), dynamic subtasks and max-limit audit
- [ ] Phase 7: Candidate Test Generation & Validation Pool
- [ ] Phase 8: Oracle Differential Verification (Brute vs Reference)
- [ ] Phase 9: Register and execute wrong targets / baselines; distributed MAX-scale killers
- [ ] Phase 10: Benchmark & Performance Sensitivity Profiling
- [ ] Phase 11: Scoring-aware final selection, per-file output statistics, anti-O(1) audit and 100% MAX kill matrix; regenerate until all applicable gates pass
- [ ] Phase 12: Strict Formatting & Whitespace Audit (test files, Markdown, standard LaTeX)
- [ ] Phase 13: Dual Packaging & Export to outputs/<problem-id>/ (Polygon + Themis ZIPs)
- [ ] Phase 14: Independent final output/kill evidence, offline package verification and archive-level ZIP audit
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
