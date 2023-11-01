Unit Test Framewroks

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