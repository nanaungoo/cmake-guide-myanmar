# 01 — Generator Expressions

> **Level**: 🔴 Advanced

---

## Generator Expressions ဆိုတာ ဘာလဲ?

Generator expressions (genex) သည် **build time** မှာ evaluate ဖြစ်သော expressions များဖြစ်သည်။ Configure time မဟုတ်ပါ — build system generate လုပ်တဲ့အခါမှ တန်ဖိုး သတ်မှတ်ပေးသည်။

---

## Syntax

```
$<KEYWORD>
$<KEYWORD:value>
$<KEYWORD:truth-value:false-value>
$<IF:condition,true-value,false-value>
```

---

## Conditional Expressions

### Build Type

```cmake
target_compile_options(my_app PRIVATE
    $<$<CONFIG:Debug>:-g -O0>
    $<$<CONFIG:Release>:-O3 -DNDEBUG>
)
```

### Compiler ID

```cmake
target_compile_options(my_app PRIVATE
    $<$<CXX_COMPILER_ID:MSVC>:/W4 /WX>
    $<$<CXX_COMPILER_ID:GNU>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:Clang>:-Wall -Wextra>
)
```

### Platform

```cmake
target_compile_definitions(my_app PRIVATE
    $<$<PLATFORM_ID:Windows>:PLATFORM_WINDOWS>
    $<$<PLATFORM_ID:Linux>:PLATFORM_LINUX>
    $<$<PLATFORM_ID:Darwin>:PLATFORM_MACOS>
)
```

### Boolean Operators

```cmake
# AND
$<AND:condition1,condition2>

# OR
$<OR:condition1,condition2>

# NOT
$<NOT:condition>
```

---

## String Expressions

```cmake
# 1 if condition is true, 0 otherwise
$<BOOL:${MY_VAR}>

# String comparison
$<STREQUAL:a,b>

# Lowercase/uppercase
$<LOWER_CASE:string>
$<UPPER_CASE:string>
```

---

## Target Expressions

```cmake
# Target file path
$<TARGET_FILE:my_app>

# Target directory
$<TARGET_FILE_DIR:my_app>

# Target name
$<TARGET_NAME:my_app>

# Link libraries of a target
$<TARGET_PROPERTY:LINK_LIBRARIES>

# Include directories
$<TARGET_PROPERTY:my_app,INCLUDE_DIRECTORIES>
```

---

## အသုံးများသော Patterns

### Build Interface vs Install Interface

```cmake
target_include_directories(mylib PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)
```

### Multi-Config Generator Support

```cmake
# Debug အတွက် output directory
set_target_properties(my_app PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY_DEBUG ${CMAKE_BINARY_DIR}/debug
    RUNTIME_OUTPUT_DIRECTORY_RELEASE ${CMAKE_BINARY_DIR}/release
)

# သို့မဟုတ် genex ဖြင့်
set_target_properties(my_app PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/$<CONFIG>
)
```

### Conditional Link

```cmake
target_link_libraries(my_app PRIVATE
    $<$<PLATFORM_ID:Windows>:ws2_32>
    $<$<PLATFORM_ID:Linux>:pthread>
)
```

### Compile Definitions with Build Type

```cmake
target_compile_definitions(my_app PRIVATE
    BUILD_TYPE="$<CONFIG>"
    IS_DEBUG=$<IF:$<CONFIG:Debug>,1,0>
)
```

---

## Advanced Examples

### Conditional File Compilation

```cmake
target_sources(my_app PRIVATE
    main.cpp
    $<$<PLATFORM_ID:Windows>:win_main.cpp>
    $<$<PLATFORM_ID:Linux>:linux_main.cpp>
)
```

### RPATH Settings

```cmake
set_target_properties(my_app PROPERTIES
    INSTALL_RPATH "$ORIGIN/../lib"
    BUILD_RPATH "$<TARGET_FILE_DIR:mylib>"
)
```

### Version-dependent Features

```cmake
target_compile_features(my_app PRIVATE
    $<$<VERSION_GREATER_EQUAL:${CMAKE_VERSION},3.20>:cxx_std_20>
    $<$<VERSION_LESS:${CMAKE_VERSION},3.20>:cxx_std_17>
)
```

---

## genex ကို ဘယ်အခါ သုံးသင့်လဲ?

| Situation | genex သုံးပါ | သာမနာ set() သုံးပါ |
|-----------|-------------|-------------------|
| Build type အလိုက် options | ✅ | ❌ |
| Compiler-specific flags | ✅ | ❌ |
| Build vs Install paths | ✅ | ❌ |
| Platform-specific settings | ✅ | ⚠️ if() သုံးနိုင် |
| Static values | ❌ | ✅ |

---

## နောက်တစ်ဆင့်

Generator expressions တတ်ပါပြီ။ နောက်သင်ခန်းစာမှာ **custom CMake modules** ဖန်တီးနည်းကို သင်ပါမည်။

→ [02 — Custom Modules](02-custom-modules.md)
