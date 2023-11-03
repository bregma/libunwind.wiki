Unit Test Frameworks

The advantages of using a unit test framework for unit test include the following.
- Standardized reporting format that can be integrated into third-party tools
- Consistent diagnostics
- Quicker read on purpose of test and cause of failure

| Test Suite                                            | License  | Header-only? | Runs in Separate Process? |
| ----------                                            | -------  | ------------ | ------------------------- |
|[tau](https://github.com/jasmcaus/tau/)                | MIT      | Y            | N  |
|[unity](https://github.com/ThrowTheSwitch/Unity)       | MIT      | N (1)        | N? |
|[check](https://github.com/libcheck/check)             | LGPL-2.1 | N            | Y  |
|[criterion](https://github.com/Snaipe/Criterion/)      | MIT      | N            | Y  |
|[cester](https://github.com/exoticlibraries/libcester) | MIT      | Y (2)        | Y  |
|[acutest](https://github.com/mity/acutest)             | MIT      | Y (2)        | Y  |

1. Two headers and a C file for simple vendoring
2. May require port to QNX (uses `#ifdef __unix__`)