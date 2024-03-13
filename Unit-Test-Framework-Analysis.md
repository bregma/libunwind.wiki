# Unit Test Frameworks

The advantages of using a unit test framework for unit test include the following.
- Standardized reporting format that can be integrated into third-party tools
- Consistent diagnostics
- Quicker read on purpose of test and cause of failure

| Test Suite                                            | License  | Header-only? | Fork Mode? | Has Timeout? | Coverage? |
| ----------                                            | -------  | ------------ | ---------- | ------------ | --------- |
|[tau](https://github.com/jasmcaus/tau/)                | MIT      | Y            |  N         |  N/A         |  |
|[unity](https://github.com/ThrowTheSwitch/Unity)       | MIT      | N (1)        |  N?        |  N/A         |  |
|[check](https://github.com/libcheck/check)             | LGPL-2.1 | N            |  Y         |  Y           |  Y |
|[criterion](https://github.com/Snaipe/Criterion/)      | MIT      | N            |  Y         |  Y           |  |
|[cester](https://github.com/exoticlibraries/libcester) | MIT      | Y (2)        |  Y         |  N           |  |
|[acutest](https://github.com/mity/acutest)             | MIT      | Y (2)        |  Y         |  N           |  |

1. Two headers and a C file for simple vendoring
2. May require port to QNX (uses `#ifdef __unix__`)

# Unit Test Framework Requirements

Ideally, a unit test framework would offer the following features.
* run tests in a subprocess
    * catch and report crashes
    * provide timeouts to detect endless loops
    * allow multiple simultaneous test runs
* provide optional test setup and teardown
    * test group and test-specific setup and teardown
* provide meaningful error messages
* controlled verbosity
* multiple output formats