# 02 — Custom CMake Modules

> **Level**: 🔴 Advanced

---

## Custom Modules ဆိုတာ ဘာလဲ?

CMake modules သည် reusable `.cmake` ဖိုင်များဖြစ်ပြီး `include()` သို့မဟုတ် `find_package()` ဖြင့် load လုပ်နိုင်သည်။

---

## Module Types

| Type | ဖိုင်အမည် | အသုံးပြုပုံ |
|------|-----------|------------|
| **Find Module** | `Find<Package>.cmake` | External package ရှာဖွေရန် |
| **Utility Module** | `<Name>.cmake` | Helper functions |
| **Config Module** | `<Package>Config.cmake` | Package config (install လုပ်ပြီးနောက်) |

---

## Find Module ဖန်တီးခြင်း

### Directory Structure

```
project/
├── CMakeLists.txt
└── cmake/
    └── FindMyLib.cmake
```

### FindMyLib.cmake

```cmake
# FindMyLib.cmake
#
# ရှာဖွေသောအခါ:
#   find_package(MyLib REQUIRED)
#
# Results:
#   MyLib_FOUND       - ရှာတွေ့ပါက TRUE
#   MyLib_INCLUDE_DIR  - Include directory
#   MyLib_LIBRARY      - Library file
#   MyLib::MyLib       - Imported target

include(FindPackageHandleStandardArgs)

# ရှာဖွေခြင်း
find_path(MyLib_INCLUDE_DIR
    NAMES mylib/mylib.h
    PATHS
        /usr/local/include
        /usr/include
        $ENV{MYLIB_ROOT}/include
)

find_library(MyLib_LIBRARY
    NAMES mylib
    PATHS
        /usr/local/lib
        /usr/lib
        $ENV{MYLIB_ROOT}/lib
)

# Standard args check
find_package_handle_standard_args(MyLib
    DEFAULT_MSG
    MyLib_LIBRARY
    MyLib_INCLUDE_DIR
)

# Imported target ဖန်တီးခြင်း
if(MyLib_FOUND AND NOT TARGET MyLib::MyLib)
    add_library(MyLib::MyLib UNKNOWN IMPORTED)
    set_target_properties(MyLib::MyLib PROPERTIES
        IMPORTED_LOCATION "${MyLib_LIBRARY}"
        INTERFACE_INCLUDE_DIRECTORIES "${MyLib_INCLUDE_DIR}"
    )
endif()

mark_as_advanced(MyLib_INCLUDE_DIR MyLib_LIBRARY)
```

### Usage

```cmake
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
find_package(MyLib REQUIRED)
target_link_libraries(my_app PRIVATE MyLib::MyLib)
```

---

## Utility Module ဖန်တီးခြင်း

### CompilerWarnings.cmake

```cmake
# cmake/CompilerWarnings.cmake
function(set_project_warnings target_name)
    option(WARNINGS_AS_ERRORS "Treat warnings as errors" OFF)

    set(MSVC_WARNINGS /W4 /WX)
    set(CLANG_WARNINGS -Wall -Wextra -Wpedantic)
    set(GCC_WARNINGS ${CLANG_WARNINGS})

    if(WARNINGS_AS_ERRORS)
        list(APPEND CLANG_WARNINGS -Werror)
        list(APPEND GCC_WARNINGS -Werror)
        list(APPEND MSVC_WARNINGS /WX)
    endif()

    target_compile_options(${target_name} PRIVATE
        $<$<CXX_COMPILER_ID:MSVC>:${MSVC_WARNINGS}>
        $<$<CXX_COMPILER_ID:Clang>:${CLANG_WARNINGS}>
        $<$<CXX_COMPILER_ID:GNU>:${GCC_WARNINGS}>
    )
endfunction()
```

### Usage

```cmake
include(CompilerWarnings)
set_project_warnings(my_app)
```

---

## Sanitizers Module

```cmake
# cmake/Sanitizers.cmake
function(enable_sanitizers target_name)
    option(ENABLE_ASAN "Enable Address Sanitizer" OFF)
    option(ENABLE_TSAN "Enable Thread Sanitizer" OFF)
    option(ENABLE_UBSAN "Enable Undefined Behavior Sanitizer" OFF)

    if(ENABLE_ASAN)
        target_compile_options(${target_name} PRIVATE -fsanitize=address -fno-omit-frame-pointer)
        target_link_options(${target_name} PRIVATE -fsanitize=address)
    endif()

    if(ENABLE_TSAN)
        target_compile_options(${target_name} PRIVATE -fsanitize=thread)
        target_link_options(${target_name} PRIVATE -fsanitize=thread)
    endif()

    if(ENABLE_UBSAN)
        target_compile_options(${target_name} PRIVATE -fsanitize=undefined)
        target_link_options(${target_name} PRIVATE -fsanitize=undefined)
    endif()
endfunction()
```

```cmake
# Usage
include(Sanitizers)
enable_sanitizers(my_app)
```

```bash
cmake -B build -DENABLE_ASAN=ON
```

---

## Static Analysis Module

```cmake
# cmake/StaticAnalysis.cmake
find_program(CLANG_TIDY_EXE NAMES "clang-tidy")
find_program(CPPCHECK_EXE NAMES "cppcheck")

if(CLANG_TIDY_EXE)
    set(CMAKE_CXX_CLANG_TIDY ${CLANG_TIDY_EXE})
    message(STATUS "clang-tidy enabled: ${CLANG_TIDY_EXE}")
endif()

if(CPPCHECK_EXE)
    set(CMAKE_CXX_CPPCHECK
        ${CPPCHECK_EXE}
        --suppress=missingIncludeSystem
        --enable=all
        --std=c++17
    )
    message(STATUS "cppcheck enabled: ${CPPCHECK_EXE}")
endif()
```

---

## Custom Command

```cmake
# Version header auto-generation
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/version.hpp.in
    ${CMAKE_CURRENT_BINARY_DIR}/generated/version.hpp
    @ONLY
)

# Custom command for code generation
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/generated/parser.cpp
    COMMAND ${Python3_EXECUTABLE}
        ${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate_parser.py
        -o ${CMAKE_CURRENT_BINARY_DIR}/generated/parser.cpp
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate_parser.py
            ${CMAKE_CURRENT_SOURCE_DIR}/grammar/parser.grammar
    COMMENT "Generating parser source code"
    VERBATIM
)
```

---

## ExternalProject (Advanced FetchContent Alternative)

```cmake
include(ExternalProject)

ExternalProject_Add(
    external_lib
    GIT_REPOSITORY https://github.com/example/lib.git
    GIT_TAG v1.0.0
    CMAKE_ARGS
        -DCMAKE_INSTALL_PREFIX=${CMAKE_BINARY_DIR}/external
        -DBUILD_SHARED_LIBS=OFF
    BUILD_COMMAND ${CMAKE_COMMAND} --build <BINARY_DIR>
    INSTALL_COMMAND ${CMAKE_COMMAND} --install <BINARY_DIR>
)
```

---

## နောက်တစ်ဆင့်

Custom modules ဖန်တီးတတ်ပါပြီ။ နောက်သင်ခန်းစာမှာ **cross-compilation** လုပ်နည်းကို သင်ပါမည်။

→ [03 — Cross Compilation](03-cross-compilation.md)
