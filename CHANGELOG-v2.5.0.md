# Changelog

## v2.5.0
- Added explicit AUTO/MAX testcase difficulty modes. MAX mode drives principal stress cases to each subtask's effective maximum limits rather than using a smooth size ramp, while retaining independently audited special/edge cases.
- Exported verified Polygon and Themis ZIPs to `outputs/<problem-id>/`; `work/<problem-id>/` is reserved for source, intermediates, logs, reports and staging.
- Added staged-package and final-output-archive verification requirements, plus output path/hash reporting.

# v2.4.2

- Hardened I/O immutability. The agent must not change stdin/stdout versus file I/O or explicit filenames.
- Added explicit checks across statement, problem.xml, problem-properties.json, solution/brute/benchmark execution.
- Added mandatory English + Vietnamese tutorial coverage when tutorials are supported.
- Added dedicated I/O and bilingual tutorial contracts.
