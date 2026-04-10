# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Souffle is an industrial-strength Datalog compiler. It translates Datalog programs (`.dl` files) either to parallel C++ code (synthesis) or executes them directly via an interpreter. Written in C++17 using Flex/Bison for parsing.

## Build Commands

```bash
# Configure (out-of-source build required)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build -j$(nproc)

# Common CMake options:
#   -DSOUFFLE_DOMAIN_64BIT=ON       64-bit domain values
#   -DSOUFFLE_USE_OPENMP=OFF        Disable OpenMP
#   -DSOUFFLE_SANITISE_MEMORY=ON    Enable ASAN/UBSAN
#   -DSOUFFLE_TEST_EVALUATION=ON    Enable evaluation tests (slow)
```

## Testing

```bash
# Run all tests
ctest --test-dir build --output-on-failure -j$(nproc)

# Run tests matching a pattern (by category or name)
ctest --test-dir build -R "semantic" --output-on-failure
ctest --test-dir build -R "^semantic/aggregate1" --output-on-failure

# Run by label (positive, negative, interpreted, compiled, unit_test)
ctest --test-dir build -L "unit_test" --output-on-failure

# List available tests
ctest --test-dir build --show-only
```

Each integration test has three subtests: `_setup`, `_run_souffle`, and `_compare_*`. Running with `-R "testname"` picks up all three via CTest fixtures.

### Test directory layout

```
tests/<category>/<test_name>/
  <test_name>.dl          # Datalog source
  <test_name>.out         # Expected stdout
  <test_name>.err         # Expected stderr
  *.csv                   # Expected output relations
  facts/                  # Input fact files (optional)
```

Categories: `semantic`, `syntactic`, `evaluation`, `example`, `interface`, `provenance`, `profile`, `scheduler`, `swig`, `libsouffle_interface`.

## Code Formatting

- Style: Google-based, configured in `.clang-format`
- Column limit: 110, indent width: 4 (spaces), pointer left-aligned
- CI enforces `clang-format` and `clang-tidy` on all PRs
- Format check: `sh/run_test_format.sh`

## Compilation Pipeline Architecture

```
Datalog (.dl)
  --> Parser (src/parser/: scanner.ll + parser.yy)
  --> AST (src/ast/)
  --> AST Transformations (src/ast/transform/: 75+ passes including
      SemanticChecker, TypeChecker, ComponentInstantiation, MagicSet, etc.)
  --> AST-to-RAM Translation (src/ast2ram/: semi-naive or provenance strategy)
  --> RAM (src/ram/)
  --> RAM Transformations (src/ram/transform/: parallelization, indexing, etc.)
  --> Backend:
      - Synthesiser (src/synthesiser/): generates standalone C++ code
      - Interpreter (src/interpreter/Engine.cpp): direct execution
```

### Key source directories

- **src/parser/**: Flex lexer (`scanner.ll`) and Bison grammar (`parser.yy`)
- **src/ast/**: AST node types; `analysis/` for type system, SCC graph, grounding; `transform/` for optimization/validation passes
- **src/ast2ram/**: Translates AST to RAM IR. Strategies in `seminaive/` and `provenance/`
- **src/ram/**: Relational Abstract Machine IR; `analysis/` and `transform/` subdirectories
- **src/synthesiser/**: C++ code generation from RAM (`Synthesiser.cpp` is ~137KB)
- **src/interpreter/**: Direct RAM execution engine (`Engine.cpp` is ~84KB)
- **src/include/souffle/**: Public headers — data structures (B-tree, Brie, eqrel), I/O interfaces, profiling, SWIG bindings
- **src/MainDriver.cpp**: Orchestrates the full compilation pipeline
- **src/Global.cpp**: CLI option parsing and global configuration

### Entry points

- `src/souffle.cpp`: CLI main
- `src/MainDriver.cpp`: `souffle::main()` — drives parsing, transforms, translation, and backend execution
- `src/souffle_prof.cpp`: Profiling tool

## Dependencies

Required: CMake 3.15+, C++17 compiler, Flex, Bison, pthreads, Python 3 (for test harness).
Optional: SQLite3, zlib, libffi, ncurses, OpenMP, SWIG (for Python/Java bindings).
