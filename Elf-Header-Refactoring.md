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