# Part I -- Header Restructuring

## Overview & Goals

Untangle the monolithic `include/libunwind_i.h` and clarify header boundaries across `include/` and `src/` without breaking ABI stability, public header compatibility (`include/api/`, `include/libunwind*.h`, `include/dwarf.h`), or cross-platform builds (32-bit/64-bit Linux and FreeBSD)[cite: 1, 2].

### Target Layering & Include Order

To prevent circular dependencies and ensure target overrides (`include/tdep/<arch>/libunwind_i.h`) continue to see base definitions, headers are ordered from leaf dependencies upward:

1. **`include/libunwind_i.h` (Umbrella):** Loads `config.h`, `compiler.h`, `UNWI_DEFAULT_CACHING_POLICY`, `unreachable()`, and `UNW_ALIGN`, includes the subsystem headers below in acyclic order, and includes `"tdep/libunwind_i.h"` at the end[cite: 1, 2].
2. **`include/os_i.h` (OS, Locking & Memory):** System headers, byte-order detection (`UNW_BYTE_ORDER`, `byte_order_is_*`, `target_is_big_endian`), weak `pthread_*` wrappers, `SIGPROCMASK` / `lock_*` macros, signal-safe `mi_mmap` / `mi_munmap` / `GET_MEMORY`, `unw_address_is_valid`, `unw_page_size` / `unw_page_start`, `print_error`, and `Debug` / `Dprintf`[cite: 2].
3. **`include/elf_i.h` (Base ELF & Dynamic Image):** `<elf.h>` / `<sys/elf.h>` detection, `UNW_ELFCLASS32` / `UNW_ELFCLASS64`, fallback `PT_GNU_EH_FRAME` / `PT_ARM_EXIDX` constants, `struct elf_image`, `struct elf_dyn_info` (including `UNW_TARGET_IA64` and `UNW_TARGET_ARM` fields), and `invalidate_edi`[cite: 2].
4. **`include/dyn_i.h` (Dynamic Unwind Info):** `unwi_*_dynamic_proc_info`, `unwi_put_dynamic_unwind_info`, `unwi_dyn_remote_*`, `unwi_dyn_validate_cache`, `unwi_iterate_phdr_for_ip`, `_U_dyn_info_list`, `_U_dyn_info_list_lock`, and `_U_dyn_info_list_addr`[cite: 2].
5. **`include/dwarf_unwind_i.h` (DWARF & Target Hooks):** `fpreg_debug_value`, `ACCESS_MEM_FAST`, `DWARF_GET_MEM_LOC`, `DWARF_GET_REG_LOC`, and `#ifndef` fallback hooks (`TDEP_DWARF_SP`, `tdep_get_func_addr`, `DWARF_IS_VAL_LOC`, `DWARF_VAL_LOC`) aligned alongside `include/dwarf_i.h` and `include/tdep-*/dwarf-config.h`[cite: 1, 2].
6. **`src/elf32.h`, `src/elf64.h`, `src/elfxx.h`, `src/elfxx_i.h` (Word-Width ELF Views):**
   * `src/elf32.h` and `src/elf64.h` define `UNW_ELF_CLASS` (`UNW_ELFCLASS32` / `UNW_ELFCLASS64`) and include `elfxx.h`[cite: 3, 4].
   * `src/elfxx.h` narrows its includes to the new ELF/OS headers rather than pulling in the entire monolithic `libunwind_i.h` unnecessarily, keeping `ELF_W` / `Elf_W` / `elf_w`, `elf_w(valid_object)`, `elf_map_image`, `elf_w(get_program_segment)`, and `elf_w(program_header_table)`[cite: 2, 5].
   * `src/elfxx_i.h` documents and enforces explicit prerequisites (`Elf_W`, `elf_w`, `UNW_ENOINFO`) for `elf_w(dynamic_symtab_count)`[cite: 6].

---

## Refactoring Checklist

### Phase 1: Baseline & Audit
- [ ] Record baseline build logs and TAP test results before moving any files
- [ ] Separate installed public headers (`include/api/`, `include/libunwind*.h`, `include/dwarf.h`) from internal headers[cite: 1]
- [ ] Audit include dependencies across `include/libunwind_i.h`, `src/elf{32,64,xx,xx_i}.h`, `include/tdep-*/`, and `src/`[cite: 1, 2, 3, 4, 5, 6]
  - [ ] Verify where `src/elfxx.h` relies on `struct elf_image`, `mi_mmap`, and `mi_munmap`[cite: 2, 5]
  - [ ] Verify where `src/elfxx_i.h` relies on `Elf_W`, `elf_w`, and `-UNW_ENOINFO`[cite: 5, 6]
  - [ ] Check `include/tdep-*/libunwind_i.h` for overrides of `TDEP_DWARF_SP`, `tdep_get_func_addr`, and `DWARF_VAL_LOC`[cite: 1, 2]

### Phase 2: ELF & Subsystem Header Extraction
- [ ] Extract endianness, ELF `Phdr` constants, `struct elf_image`, `struct elf_dyn_info`, and `invalidate_edi` into `include/elf_i.h`[cite: 2]
- [ ] Refactor `src/elf32.h`, `src/elf64.h`, `src/elfxx.h`, and `src/elfxx_i.h` around `include/elf_i.h` and `include/os_i.h`[cite: 2, 3, 4, 5, 6]
  - [ ] Keep `UNW_ELF_CLASS32` / `UNW_ELF_CLASS64` guards in `src/elf32.h` and `src/elf64.h`[cite: 3, 4]
  - [ ] Narrow `src/elfxx.h` includes (`<fcntl.h>`, `<unistd.h>`, `<sys/mman.h>`, `<sys/stat.h>`, `<stdint.h>`, `<string.h>`) and replace monolithic `libunwind_i.h` dependency where possible[cite: 2, 5]
  - [ ] Ensure `src/elfxx_i.h` has explicit prerequisite includes or guards for `Elf_W`, `elf_w`, and `UNW_ENOINFO`[cite: 5, 6]
- [ ] Move DWARF access/location macros, `tdep` fallback hooks, and `fpreg_debug_value` into `include/dwarf_unwind_i.h` and align with `include/dwarf_i.h`[cite: 1, 2]
- [ ] Extract `pthread`/locking macros, `mi_mmap` / `mi_munmap`, page helpers, and `Debug` / `Dprintf` into `include/os_i.h`[cite: 2]
- [ ] Extract dynamic unwind-info declarations and `phdr` iteration into `include/dyn_i.h`[cite: 2]
- [ ] Slim `include/libunwind_i.h` down to an umbrella header with strict leaf-first include ordering[cite: 2]

### Phase 3: Build & CI Verification
- [ ] Update Autotools `Makefile.am` header/source lists and distribution rules
- [ ] Verify public header installation (`make install`) and exported ABI symbol tables remain unchanged
- [ ] Run full builds and TAP test suites on 32-bit and 64-bit Linux and FreeBSD targets

# Part II -- `elf_image` refactoring

Each phase can be tracked as a GitHub Project item. Public API signatures remain unchanged. Unit tests are listed in the phase where the behavior they cover is introduced.

## Phase 1 — Centralize ELF declarations in internal headers

- [ ] **Add `include/libunwind_elf.h`** as a private internal header. Use a project-specific name to avoid colliding with the system `<elf.h>`. Move into it:
  - [ ] `struct elf_image` and `struct elf_dyn_info`.
  - [ ] ELF image ownership definitions and image/dyn-info accessors.
  - [ ] Shared ELF setup currently in `include/libunwind_i.h`, including ELF-specific system-header setup and class definitions, where dependencies permit.
  - [ ] Shared declarations such as `tdep_get_elf_image()`.
  - [ ] Class-independent image lifecycle and bounds helpers, once designed in Phase 2.

- [ ] **Update `include/libunwind_i.h`** to include the new ELF header after its common prerequisites are defined. Remove ELF declarations and definitions moved to `libunwind_elf.h`.

- [ ] **Update `src/elfxx.h` and `src/elfxx_i.h`** to include `libunwind_elf.h`. Keep `Elf_W`/`elf_w` macros and class-specific parsing helpers in the `elfxx` headers.

- [ ] **Remove duplicated `tdep_get_elf_image()` declarations** from the architecture headers under `include/tdep-*/libunwind_i.h`; rely on the shared declaration.

- [ ] **Keep the forward declaration and DWARF-specific API in `include/dwarf.h`.** It only needs to refer to `struct elf_dyn_info`.

- [ ] **Update `Makefile.am`** to list `include/libunwind_elf.h` in `noinst_HEADERS`. Update any other explicit header distribution lists if encountered.

**Tests and checks**
- [ ] No runtime unit test is required for this declaration-only phase.
- [ ] Build existing ELF tests and the normal library to verify the new include relationships.
- [ ] Confirm the new header is not installed as a public header.

**Complete when:** shared ELF declarations are in `libunwind_elf.h`, width-specific parsing remains in `elfxx` headers, and the build succeeds.

## Phase 2 — Define the image API and invariants

- [ ] **In `include/libunwind_elf.h`, define image state** to distinguish:
  - [ ] Readable image size from mapping/allocation size (See Note 1).
  - [ ] Owned storage from borrowed storage (See Note 2).
  - [ ] Cleanup method for owned mappings versus allocated buffers.

- [ ] **Add static inline lifecycle operations:**
  - [ ] Initialize an empty image.
  - [ ] Initialize a borrowed image view.
  - [ ] Adopt owned storage.
  - [ ] Release owned storage or forget a borrowed view.
  - [ ] Move or swap ownership without copying it.
  - [ ] Access an image held in `elf_dyn_info`.

- [ ] **Add static inline checked accessors** for image validity and bounded byte ranges. Use subtraction-based checks (`offset <= size` and `length <= size - offset`) to avoid overflow.

- [ ] **Route `invalidate_edi()` through the new API.** It must release or forget its image according to ownership, then reset unwind-cache fields.

- [ ] **Document ownership:** an owning image has one owner and must not be copied; use an explicit move/swap operation. Do not add a reference count unless implementation work identifies a need for shared ownership.

**Tests**
- [ ] **Add `tests/test-elf-image.c`** for empty, borrowed, and owned initialization; move/swap; release/forget; and range boundaries.
- [ ] **Add `tests/elf-image-test.h`** if shared fixture helpers are useful. Tests must initialize images through the API, not direct field assignment.
- [ ] Test zero-length and exact-end ranges, out-of-range offsets, oversized lengths, and integer-overflow attempts.
- [ ] Register the test in `tests/meson.build` and `tests/Makefile.am`.

**Complete when:** lifecycle and bounds semantics are defined, tested, and documented.

## Phase 3 — Centralize image creation, replacement, and cleanup

- [ ] **Update `src/elfxx.h`:**
  - [ ] Route `elf_map_image()` through the adoption API.
  - [ ] Handle empty files, mapping failures, invalid ELF headers, and cleanup without partially initialized state.
  - [ ] Route image validation and cleanup through helpers.

- [ ] **Update platform image discovery:**
  - [ ] `src/os-linux.c`: represent vDSO copying/mapping and failure cleanup through the image API.
  - [ ] `src/os-freebsd.c`, `src/os-hpux.c`, `src/os-qnx.c`, and `src/os-solaris.c`: route mapping/adoption through the API while preserving path-only behavior.

- [ ] **Update `src/coredump/_UCD_elf_map_image.c`:**
  - [ ] Represent core-file and backing-file images through the API.
  - [ ] Track readable extent separately from mapped extent (`p_filesz` versus `p_memsz`).
  - [ ] Confirm and encode ownership of `ucd_file_map()` results.
  - [ ] Use the correct cleanup operation on malformed images and failed mappings.

- [ ] **Update `src/elfxx.c`:**
  - [ ] Replace manual mapping swaps in `load_debuginfo()` with move/swap operations.
  - [ ] Route MiniDebugInfo allocation and cleanup through the API.
  - [ ] Replace direct unmaps, null assignments, and field-based cleanup in debuglink loading and CRC-failure paths.

- [ ] **Update `src/dwarf/Gfind_proc_info-lsb.c`:**
  - [ ] Initialize local images through the API.
  - [ ] Replace direct unmaps and resets with release operations.
  - [ ] Keep decompressed debug-frame buffers’ lifetime distinct from mapped images.

- [ ] **Update coredump invalidation paths:** `src/coredump/_UCD_get_proc_name.c`, `src/coredump/_UCD_find_proc_info.c`, and `src/coredump/_UPT_get_dyn_info_list_addr.c`. Replace “set the image pointer to null before invalidation” workarounds with explicit release/forget operations.

- [ ] **Update owner initialization and teardown:** `src/coredump/_UCD_create.c`, `src/coredump/_UCD_destroy.c`, `src/ptrace/_UPT_create.c`, `src/ptrace/_UPT_destroy.c`, `src/nto/unw_nto_create.c`, and `src/nto/unw_nto_destroy.c`.

**Tests**
- [ ] Extend `tests/test-elf-image.c` to verify failed adoption leaves a valid empty state and release is performed exactly once.
- [ ] Test that borrowed-image cleanup does not release the borrowed storage.
- [ ] Test differing readable and mapped lengths, including the coredump-style `p_filesz < p_memsz` case.
- [ ] If the mapping logic is factored into a testable helper, add focused mapping tests there; otherwise cover the ownership/lifetime contract at the image API and run existing coredump tests.

**Complete when:** all image construction, ownership transfers, and cleanup use lifecycle helpers, including failure paths.

## Phase 4 — Make ELF parsing use checked accessors

- [ ] **Update `src/elfxx.h`:**
  - [ ] Make `valid_object()`, `get_program_segment()`, and `program_header_table()` use image accessors.
  - [ ] Check the full ELF header before dereferencing it.
  - [ ] Validate entry sizes, counts, and ranges before returning table pointers.

- [ ] **Update `src/elfxx.c`:**
  - [ ] Migrate section-table and string-table reads.
  - [ ] Migrate dynamic symbol, hash, and string-table reads.
  - [ ] Migrate load-offset and virtual-address calculations.
  - [ ] Migrate build-ID, note, debuglink, and MiniDebugInfo parsing.
  - [ ] Validate every file-derived offset, size, and iteration count before pointer formation or traversal.
  - [ ] Guard ELF-derived arithmetic against overflow.
  - [ ] Return bounded spans or validated lengths wherever callers iterate or copy data.

- [ ] **Update `src/dwarf/Gfind_unwind_table.c`:**
  - [ ] Read headers, program headers, dynamic entries, `.eh_frame_hdr`, and related offsets through checked accessors.
  - [ ] Bound every dynamic-entry and frame-header read.

- [ ] **Update `src/ia64/Gfind_unwind_table.c`:**
  - [ ] Replace direct pointer arithmetic and table walks.
  - [ ] Validate section/program-header sizes and ranges, dynamic entries, unwind-table ranges, and global-pointer reads.

**Tests**
- [ ] Update `tests/test-elf32-find-section.c` and `tests/test-elf64-find-section.c`:
  - [ ] Initialize test images through the API.
  - [ ] Retain malformed section/string-table cases.
  - [ ] Add truncated-header/table, invalid entry-size, and range-boundary cases.
- [ ] Update `tests/test-elf32-dynamic-symtab.c` and `tests/test-elf64-dynamic-symtab.c`:
  - [ ] Initialize test images through the API.
  - [ ] Retain decoy-table boundary cases.
  - [ ] Add malformed dynamic-table, symbol-table, string-table, and segment-boundary cases.
- [ ] Review `tests/test-elf32-gnu-hash.c` and `tests/test-elf64-gnu-hash.c`; add truncated hash-table and invalid symbol-count cases if the helper contract changes.

**Complete when:** parsing code cannot read image bytes through unchecked base pointers or unchecked ranges, and malformed-input tests pass.

## Phase 5 — Migrate remaining users and audit direct access

- [ ] **Update ptrace unwinding:** `src/ptrace/_UPT_find_proc_info.c` and `src/ptrace/_UPT_get_dyn_info_list_addr.c`. Use the `elf_dyn_info` accessor when passing the embedded image to platform mapping and unwind-table discovery.

- [ ] **Update coredump unwinding:** `src/coredump/_UCD_get_proc_name.c`, `src/coredump/_UCD_find_proc_info.c`, and `src/coredump/_UPT_get_dyn_info_list_addr.c`. Use embedded-image accessors and correct ownership operations.

- [ ] **Update NTO unwinding:** `src/nto/unw_nto_find_proc_info.c` to use the embedded-image accessor when mapping and finding unwind tables.

- [ ] **Update context declarations if needed:** `src/coredump/_UCD_internal.h`, `src/ptrace/_UPT_internal.h`, and `src/nto/unw_nto_internal.h`. Keep these structs as owners; do not duplicate image-management logic.

- [ ] **Search the full tree** for direct reads or writes of image state, including aliases and embedded forms such as `ei.image`, `ei.size`, `edi->ei.image`, and `ui->edi.ei.size`. Migrate remaining consumer access.

- [ ] **Retain type-only uses where appropriate.** Keep `tdep_get_elf_image()` signatures accepting `struct elf_image *`; `include/dwarf.h` may retain a forward declaration for `struct elf_dyn_info`.

**Tests**
- [ ] Run the existing coredump, ptrace, and NTO tests that exercise proc-info lookup and image invalidation.
- [ ] Add or extend a coredump regression test if needed to verify that switching images and destroying the context releases only owned mappings.
- [ ] No new unit tests are needed for purely mechanical caller changes if the lifecycle and parser tests above cover the affected behavior.
- [ ] Rebuild each supported backend that compiles the changed call sites.

**Complete when:** image field access is confined to the image implementation/accessor layer; all other code uses the API.

## Phase 6 — Final test registration, validation, and audit

- [ ] Confirm all new tests are registered in `tests/meson.build` and `tests/Makefile.am`.
- [ ] Run `test-elf-image` and the ELF32/ELF64 section, dynamic-symbol, and GNU-hash tests.
- [ ] Run coredump, ptrace, and other relevant integration tests.
- [ ] Run the available full test suite and build matrix, including coredump, ptrace, NTO, ARM, and IA-64 configurations.
- [ ] Repeat the full-tree direct-field-access search; verify only the designated image implementation/accessor layer accesses the fields.
- [ ] Confirm the new ELF header remains private and no public API signatures or installed public headers changed.

**Complete when:** focused and integration tests pass, all relevant configurations build, and the access audit is clean.

## Notes

1. “Owned” describes **who is responsible for releasing the storage**; it isn’t a separate kind of storage from “mapped” or “allocated.” I should have worded that checklist item as “distinguish owned images from borrowed views.”

In the current code:

- **Image-owned mappings:** `elf_map_image()` in `src/elfxx.h` maps a file into an `elf_image`; callers later unmap it or transfer it when loading separate debug information. `src/os-linux.c` also maps a vDSO copy into an image.
- **Image-owned allocated data:** `src/elfxx.c` allocates MiniDebugInfo output into an image and releases it after lookup.
- **Borrowed image view:** `ucd_file_map()` in `src/coredump/ucd_file_table.c` returns a mapping cached and owned by the `ucd_file_t`; `CD_elf_map_image()` places that pointer in `ui->edi.ei`. The image wrapper must not independently release that storage.
- **Coredump segment mapping:** `CD_elf_map_image()` also directly maps core-file segment data into `ui->edi.ei`; that mapping is owned through the image/context cleanup path.

So the refactor should record both the **storage kind** (for example, mmap or allocation) and the **release responsibility** (owned here or borrowed). Those are independent properties.

2. “Owned” describes **who is responsible for releasing the storage**; it isn’t a separate kind of storage from “mapped” or “allocated.” I should have worded that checklist item as “distinguish owned images from borrowed views.”

In the current code:

- **Image-owned mappings:** `elf_map_image()` in `src/elfxx.h` maps a file into an `elf_image`; callers later unmap it or transfer it when loading separate debug information. `src/os-linux.c` also maps a vDSO copy into an image.
- **Image-owned allocated data:** `src/elfxx.c` allocates MiniDebugInfo output into an image and releases it after lookup.
- **Borrowed image view:** `ucd_file_map()` in `src/coredump/ucd_file_table.c` returns a mapping cached and owned by the `ucd_file_t`; `CD_elf_map_image()` places that pointer in `ui->edi.ei`. The image wrapper must not independently release that storage.
- **Coredump segment mapping:** `CD_elf_map_image()` also directly maps core-file segment data into `ui->edi.ei`; that mapping is owned through the image/context cleanup path.

So the refactor should record both the **storage kind** (for example, mmap or allocation) and the **release responsibility** (owned here or borrowed). Those are independent properties.

# Part III -- `elf_image` analysis

I’ll trace the type’s declarations and usages across the repository, then separate direct and `elf_dyn_info`-embedded uses.

The repository is at the supplied commit. I’m now mapping the indirect paths from `elf_dyn_info` (`edi`) to `ei`, plus architecture and test entry points.

At commit `4fdd7a556d0e9bea49715110c112612c89fec9e6`, `struct elf_image` is used in two main ways:

## Direct uses

- **Type definition and embedding:** [include/libunwind_i.h#L394-L402](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/include/libunwind_i.h#L394-L402)
  - Defines `struct elf_image { void *image; size_t size; }`.
  - Embeds it as `struct elf_image ei` in `struct elf_dyn_info`.

- **ELF parsing and symbol lookup:** [src/elfxx.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/elfxx.c)
  - Section and string-table lookup.
  - Program-header lookup and virtual-address translation.
  - Dynamic-symbol lookup.
  - Load-offset calculation.
  - Procedure-name and IP-range lookup.
  - MiniDebugInfo extraction and lookup.
  - `.gnu_debuglink`, build-ID, separate debug file, and debuginfo loading.
  - Public declarations are in [src/elfxx.h](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/elfxx.h).

- **Standalone proc-name/IP-range loading:** [src/elfxx.c#L741-L815](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/elfxx.c#L741-L815)
  - `get_proc_name()` and `get_proc_ip_range()` allocate local `struct elf_image ei` instances.
  - Populated through `tdep_get_elf_image()`, optionally replaced by separate debug information, then unmapped.

- **Local DWARF EH-frame discovery:** [src/dwarf/Gfind_proc_info-lsb.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/dwarf/Gfind_proc_info-lsb.c)
  - Uses local `ei` instances to map an executable and locate `.eh_frame`.
  - Used both for debug-frame loading and fallback EH-frame section discovery.

- **Coredump support:**
  - [_UCD_elf_map_image.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/coredump/_UCD_elf_map_image.c) obtains a pointer to the embedded image.
  - [_UCD_get_proc_name.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/coredump/_UCD_get_proc_name.c) also creates a separate local `ei` when trying a debug file.

- **Platform image discovery:**
  - [src/os-linux.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/os-linux.c)
  - [src/os-freebsd.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/os-freebsd.c)
  - [src/os-solaris.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/os-solaris.c)
  - [src/os-hpux.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/os-hpux.c)
  - [src/os-qnx.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/os-qnx.c)

  These implement or help implement `tdep_get_elf_image()` and either map the ELF file or return path-only information.

- **Architecture declarations:** All target headers declare `tdep_get_elf_image(..., struct elf_image *ei, ...)`, covering AArch64, Alpha, ARM, HPPA, IA-64, LoongArch64, MIPS, OpenRISC, PPC32, PPC64, RISC-V, S390X, SH, SPARC64, x86, and x86-64.

- **Tests:** ELF32/ELF64 find-section and dynamic-symbol-table tests allocate and pass `struct elf_image` directly.

## Uses through `elf_dyn_info`

- **Core container:** [include/libunwind_i.h#L400-L421](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/include/libunwind_i.h#L400-L421)
  - `elf_dyn_info` owns `ei` alongside cache/debug/ARM unwind records.
  - `invalidate_edi()` unmaps `edi->ei.image`, clears the structure, and resets cached formats.

- **Ptrace remote unwinding:** [src/ptrace/_UPT_internal.h](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/ptrace/_UPT_internal.h)
  - `UPT_info` contains `struct elf_dyn_info edi`.
  - [_UPT_find_proc_info.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/ptrace/_UPT_find_proc_info.c) passes `&edi->ei` to `tdep_get_elf_image()`, then passes `edi` to unwind-table discovery.
  - `_UPT_get_dyn_info_list_addr.c` maps `&ui->edi.ei` for dynamic unwinder discovery.
  - Destroy and dyn-info-list paths invalidate or unmap the embedded image.

- **Coredump unwinding:** [src/coredump/_UCD_internal.h](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/coredump/_UCD_internal.h)
  - `UCD_info` contains `struct elf_dyn_info edi`.
  - Coredump unwind-table discovery uses `&ui->edi.ei` and caches unwind records inside `ui->edi`.
  - `_UCD_elf_map_image.c` aliases `ei` directly to `&ui->edi.ei`.
  - `_UCD_get_proc_name.c` performs symbol lookup through `&ui->edi.ei`.
  - Creation, destruction, dyn-info lookup, and proc-info lookup initialize or invalidate the embedded image.

- **NTO/QNX unwinding:** [src/nto/unw_nto_internal.h](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/nto/unw_nto_internal.h)
  - `unw_nto_internal_t` contains `struct elf_dyn_info edi`.
  - [unw_nto_find_proc_info.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/nto/unw_nto_find_proc_info.c) passes `&uni->edi.ei` to platform image discovery and `&uni->edi` to unwind-table discovery.

- **DWARF unwind-table discovery:** [src/dwarf/Gfind_unwind_table.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/dwarf/Gfind_unwind_table.c)
  - Reads headers, program headers, dynamic entries, `.eh_frame_hdr`, and `.debug_frame` through `&edi->ei`.
  - Stores discovered cache/debug/ARM data in `edi->di_cache`, `edi->di_debug`, or `edi->di_arm`.

- **IA-64 unwind-table discovery:** [src/ia64/Gfind_unwind_table.c](https://github.com/libunwind/libunwind/blob/4fdd7a556d0e9bea49715110c112612c89fec9e6/src/ia64/Gfind_unwind_table.c)
  - Uses `edi->ei.image` and `edi->ei.size` to parse ELF headers, section headers, dynamic information, unwind tables, and global pointers.
  - Stores the resulting IA-64 table metadata in `edi->di_cache`.
