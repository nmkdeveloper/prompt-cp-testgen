# AI Agent Todo List Protocol

This document defines the standard protocol for AI agent task tracking, state management, and execution monitoring within this workspace.

## 1. Core Principle — Externalized State & Anti-Drift

Complex competitive programming test engineering consists of 17+ interdependent phases (discovery, statement reconstruction, compiler preflight, runner generation, reference verification, brute differential testing, subtask ladder design, candidate generation, wrong-solution killer attacks, benchmarking, test selection, format auditing, dual packaging, and offline package verification).

To prevent goal drift, lost context, skipped verification phases, or premature completion:
- The AI agent must maintain a persistent, structured **`todo.md`** file inside the problem's dedicated working directory (`work/<problem-id>/todo.md`).
- The todo list serves as the single source of truth for the agent's real-time execution state.
- The agent must read, update, and persist this checklist incrementally as work progresses.

## 2. Task States & Syntax

The todo list strictly uses GitHub-flavored markdown checklist syntax with standard state markers:

| Marker | State | Description |
|---|---|---|
| `- [ ]` | **Pending** | Task is queued and waiting to be started. |
| `- [-]` or `- [/]` | **In Progress** | Task is actively being executed right now. **Strict constraint**: Only ONE task may be in progress at any time. |
| `- [x]` | **Completed** | Task completed successfully and its output/invariants were verified. |
| `- [!]` | **Failed / Blocked** | Task failed or hit an anomaly. Automatically triggers a recovery loop. |

## 3. Standard OJ Execution Task Template

When starting a competitive programming test generation task, the AI agent creates directory `work/<problem-id>/` and initializes `work/<problem-id>/todo.md` with the following canonical phases:

```markdown
# Problem Execution Todo List: <problemname>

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
- [ ] Phase 13: Dual Packaging (Polygon Full Package ZIP & Standard Themis ZIP)
- [ ] Phase 14: Independently recompute per-file and suite results, audit exceptions and verify both archives
- [ ] Phase 15: Export Canonical Statement Markdown (after both ZIPs pass verification)
- [ ] Phase 16: Final Execution Report Generation (`report.md`)
```

## 4. Execution Loop: Plan → Execute → Update

For each item in `todo.md`:
1. **Transition to In Progress**:
   Change `- [ ] Task Name` to `- [-] Task Name`.
   Record the start of the task in the execution log.
2. **Execute Serially**:
   Perform the task following all workspace rules (serial execution, protected runner, immutable samples/statements).
3. **Verify Outcome**:
   Verify that generated artifacts, test outputs, or compilation results meet all invariants before declaring the task done.
4. **Transition to Completed**:
   Change `- [-] Task Name` to `- [x] Task Name`.
   Briefly note key findings (e.g. `[x] Phase 4: Reference Verified (100% agreement with brute on N=20 domain)`).

## 5. Dynamic Error Recovery & Subtask Insertion

When a task fails or an anomaly is encountered:
1. Mark the failing task as `- [!] Task Name: Failed - <reason>`.
2. **Dynamically insert remediation subtasks** directly under the failing item:
   ```markdown
   - [!] Phase 8: Oracle Differential Verification
     - [ ] Diagnose mismatch on small test seed #42
     - [ ] Repair reference source logic
     - [ ] Re-run brute differential verification
   ```
3. Execute and complete the remediation subtasks sequentially.
4. Once all recovery subtasks pass, mark the parent phase as `- [x] Completed (Recovered)`.

## 6. Pre-Completion Audit

Before declaring final success:
- The agent must verify that **every** task in `todo.md` is checked off as `- [x]`.
- Zero `- [ ]`, zero `- [-]`, and zero unresolved `- [!]` items may remain.
- If any item is unresolved, the agent must continue execution or, if unrecoverable, record `FAIL` in `report.md`.


## Subtask-aware trap tests and MAX-boundary policy

Every trap, adversarial, corner-case, or special test must belong to a specific subtask and satisfy **all constraints of that subtask**, including its maximum input bounds and any structural restrictions. Never place a test that exceeds a subtask's limits into that subtask merely because it targets a bug or weak solution.

In `MAX` mode (the default), trap tests must also be generated at the maximum permitted scale of their assigned subtask whenever the trap's logic can be preserved at that scale. This prevents weak solutions from passing a trap only because it was placed in an easier or smaller subtask.

For each trap test, record in the test plan/report:
- intended subtask and its score percentage;
- exact bounds/structural constraints it satisfies;
- which bug or incorrect approach it targets;
- whether it reaches the subtask's maximum limit (and if not, why the trap requires a smaller/exceptional case).

Keep inherently small special cases (such as N=1, empty/minimal input, or a logically necessary tiny counterexample) as explicit exceptions, but do not mislabel them as MAX-boundary tests. Ensure each subtask's final/boundary tests actually reach its maximum values and its trap tests do not violate that subtask's constraints.
