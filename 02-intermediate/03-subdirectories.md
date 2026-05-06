# 03 — Subdirectories ဖြင့် Multi-Directory Projects

> **Level**: 🟡 Intermediate

---

## add_subdirectory() ဆိုတာ ဘာလဲ?

`add_subdirectory()` သည် child directory ထဲရှိ `CMakeLists.txt` ကို include လုပ်ပြီး sub-project ကို build system ထဲ ထည့်ပေးသည်။

---

## Project Structure

```
my-project/
├── CMakeLists.txt              ← Top-level
├── src/
│   ├── CMakeLists.txt
│   └── main.cpp
├── libs/
│   ├── engine/
│   │   ├── CMakeLists.txt
│   │   ├── include/engine/core.hpp
│   │   └── src/core.cpp
│   └── utils/
│       ├── CMakeLists.txt
│       ├── include/utils/helper.hpp
│       └── src/helper.cpp
└── tests/
    ├── CMakeLists.txt
    └── test_core.cpp
```

---

## Top-level CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyProject VERSION 1.0.0 LANGUAGES CXX)

# Global settings
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Options
option(BUILD_TESTS "Build tests" ON)

# Subdirectories
add_subdirectory(libs/engine)
add_subdirectory(libs/utils)
add_subdirectory(src)

if(BUILD_TESTS)
    add_subdirectory(tests)
endif()
```

---

## Library Subdirectory (libs/engine/CMakeLists.txt)

```cmake
add_library(engine src/core.cpp)

target_include_directories(engine
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_compile_features(engine PUBLIC cxx_std_17)

# Alias for modern usage
add_library(MyProject::Engine ALIAS engine)
```

---

## Application Subdirectory (src/CMakeLists.txt)

```cmake
add_executable(my_app main.cpp)

target_link_libraries(my_app
    PRIVATE
        MyProject::Engine
        MyProject::Utils
)
```

---

## parent scope vs child scope

### Variable Scope Rules

```cmake
# Parent (top-level CMakeLists.txt)
set(MY_VAR "parent_value")

add_subdirectory(subdir)

# subdir/ ထဲမှာ set လုပ်ထားသော MY_VAR ကို
# parent မှာ မမြင်ရပါ (child scope)
```

### PARENT_SCOPE ဖြင့် Variable ပို့ခြင်း

```cmake
# child CMakeLists.txt
set(MY_VAR "child_value" PARENT_SCOPE)
```

### CACHE Variable ဖြင့် Global Scope

```cmake
set(MY_GLOBAL_VAR "value" CACHE STRING "Description")
```

---

## Source Groups (IDE Organization)

```cmake
target_sources(engine
    PRIVATE
        src/core.cpp
        src/renderer.cpp
        src/audio.cpp
)

# IDE ထဲမှာ folder structure ပြရန်
source_group(
    TREE ${CMAKE_CURRENT_SOURCE_DIR}
    PREFIX "Source Files"
    FILES
        src/core.cpp
        src/renderer.cpp
        src/audio.cpp
)
```

---

## INTERFACE Library ဖြင့် Shared Settings

```cmake
# cmake/ProjectSettings.cmake
add_library(project_settings INTERFACE)

target_compile_features(project_settings INTERFACE cxx_std_17)
target_compile_options(project_settings
    INTERFACE
        $<$<CXX_COMPILER_ID:MSVC>:/W4>
        $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra>
)
```

```cmake
# တစ်ခုချင်းစီ CMakeLists.txt များထဲ
target_link_libraries(my_target PRIVATE project_settings)
```

ဒီနည်းဖြင့် compile options များကို project-wide shared လုပ်နိုင်ပါသည်။

---

## External Project ကို Subdirectory အဖြစ် သုံးခြင်း

```cmake
# External project ကို download + add_subdirectory
include(FetchContent)

FetchContent_Declare(
    spdlog
    GIT_REPOSITORY https://github.com/gabime/spdlog.git
    GIT_TAG v1.13.0
)
FetchContent_MakeAvailable(spdlog)

# Now use as subdirectory target
target_link_libraries(my_app PRIVATE spdlog::spdlog)
```

---

## နောက်တစ်ဆင့်

Multi-directory projects များ ဖန်တီးတတ်ပါပြီ။ နောက်သင်ခန်းစာမှာ **CTest** ဖြင့် testing လုပ်နည်းကို သင်ပါမည်။

→ [04 — Testing with CTest](04-testing-with-ctest.md)
