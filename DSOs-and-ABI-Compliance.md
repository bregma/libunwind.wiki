The **libunwind** project produces multiple DSOs. The dependencies between these DSOs should be minimal (it should be possible to use only that DSO that provides the functionality the programmer needs) yet all of them can also be linked into a binary to provide all of the functionality it needs.

There are a number of helper functions that are common to all of these DSOs. It is necessary to avoid name clashes between them.

In addition, ABI and API stability is required across all changes to these DSOs.

Here are some rules I'm suggesting to satisfy these requirements.

1. Smaller functions should be `static inline` in headers (`..._i.h` files). These functions can be unit tested directly.
2. Larger function should have hidden visibility and be linked into convenience libraries for unit testing.o
3. The entire project should be built with `-fvisibility=hidden` and the public API annotated with an UNW_PUBLIC macro in the header files that wraps `__attribute__((visibility("default")))` to make the public API explicit.  The alternative is a linker versioning script.

Microsoft Windows Visual Studio compiler does not support the `__attribute((visibility("hidden)))` approach. Instead, it support an approach siimilar to `-fvisibility=hidden` by always making symbols hidden unless they are explicitly marked as exported. Sounds like this is the thing to do.

# A plan

1. Create UNW_PUBLIC macros (differing for MSVC and GCC/Clang).
2. Annotate all public functions documented in `check-namespace.sh` with that macro
3. Add default flag of `fvisibility=hidden` to the autotools and meson builds
4. Run the ABI checks