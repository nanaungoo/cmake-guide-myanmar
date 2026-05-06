# 01 — Libraries နှင့် Targets

> **Level**: 🟡 Intermediate

---

## Modern CMake: Target-Based Approach

Modern CMake (3.0+) မှာ **target** ကို center ထားပြီး build system ကို define လုပ်ပါသည်။ Target ဆိုတာ —

- **Executable** (`add_executable`)
- **Library** (`add_library`)

တစ်ခုချင်းစီ target ရဲ့ properties များကို `target_*()` commands ဖြင့် သတ်မှတ်ပါသည်။

---

## Multi-File Project Structure

```
my-lib/
├── CMakeLists.txt
├── include/
│   └── mylib/
│       ├── math_utils.hpp
│       └── string_utils.hpp
└── src/
    ├── math_utils.cpp
    └── string_utils.cpp
```

### include/ Directory Convention

```
include/
└── mylib/              ← Namespace directory
    ├── math_utils.hpp  ← #include <mylib/math_utils.hpp>
    └── string_utils.hpp
```

ဒီ convention ကို သုံးခြင်းဖြင့် include path collision များကို ရှောင်ရှားနိုင်ပါသည်။

---

## Static Library ဖန်တီးခြင်း

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20)
project(MyLib LANGUAGES CXX)

# Static library define
add_library(mylib STATIC
    src/math_utils.cpp
    src/string_utils.cpp
)

# Include directories
target_include_directories(mylib
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

# C++ standard
target_compile_features(mylib PUBLIC cxx_std_17)
```

### Generator Expressions (အကျဉ်းချုပ်)

```cmake
$<BUILD_INTERFACE:...>    ← Build time မှာသာ
$<INSTALL_INTERFACE:...>  ← Install time မှာသာ
```

ဒါကြောင့် build လုပ်တုန်းက source include ကို သုံးပြီး install လုပ်ပြီးနောက် install include ကို သုံးမည်ဖြစ်သည်။

---

## Shared Library ဖန်တီးခြင်း

```cmake
add_library(mylib SHARED
    src/math_utils.cpp
    src/string_utils.cpp
)

# Symbol visibility
set_target_properties(mylib PROPERTIES
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

# SOVERSION
set_target_properties(mylib PROPERTIES
    VERSION 1.0.0
    SOVERSION 1
)
```

### Symbol Visibility

| Property | ရှင်းလင်းချက် |
|----------|-------------|
| `CXX_VISIBILITY_PRESET hidden` | Default: symbols ကို hidden ထားသည် |
| `VISIBILITY_INLINES_HIDDEN ON` | Inline functions ကိုလည်း hidden ထားသည် |

Export လုပ်လိုသော symbols များကို —

```cpp
#ifdef _WIN32
  #define MYLIB_EXPORT __declspec(dllexport)
#else
  #define MYLIB_EXPORT __attribute__((visibility("default")))
#endif

class MYLIB_EXPORT MyClass {
    // ...
};
```

---

## Object Library

Object library သည် object files (.o / .obj) များကို compile လုပ်ပြီး သိမ်းဆည်းပေးသည်။ Shared + Static library နှစ်ခုလုံးအတွက် reuse လုပ်နိုင်သည်။

```cmake
# Object files များ compile လုပ်ခြင်း
add_library(mylib_objects OBJECT
    src/math_utils.cpp
    src/string_utils.cpp
)

# Static library
add_library(mylib_static STATIC $<TARGET_OBJECTS:mylib_objects>)

# Shared library
add_library(mylib_shared SHARED $<TARGET_OBJECTS:mylib_objects>)
```

---

## Interface-Only Library

Header-only library များအတွက် —

```cmake
add_library(mylib INTERFACE)

target_include_directories(mylib
    INTERFACE
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_compile_features(mylib INTERFACE cxx_std_17)
```

---

## Alias Target

```cmake
add_library(MyProject::mylib ALIAS mylib)
```

Alias သုံးခြင်းဖြင့် —

```cmake
# အခြား project မှ
find_package(MyProject REQUIRED)
target_link_libraries(app PRIVATE MyProject::mylib)
```

Namespace ပါသော alias သည် find_package နှင့် target ရှိ/မရှိ ကို စစ်ဆေးပေးသည်။

---

## ဥပမာ: Multi-Target Project

```
project/
├── CMakeLists.txt
├── lib/
│   ├── CMakeLists.txt
│   ├── include/mylib/calculator.hpp
│   └── src/calculator.cpp
├── app/
│   ├── CMakeLists.txt
│   └── main.cpp
└── tests/
    ├── CMakeLists.txt
    └── test_calculator.cpp
```

### Top-level CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(MultiTarget VERSION 1.0.0 LANGUAGES CXX)

add_subdirectory(lib)
add_subdirectory(app)
add_subdirectory(tests)
```

### lib/CMakeLists.txt

```cmake
add_library(calculator src/calculator.cpp)

target_include_directories(calculator
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
)

target_compile_features(calculator PUBLIC cxx_std_17)

# Alias
add_library(MyProject::Calculator ALIAS calculator)
```

### app/CMakeLists.txt

```cmake
add_executable(app main.cpp)

target_link_libraries(app
    PRIVATE
        MyProject::Calculator
)
```

---

## နောက်တစ်ဆင့်

Libraries နှင့် targets များကို သင်ယူပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ external dependencies များကို **find_package()** ဖြင့် ရှာဖွေနည်းကို သင်ပါမည်။

→ [02 — find_package()](02-find-package.md)
