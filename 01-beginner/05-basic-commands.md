# 05 — Basic CMake Commands

> **Level**: 🟢 Beginner

---

## အခြေခံ Commands များ

ဒီသင်ခန်းစာမှာ CMake ရဲ့ အသုံးအများဆုံး commands များကို သင်ယူပါမည်။

---

## project()

Project ကို define လုပ်ပေးသည်။ `CMakeLists.txt` ထဲမှာ **တစ်ကြိမ်သာ** သုံးသင့်ပါသည် (top-level)။

```cmake
project(MyProject
    VERSION 2.1.0
    DESCRIPTION "A sample project"
    LANGUAGES CXX C
)
```

### Auto-set Variables

`project()` ကို call လုပ်ပြီးနောက် variables များစွာ auto-set ဖြစ်သွားမည် —

| Variable | Value |
|----------|-------|
| `PROJECT_NAME` | `MyProject` |
| `PROJECT_VERSION` | `2.1.0` |
| `PROJECT_SOURCE_DIR` | Source directory path |
| `PROJECT_BINARY_DIR` | Build directory path |
| `CMAKE_PROJECT_NAME` | Top-level project name |

---

## add_executable()

Executable ကို define လုပ်ပေးသည်။

```cmake
# Basic
add_executable(my_app main.cpp)

# Multiple source files
add_executable(my_app
    main.cpp
    utils.cpp
    config.cpp
)
```

---

## add_library()

Library ကို define လုပ်ပေးသည်။

```cmake
# Static library (.a / .lib)
add_library(my_lib STATIC
    lib_source1.cpp
    lib_source2.cpp
)

# Shared library (.so / .dll)
add_library(my_shared SHARED
    lib_source1.cpp
    lib_source2.cpp
)

# Module library (plugin)
add_library(my_module MODULE
    plugin.cpp
)
```

| Library Type | ရှင်းလင်းချက် | File Extension |
|-------------|-------------|----------------|
| `STATIC` | Link-time မှာ executable ထဲ ထည့်ပေးသည် | `.a` / `.lib` |
| `SHARED` | Runtime မှာ load လုပ်သည် | `.so` / `.dll` / `.dylib` |
| `MODULE` | Plugin အဖြစ် `dlopen()` ဖြင့် load | `.so` / `.dll` |

---

## target_include_directories()

Include paths ကို သတ်မှတ်ပေးသည်။

```cmake
target_include_directories(my_app
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)
```

### Visibility Keywords

| Keyword | ရှင်းလင်းချက် |
|---------|-------------|
| `PUBLIC` | Target ကိုယ်တိုင်ရော၊ ယင်းကို link လုပ်သော target များပါ သုံးနိုင်သည် |
| `PRIVATE` | Target ကိုယ်တိုင်သာ သုံးနိုင်သည် |
| `INTERFACE` | Target ကိုယ်တိုင် မသုံးဘဲ၊ link လုပ်သော target များသာ သုံးနိုင်သည် |

---

## target_link_libraries()

Libraries များကို target သို့ link လုပ်ပေးသည်။

```cmake
# Own library
target_link_libraries(my_app PRIVATE my_lib)

# System library
target_link_libraries(my_app PRIVATE pthread)

# Multiple libraries
target_link_libraries(my_app
    PRIVATE
        my_lib
        another_lib
    PUBLIC
        pthread
)
```

---

## target_compile_features()

C++ feature များကို သတ်မှတ်ပေးသည်။

```cmake
# C++17 standard သုံးရန်
target_compile_features(my_app PRIVATE cxx_std_17)

# Specific feature
target_compile_features(my_app PRIVATE cxx_nullptr)
```

---

## target_compile_definitions()

Preprocessor definitions များကို သတ်မှတ်ပေးသည်။

```cmake
target_compile_definitions(my_app
    PRIVATE
        MY_DEFINE=1
        DEBUG_MODE
        VERSION_STRING="1.0.0"
)
```

ဒါသည် compiler ကို `-DMY_DEFINE=1 -DDEBUG_MODE -DVERSION_STRING="1.0.0"` ပေးပို့ခြင်းနှင့် တူပါသည်။

---

## target_compile_options()

Compiler flags များကို သတ်မှတ်ပေးသည်။

```cmake
target_compile_options(my_app
    PRIVATE
        -Wall
        -Wextra
        -Wpedantic
)
```

---

## message()

Output message များကို ပြသပေးသည်။

```cmake
message(STATUS "This is a status message")
message(WARNING "This is a warning")
message(FATAL_ERROR "This stops CMake immediately")
message(SEND_ERROR "This shows error but continues")
message(AUTHOR_WARNING "For developers")
```

---

## set() နှင့် option()

```cmake
# Normal variable
set(CMAKE_CXX_STANDARD 17)

# User-configurable option
option(ENABLE_TESTS "Build tests" ON)
option(ENABLE_DOCS "Build documentation" OFF)

# Option ကို အသုံးပြုခြင်း
if(ENABLE_TESTS)
    add_subdirectory(tests)
endif()
```

---

## Complete Example

ဒီဥပမာမှာ commands အများစုကို ပေါင်းစပ်ပြထားပါသည် —

```cmake
cmake_minimum_required(VERSION 3.20)

project(MyApp
    VERSION 1.0.0
    LANGUAGES CXX
)

option(ENABLE_LOGGING "Enable logging" ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(my_app
    src/main.cpp
    src/utils.cpp
)

target_include_directories(my_app
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_options(my_app PRIVATE -Wall -Wextra)

if(ENABLE_LOGGING)
    target_compile_definitions(my_app PRIVATE ENABLE_LOGGING)
endif()

message(STATUS "Building ${PROJECT_NAME} v${PROJECT_VERSION}")
```

---

## 🎉 Beginner Level ပြီးပါပြီ!

အခြေခံ CMake သင်ခန်းစာများ ပြီးဆုံးပါပြီ။ နောက် level မှာ —

- Libraries များ ဖန်တီးခြင်း
- Dependencies များ စီမံခြင်း
- Testing
- Packaging

→ [02-intermediate/](../02-intermediate/01-libraries-and-targets.md)
