# v2.9.0 — MAX by default

- Expand the distinct WA/TLE pool (20+ generated approaches where feasible). Require 95% per non-sample scored file in MAX, seek 100%, and independently verify any unavoidable shortfall.
- MAX is the default; AUTO is explicit opt-in.
- Require 100% measured registered wrong-target kill coverage, MAX-scale evidence and zero unresolved survivors.
- Audit each logical answer file, reject homogeneous YES/NO files where mixing is legal, and require 10%-90% when attainable for t >= 10.
- Regenerate weak tests from source and re-run all final evidence. Preserve official scoring, immutable samples and proven special exceptions.
- See [MAX quality gate](docs/MAX_QUALITY_GATE.md).
