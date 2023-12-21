Breakdown
---------

The unit tests needs to broken into several suites. For example, local and generic variants (`-lunwind-generic` and `-lunwind`).

A separate suite for the MI, DWARF, and ELF stuff. These probably need local and generic variants?

Separate suites for each remote, plus for setjmp.

The DWARF Tests
---------------

The ELF Tests
-------------

The MI Tests
------------

- refactor builds into a convenience library
    - there's the common stuff built into every DSO
    ```
    libunwind_la_SOURCES_common =              \
	$(libunwind_la_SOURCES_os)             \
	mi/init.c                              \
	mi/flush_cache.c                       \
	mi/mempool.c                           \
	mi/strerror.c
    ```
    - does there need to be a local/generic version of the mi convenience library (`src/Makefile.am` looks like maybe yes)
    ```
    libunwind_la_SOURCES_generic =             \
	mi/Gaddress_validator.c                \
	mi/Gdestroy_addr_space.c               \
	mi/Gdyn-extract.c                      \
	mi/Gdyn-remote.c                       \
	mi/Gfind_dynamic_proc_info.c           \
	mi/Gget_accessors.c                    \
	mi/Gget_fpreg.c                        \
	mi/Gget_proc_info_by_ip.c              \
	mi/Gget_proc_name.c                    \
	mi/Gget_reg.c                          \
	mi/Gput_dynamic_unwind_info.c          \
	mi/Gset_cache_size.c                   \
	mi/Gset_caching_policy.c               \
	mi/Gset_fpreg.c                        \
	mi/Gset_iterate_phdr_function.c        \
	mi/Gset_reg.c                          \
	mi/Gget_elf_filename.c
    ```
    and
    ```
    libunwind_la_SOURCES_local_nounwind =      \
	$(libunwind_la_SOURCES_os_local)       \
	mi/backtrace.c                         \
	mi/dyn-cancel.c                        \
	mi/dyn-info-list.c                     \
	mi/dyn-register.c                      \
	mi/Laddress_validator.c                \
	mi/Ldestroy_addr_space.c               \
	mi/Ldyn-extract.c                      \
	mi/Lfind_dynamic_proc_info.c           \
	mi/Lget_accessors.c                    \
	mi/Lget_fpreg.c mi/Lset_fpreg.c        \
	mi/Lget_proc_info_by_ip.c              \
	mi/Lget_proc_name.c                    \
	mi/Lget_reg.c                          \
	mi/Lput_dynamic_unwind_info.c          \
	mi/Lset_cache_size.c                   \
	mi/Lset_caching_policy.c               \
	mi/Lset_iterate_phdr_function.c        \
	mi/Lset_reg.c                          \
	mi/Lget_elf_filename.c
    ```
    Not to mention a copy of `mi_init.c` built into every DSO.

- True Generic Sources
    - The `mi/flush_cache.c` source file
        - The `unw_flush_cache()` function

    - The `mi/init.c` source file
        - The `mi_init()` function

    - The `mi/mempool.c` source file (and associated API)
        - The `mempool_init()` function
        - The `mempool_alloc()` function
        - The `mempool_free()` function
        - The `GET_MEMORY()` macro

    - The `mi/strerror.c` source file
        - The `unw_strerror()` function

- Local/Generic Sources
    - The `mi/*address_validator.c` source files

        There is no difference between the local and the generic versions of this function. Duplicate `mi/Laddress_validator.c` and `mi/Gaddress_validator.c` source files can be combined into a single `mi/unw_address_validator.c`

        - The `unw_address_validator()` function

    - The `mi/Gdestroy_adress_space.c` source files
        - The local `unw_destroy_addr_space()` function
        - The generic `unw_destroy_addr_space()` function

    - The `mi/*dyn-extract.c` source files
        - The local `unwi_extract_dynamic_proc_info()` function
        - The generic `unwi_extract_dynamic_proc_info()` function

    - The `mi/*find_dynamic_proc_info.c` source files
        - The local `unwi_find_dynamic_proc_info()` function
        - The generic `unwi_find_dynamic_proc_info()` function

    - The `mi/*get_accessors.c` source files

        The two source files (local and generic) export the same symbols but have differing implementations because they call local- and generic-mangled implementation functions.

        - The local `unw_get_accessors()` function
        - The local `unw_get_accessors_int()` function
        - The generic `unw_get_accessors()` function
        - The generic `unw_get_accessors_int()` function

    - The `mi/*get_fpreg.c` source files
        - The local `unw_get_fpreg()` function
        - The generic `unw_get_fpreg()` function

The Libunwind Tests
-------------------
