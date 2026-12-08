# testlib Policy

Use testlib as the preferred C++ library for direct testcase generation, validation and custom checking when applicable.

## Mandatory include form

Every testlib-based C++ source must use exactly:

```cpp
#include "testlib.h"
```

Do not use the angle-bracket form:

```cpp
#include <testlib.h>
```

The quoted include searches the source file's directory first and then configured include directories. Ensure the approved `testlib.h` is available through one of those locations. Copy the exact header used by the build into `files/testlib.h` when the Polygon package profile requires it.

## Typical APIs

Generators: `registerGen`, `rnd` and related generator helpers.

Validators: `registerValidation`, `inf`, `ensure`, `ensuref`.

Checkers: `registerTestlibCmd`, `ouf`, `ans`, `quitf`.

## Agent-generated code

The bundle does not ship ready-made generator, validator or checker source. The agent must write the required C++ source for the actual problem.

Before compilation, locate the approved `testlib.h` installation and ensure its directory is available to the compiler. Verify that the quoted include resolves on the detected host.

## Reproducibility

Use deterministic seeds/parameters for generated tests. Record them in internal provenance.

## Integrity

Validator failures are generator failures. Do not manually patch generated input/output to bypass a validator or checker problem. Fix source and regenerate.

## Scope

Python or other languages may be used for non-executable orchestration only when there is a concrete reason, but C++ is preferred for executable test-engineering components and all solution/brute/generator/validator/checker/benchmark/protected-runner code.
