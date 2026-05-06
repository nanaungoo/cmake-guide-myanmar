# 02 — find_package() ဖြင့် Dependencies ရှာဖွေခြင်း

> **Level**: 🟡 Intermediate

---

## find_package() ဆိုတာ ဘာလဲ?

`find_package()` သည် external libraries များကို ရှာဖွေပြီး CMake targets များအဖြစ် import လုပ်ပေးသည်။

---

## Module Mode vs Config Mode

### Module Mode

CMake ရဲု့ built-in `Find<Package>.cmake` modules များကို သုံးသည်။

```cmake
find_package(Threads REQUIRED)
```

CMake ထဲတွင် ပါဝင်သော modules များ —

- `FindThreads` — pthread
- `FindOpenGL` — OpenGL
- `FindZLIB` — zlib
- `FindCURL` — libcurl
- `FindPNG` — libpng
- `FindJPEG` — libjpeg

### Config Mode

Library ကိုယ်တိုင်ပါဝင်သော `<Package>Config.cmake` ဖိုင်ကို သုံးသည်။

```cmake
find_package(Boost REQUIRED COMPONENTS filesystem system)
```

---

## find_package() အသုံးပြုပုံ

### Basic Usage

```cmake
find_package(Boost REQUIRED)
```

### COMPONENTS

```cmake
find_package(Boost REQUIRED
    COMPONENTS filesystem system regex
)
```

### Optional

```cmake
find_package(CUDA QUIET)
if(CUDA_FOUND)
    message(STATUS "CUDA available")
endif()
```

### Version Requirement

```cmake
find_package(Boost 1.80 REQUIRED)
```

---

## အသုံးများသော Packages များ

### Threads

```cmake
find_package(Threads REQUIRED)
target_link_libraries(my_app PRIVATE Threads::Threads)
```

### Boost

```cmake
find_package(Boost 1.80 REQUIRED COMPONENTS filesystem system)

target_link_libraries(my_app
    PRIVATE
        Boost::filesystem
        Boost::system
)
```

### OpenSSL

```cmake
find_package(OpenSSL REQUIRED)

target_link_libraries(my_app
    PRIVATE
        OpenSSL::SSL
        OpenSSL::Crypto
)
```

### SQLite3

```cmake
find_package(SQLite3 REQUIRED)

target_link_libraries(my_app PRIVATE SQLite::SQLite3)
```

### ZLIB

```cmake
find_package(ZLIB REQUIRED)

target_link_libraries(my_app PRIVATE ZLIB::ZLIB)
```

---

## FetchContent (Recommended)

CMake 3.11+ မှာ `FetchContent` သည် external projects များကို download လုပ်ပြီး build system ထဲ ထည့်ပေးသည်။

```cmake
include(FetchContent)

FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 10.2.1
)

FetchContent_MakeAvailable(fmt)

target_link_libraries(my_app PRIVATE fmt::fmt)
```

### FetchContent Options

```cmake
FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0
    GIT_SHALLOW TRUE          ← History မပါ download
    GIT_PROGRESS TRUE         ← Progress bar ပြ
)

# Override options (declare မတိုင်မီ)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)

FetchContent_MakeAvailable(googletest)
```

### FetchContent + find_package Integration

```cmake
# find_package ကို အရင် ကြိုးစား
find_package(fmt QUIET)

if(NOT fmt_FOUND)
    message(STATUS "fmt not found, fetching...")
    include(FetchContent)
    FetchContent_Declare(
        fmt
        GIT_REPOSITORY https://github.com/fmtlib/fmt.git
        GIT_TAG 10.2.1
    )
    FetchContent_MakeAvailable(fmt)
endif()

target_link_libraries(my_app PRIVATE fmt::fmt)
```

---

## CMAKE_PREFIX_PATH

Install လုပ်ထားသော libraries များကို ရှာရန် search path ကို သတ်မှတ်ပေးသည်။

```bash
cmake -B build -DCMAKE_PREFIX_PATH="/opt/mylib;/usr/local/custom"
```

```cmake
# CMakeLists.txt ထဲမှာလည်း သတ်မှတ်နိုင်သည်
list(APPEND CMAKE_PREFIX_PATH "/opt/mylib")
```

---

## CMAKE_MODULE_PATH

Custom `Find<Package>.cmake` modules များကို ရှာရန် —

```cmake
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

find_package(MyCustomLib REQUIRED)
```

```
project/
├── CMakeLists.txt
└── cmake/
    └── FindMyCustomLib.cmake
```

---

## pkg-config Integration

```cmake
find_package(PkgConfig REQUIRED)

pkg_check_modules(LIBFOO REQUIRED libfoo)

target_include_directories(my_app PRIVATE ${LIBFOO_INCLUDE_DIRS})
target_link_libraries(my_app PRIVATE ${LIBFOO_LIBRARIES})
target_compile_options(my_app PRIVATE ${LIBFOO_CFLAGS_OTHER})
```

---

## နောက်တစ်ဆင့်

Dependencies ရှာဖွေခြင်း ပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ **subdirectories** ဖြင့် multi-directory projects များ ဖန်တီးနည်းကို သင်ပါမည်။

→ [03 — Subdirectories](03-subdirectories.md)
