## Requirements

Present should support any compiler compatible with ANSI C (C89) or any C++
compiler. However, it is recommended to use a version that supports stdint.h
(required since C99). Also, C99 variadic macros are used for shortcut macros
that make it easier to create and initialize some of the types in C (the
`ClockTime_create(...)` and `Date_create(...)` macros).

Present is meant to work across platforms. If there is an issue compiling it
on a certain platform, please file an issue report.

No part of the Present implementation uses dynamic memory access, so it can be
used on systems that don't support `malloc` and friends, and you don't have to
worry about doing any special cleanup for Present types.

## Building

First, make sure you have all git submodules:

    git submodule update --init --recursive

Present comes with both a traditional `Makefile` and a `CMakeLists.txt` file
that can be used for compilation. However, using CMake is recommended as it
exposes more options and features.

### Using CMake

Basic CMake usage on UNIX-like systems:

    mkdir build-cmake
    cd build-cmake
    cmake ..
    make

CMake also supports various IDEs (CLion, Visual Studio) and a variety of
platforms (including Windows).

When compiling with CMake, you can set various options to change the build. For
the full list of build options, see the top of the `CMakeLists.txt` file.

Some common configuration options include:

- `COMPILE_REPL`: whether to compile the Present REPL
- `COMPILE_TESTS`: whether to compile the Present unit tests
- `PRESENT_USE_PTHREAD`: whether to use the pthread (POSIX threads) library to
  ensure thread safety when calling traditionally non-thread-safe C standard
  library functions (including `mktime`, `gmtime`, and `localtime`).
  **NOTE: This only works if Present is the only part of the program that calls
  these functions directly.**

### Using a Makefile

If, for some reason, you need to use the traditional Makefile, first you will
have to copy `include/present-config.h.in` to `include/present-config.h`,
filling in the version numbers and changing all the `#cmakedefine _____`
statements to `#define _____` to enable any of those features.