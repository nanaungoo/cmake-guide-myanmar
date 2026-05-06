# 04 — CMake Presets

> **Level**: 🔴 Advanced

---

## CMake Presets ဆိုတာ ဘာလဲ?

CMake Presets (3.19+) သည် configure, build, test, package settings များကို **JSON file** ထဲမှာ define လုပ်ပြီး team-wide shared လုပ်နိုင်သည်။

---

## CMakePresets.json

```json
{
    "version": 6,
    "cmakeMinimumRequired": {
        "major": 3,
        "minor": 21,
        "patch": 0
    },
    "configurePresets": [
        {
            "name": "default",
            "displayName": "Default",
            "description": "Default build configuration",
            "binaryDir": "${sourceDir}/build/${presetName}",
            "generator": "Ninja",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release",
                "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
            }
        },
        {
            "name": "debug",
            "displayName": "Debug",
            "inherits": "default",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug",
                "ENABLE_SANITIZERS": "ON"
            }
        },
        {
            "name": "release",
            "displayName": "Release",
            "inherits": "default",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release",
                "CMAKE_INTERPROCEDURAL_OPTIMIZATION": "ON"
            }
        }
    ]
}
```

---

## အသုံးပြုပုံ

```bash
# Configure
cmake --preset default
cmake --preset debug
cmake --preset release

# Build
cmake --build --preset default

# Test
ctest --preset default
```

---

## Preset Inheritance

```json
{
    "configurePresets": [
        {
            "name": "base",
            "hidden": true,
            "binaryDir": "${sourceDir}/build/${presetName}",
            "cacheVariables": {
                "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
            }
        },
        {
            "name": "gcc-debug",
            "inherits": "base",
            "displayName": "GCC Debug",
            "cacheVariables": {
                "CMAKE_C_COMPILER": "gcc",
                "CMAKE_CXX_COMPILER": "g++",
                "CMAKE_BUILD_TYPE": "Debug"
            }
        },
        {
            "name": "clang-release",
            "inherits": "base",
            "displayName": "Clang Release",
            "cacheVariables": {
                "CMAKE_C_COMPILER": "clang",
                "CMAKE_CXX_COMPILER": "clang++",
                "CMAKE_BUILD_TYPE": "Release"
            }
        }
    ]
}
```

---

## Build Presets

```json
{
    "buildPresets": [
        {
            "name": "default",
            "configurePreset": "default",
            "jobs": 4
        },
        {
            "name": "verbose",
            "configurePreset": "default",
            "verbose": true,
            "jobs": 1
        }
    ]
}
```

```bash
cmake --build --preset default
cmake --build --preset verbose
```

---

## Test Presets

```json
{
    "testPresets": [
        {
            "name": "default",
            "configurePreset": "default",
            "output": {
                "outputOnFailure": true,
                "verbosity": "verbose"
            },
            "execution": {
                "noTestsAction": "error",
                "stopOnFailure": false
            }
        },
        {
            "name": "quick",
            "configurePreset": "default",
            "filter": {
                "include": {
                    "label": "quick"
                }
            }
        }
    ]
}
```

---

## Package Presets

```json
{
    "packagePresets": [
        {
            "name": "default",
            "configurePreset": "default",
            "generators": ["TGZ", "ZIP"],
            "variables": {
                "CPACK_PACKAGE_FILE_NAME": "MyProject-${version}"
            }
        }
    ]
}
```

```bash
cpack --preset default
```

---

## Workflow Presets

```json
{
    "workflowPresets": [
        {
            "name": "full",
            "steps": [
                { "type": "configure", "name": "default" },
                { "type": "build", "name": "default" },
                { "type": "test", "name": "default" },
                { "type": "package", "name": "default" }
            ]
        }
    ]
}
```

```bash
cmake --workflow --preset full
```

---

## CMakeUserPresets.json

Team-shared presets → `CMakePresets.json` (git ထဲထည့်)
Developer-specific presets → `CMakeUserPresets.json` (gitignore)

```json
{
    "version": 6,
    "configurePresets": [
        {
            "name": "local-clang",
            "inherits": "default",
            "cacheVariables": {
                "CMAKE_C_COMPILER": "/usr/local/bin/clang",
                "CMAKE_CXX_COMPILER": "/usr/local/bin/clang++"
            }
        }
    ]
}
```

```
# .gitignore
CMakeUserPresets.json
```

---

## Environment Variables

```json
{
    "configurePresets": [
        {
            "name": "custom-env",
            "environment": {
                "CC": "clang",
                "CXX": "clang++",
                "CFLAGS": "-Wall",
                "CXXFLAGS": "-Wall -std=c++17"
            }
        }
    ]
}
```

---

## Condition-based Presets

```json
{
    "configurePresets": [
        {
            "name": "windows-msvc",
            "condition": {
                "type": "equals",
                "lhs": "${hostSystemName}",
                "rhs": "Windows"
            },
            "generator": "Visual Studio 17 2022",
            "cacheVariables": {
                "CMAKE_TOOLCHAIN_FILE": ""
            }
        },
        {
            "name": "linux-gcc",
            "condition": {
                "type": "equals",
                "lhs": "${hostSystemName}",
                "rhs": "Linux"
            },
            "generator": "Ninja",
            "cacheVariables": {
                "CMAKE_C_COMPILER": "gcc"
            }
        }
    ]
}
```

---

## နောက်တစ်ဆင့်

Presets တတ်ပါပြီ။ နောက်သင်ခန်းစာမှာ **CI/CD integration** အကြောင်း သင်ပါမည်။

→ [05 — CI/CD Integration](05-cicd-integration.md)
