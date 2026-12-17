# Freestanding profile runtime prototype plan

## Overview
Goal: a libc-free build of the LLVM instrumentation profile runtime that supports only
`__llvm_profile_reset_counters`, `__llvm_profile_get_size_for_buffer`,
`__llvm_profile_write_buffer`, `__llvm_profile_merge_from_buffer` and
`__llvm_profile_check_compatibility` (declared in
`compiler-rt/include/profile/instr_prof_interface.h`).

Approach (decided with user): do NOT create a new directory. Start from the existing
`COMPILER_RT_PROFILE_BAREMETAL` configuration in `compiler-rt/lib/profile`, build it
empirically, and fix/trim whatever fails or still pulls in libc. Defaults assumed:
ELF target using linker `__start_`/`__stop_` section symbols
(`InstrProfilingPlatformLinux.c`), output stays readable by `llvm-profdata`,
byte-coverage and bitmap support are kept, no binary IDs.

## Sub-tasks

### 1. Get a baseline baremetal build
- **Intent**: see what the existing baremetal path already gives us and what breaks.
- **Expected outcomes**: a recorded list of compile/link errors and undefined symbols.
- **Todo**:
  1. `git status` / check `compiler-rt/lib/profile` for scratch files: `InstrProfiling.c` has a stray `#error` on line 1, and `t.c` / `t.o` are untracked scratch. Confirm with user, then remove the `#error` (do not touch `t.c`/`t.o`).
  2. Find an existing build dir (or configure a minimal one) with `-DCOMPILER_RT_PROFILE_BAREMETAL=ON`; if a full CMake build is awkward, compile the sources directly with `clang -c -ffreestanding -fno-builtin -DCOMPILER_RT_PROFILE_BAREMETAL=1 -I compiler-rt/lib -I compiler-rt/include`.
  3. Sources to compile: `InstrProfiling.c`, `InstrProfilingInternal.c`, `InstrProfilingBuffer.c`, `InstrProfilingMerge.c`, `InstrProfilingVersionVar.c`, `InstrProfilingWriter.c`, `InstrProfilingPlatformLinux.c`.
  4. Inspect with `nm -u` for undefined libc symbols (expect `memcpy`, `memset`, `<string.h>` / `<limits.h>` includes).
- **Relevant context**: `compiler-rt/lib/profile/CMakeLists.txt` (baremetal source list, lines ~62-96, flags ~152-156), `InstrProfilingPort.h` (baremetal `PROF_ERR` stubs).
- **Status**: [ ] pending

### 2. Remove libc dependencies
- **Intent**: make the object files truly freestanding.
- **Expected outcomes**: `nm -u` shows no libc symbols; no hosted headers included.
- **Todo**:
  1. Replace `memcpy` (`lprofBufferWriter` in `InstrProfilingWriter.c`) and `memset` (`InstrProfiling.c`) with `__builtin_memcpy`/`__builtin_memset` guarded appropriately or tiny local byte loops under baremetal.
  2. Drop `<string.h>` / `<limits.h>` includes where unused (`InstrProfiling.c`, `InstrProfilingWriter.c`).
  3. Check `<stdint.h>`/`<stddef.h>` only (compiler-provided, fine for freestanding).
  4. Confirm `PROF_ERR` in `InstrProfilingMerge.c` is a no-op in baremetal.
- **Relevant context**: `InstrProfilingWriter.c:42-57`, `InstrProfiling.c:55-94`, `InstrProfilingMerge.c:132-137`.
- **Status**: [ ] pending

### 3. Trim unneeded code
- **Intent**: shrink to the five-function prototype.
- **Expected outcomes**: smaller sources, still building.
- **Todo** (only after 1-2 succeed; each removal re-verified by build):
  1. Value profiling: `VPMergeHook`, `writeOneValueProfData`, `writeValueProfData`, BufferIO/`FreeHook`/`DynamicBufferIOBuffer`, `VPDataReaderType` use, vnodes accessors.
  2. Continuous mode and page-size padding in `InstrProfilingBuffer.c`.
  3. VTable / vtable-names sections, uniform (GPU) counters.
  4. Timestamp / temporal-profile code and `ProfileDumped` bookkeeping.
- **Relevant context**: `InstrProfilingBuffer.c`, `InstrProfilingWriter.c`, `InstrProfilingMerge.c`, `InstrProfilingInternal.h`, `InstrProfiling.h`.
- **Status**: [ ] pending

### 4. Smoke test
- **Intent**: prove the five APIs work against a real instrumented program.
- **Expected outcomes**: a freestanding test links without libc; buffer output parses with `llvm-profdata show`; merge/check-compatibility return 0 on own output, reset zeroes counters.
- **Todo**:
  1. Small instrumented C program (`-fprofile-instr-generate -ffreestanding -nostdlib`, `-D__LLVM_INSTR_PROFILE_GENERATE`) with a static buffer and own `_start`/main.
  2. Call get_size -> write_buffer -> check_compatibility -> merge -> reset; emit buffer via a minimal mechanism (e.g. run under a hosted wrapper or dump through a syscall).
  3. Validate with `llvm-profdata show`.
- **Relevant context**: `compiler-rt/include/profile/instr_prof_interface.h`.
- **Status**: [ ] pending
