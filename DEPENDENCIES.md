# External Dependencies

This document lists all external dependencies discovered by skimming the CMake files in this repository.

## Required Packages

The following packages **must** be installed on your system before building `revng`.

| Package | CMake Discovery | Components / Notes |
|---------|-----------------|-------------------|
| **LLVM** | `find_package(LLVM REQUIRED CONFIG)` | Core, Support, IRReader, ScalarOpts, Linker, Analysis, Object, TransformUtils, BitWriter, BitReader, InstCombine, CodeGen, Passes, TargetParser, Target, GlobalISel, IPO, Vectorize, X86AsmParser, X86CodeGen, X86Desc, X86Info |
| **MLIR** | `find_package(MLIR REQUIRED CONFIG)` | MLIRBytecodeReader, MLIRBytecodeWriter, MLIRDialect, MLIRParser, MLIRIR, MLIRInferTypeOpInterface, MLIRPass, MLIRTransforms, MLIRTransformUtils, MLIROptLib, and others |
| **Clang** | `find_package(Clang REQUIRED CONFIG)` | Compiler front-end libraries |
| **Python 3** | `find_package(Python COMPONENTS Interpreter Development REQUIRED)` | Both the interpreter and development headers/libraries |
| **libarchive** | `include(FindLibArchive)` (fatal error if not found) | Archive / tarball handling (`GzipTarFile.cpp`, `Tar.cpp`) |
| **zlib** | Linked directly as `-lz` | Compression (`GzipStream.cpp`) |
| **zstd** | Linked directly as `-lzstd` | Compression (`ZstdStream.cpp`) |
| **Boost** | `find_package(Boost REQUIRED COMPONENTS unit_test_framework)` | Unit-test framework (needed to build the unit tests under `tests/unit/`) |
| **nanobind** | Linked directly as `nanobind` | Python ↔ C++ bindings (`lib/Pipebox/`, `python/`, `tests/pypeline/cpp/`) |

## Optional Packages

| Package | CMake Discovery | Purpose |
|---------|-----------------|---------|
| **Doxygen** | `find_package(Doxygen)` (not REQUIRED) | API documentation generation (`docs/`) |
| **mkdocs** | `find_program(MKDOCS NAMES mkdocs)` | HTML documentation site (`mkdocs.yml`) |
| **Valgrind** | `check_include_files(valgrind/callgrind.h …)` | Enables `HAVE_VALGRIND_CALLGRIND_H` if the header is present |

## CMake Version Requirement

```
cmake_minimum_required(VERSION 3.15.0)
```

## Notes

- No `FetchContent` or `ExternalProject` calls are used — all dependencies must be **pre-installed** on the system.
- LLVM, MLIR, and Clang must be built with CMake config files available (i.e. installed via a package that ships `LLVMConfig.cmake`, `MLIRConfig.cmake`, and `ClangConfig.cmake`).
- A C++20-capable compiler (e.g. GCC ≥ 10 or Clang ≥ 12) is required (`-std=c++20` is set unconditionally).
