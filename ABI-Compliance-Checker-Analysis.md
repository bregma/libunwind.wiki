**libunwind** needs a way to verify the ABI(s) for releases to ensure nothing has changed, or to aid in documenting changes.
There are 2 ABIs to worry about: one for the public API (`unw_*()`) and one for the internal API (invoked by remotes like coredump or ptrace).

The current ABI check is just to run `check-namespace.sh` during a `make check` run, which only detects if symbols are removed or added.

- https://github.com/lvc/abi-compliance-checker
    - too hard to get this to work right
- https://sourceware.org/libabigail/manual/index.html
    - apt-get install abigail-tools
    - build with `CFLAGS=-g -Og`
    - `abidw` to generate baseline for each CPU-OS (or OS-CPU?) target
    - keep baseline in src/abi/${target_arch}-$(target-os}.abi
    - `abidiff` to check against baseline