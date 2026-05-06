# 03 — Cross Compilation

> **Level**: 🔴 Advanced

---

## Cross Compilation ဆိုတာ ဘာလဲ?

Cross compilation သည် **host platform** တစ်ခုပေါ်မှာ **target platform** အတွက် binary များ build လုပ်ခြင်းဖြစ်သည်။

ဥပမာ: Linux x86_64 ပေါ်မှာ ARM64 အတွက် build လုပ်ခြင်း။

---

## Toolchain File

Cross compilation အတွက် **toolchain file** တစ်ခု လိုအပ်ပါသည်။

### arm64-linux.cmake

```cmake
# cmake/toolchains/arm64-linux.cmake

set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

# Compiler
set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)

# Sysroot (optional)
set(CMAKE_SYSROOT /usr/aarch64-linux-gnu)

# Search paths
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

### အသုံးပြုပုံ

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/arm64-linux.cmake
cmake --build build
```

---

## Toolchain Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `CMAKE_SYSTEM_NAME` | Target OS name (Linux, Windows, Android, iOS) |
| `CMAKE_SYSTEM_PROCESSOR` | Target CPU architecture |
| `CMAKE_C_COMPILER` | C compiler path |
| `CMAKE_CXX_COMPILER` | C++ compiler path |
| `CMAKE_SYSROOT` | Target system root directory |
| `CMAKE_FIND_ROOT_PATH` | Root path for find_* commands |

---

## Find Mode Settings

```cmake
# NEVER — Host programs (compilers, tools) ရှာရန်
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)

# ONLY — Target libraries ရှာရန်
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)

# ONLY — Target headers ရှာရန်
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

# ONLY — Target packages ရှာရန်
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

---

## Android Cross Compilation

### android-arm64.cmake

```cmake
set(CMAKE_SYSTEM_NAME Android)
set(CMAKE_ANDROID_ARCH_ABI arm64-v8a)
set(CMAKE_ANDROID_NDK /opt/android-ndk)
set(CMAKE_ANDROID_API 21)
set(CMAKE_ANDROID_STL_TYPE c++_shared)
```

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
    -DANDROID_ABI=arm64-v8a \
    -DANDROID_PLATFORM=android-21
```

---

## iOS Cross Compilation

```cmake
set(CMAKE_SYSTEM_NAME iOS)
set(CMAKE_OSX_ARCHITECTURES arm64)
set(CMAKE_OSX_DEPLOYMENT_TARGET 14.0)
set(CMAKE_XCODE_ATTRIBUTE_ONLY_ACTIVE_ARCH NO)
```

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=cmake/toolchains/ios.cmake \
    -GXcode
```

---

## Windows (MinGW) Cross Compilation

### mingw-w64.cmake

```cmake
set(CMAKE_SYSTEM_NAME Windows)
set(CMAKE_C_COMPILER x86_64-w64-mingw32-gcc)
set(CMAKE_CXX_COMPILER x86_64-w64-mingw32-g++)
set(CMAKE_RC_COMPILER x86_64-w64-mingw32-windres)
set(CMAKE_FIND_ROOT_PATH /usr/x86_64-w64-mingw32)

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

---

## try_compile() ဖြင့် Cross Compilation Check

```cmake
try_compile(
    RESULT_VAR
    ${CMAKE_BINARY_DIR}/check
    SOURCES ${CMAKE_CURRENT_SOURCE_DIR}/cmake/checks/check_feature.cpp
    CMAKE_FLAGS
        -DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}
    OUTPUT_VARIABLE OUTPUT
)

if(NOT RESULT_VAR)
    message(FATAL_ERROR "Feature check failed: ${OUTPUT}")
endif()
```

---

## Cross Compilation Tips

### Run Programs on Host During Build

```cmake
# Host program (e.g., code generator)
find_program(HOST_PROGRAM NAMES my_generator)

# Run on host, not target
execute_process(
    COMMAND ${HOST_PROGRAM} --generate
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
)
```

### Testing with QEMU

```bash
# ARM64 binary run on x86_64 host
cmake --build build
qemu-aarch64 -L /usr/aarch64-linux-gnu ./build/my_app
```

---

## နောက်တစ်ဆင့်

Cross compilation တတ်ပါပြီ။ နောက်သင်ခန်းစာမှာ **CMake Presets** အကြောင်း သင်ပါမည်။

→ [04 — CMake Presets](04-cmake-presets.md)
