---
trigger: always_on
description: "Always-on protected execution limits and process-tree termination policy."
---
# OJ Protected Execution

- The agent must generate the protected runner itself for the detected OS/toolchain.
- Do not use a pre-written Python/C++ runner from the bundle.
- Use official per-test time and memory limits for solutions, references and mutants (fallback 1000 ms and 1 GiB when unspecified). Apply separate protected helper limits per `config/execution-limits.yaml`. Reproduce timeouts under the same limits before counting a TLE.
- Active runaway auto-break: detect and break processes that hang, run into infinite loops (`while(true)`), or enter infinite recursion past their hard time limit.
- Exceeding any limit or breaking runaway execution requires killing the complete process tree (parent and all descendant tasks).
- No timed-out or runaway child may remain running in the background.
- Prefer native OS resource/process APIs.
- If reliable enforcement cannot be established, do not run unprotected; after reasonable recovery mark the problem FAIL.
