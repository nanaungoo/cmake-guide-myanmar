# 05 — Installing and Packaging

> **Level**: 🟡 Intermediate

---

## install() Command

`install()` သည် build လုပ်ထားသော artifacts များကို system directory ထဲ install လုပ်ပေးသည်။

---

## Targets Install လုပ်ခြင်း

```cmake
install(TARGETS my_app my_lib
    RUNTIME DESTINATION bin          # Executables
    LIBRARY DESTINATION lib          # Shared libraries
    ARCHIVE DESTINATION lib          # Static libraries
    INCLUDES DESTINATION include     # Headers
)
```

### Modern CMake Syntax (3.14+)

```cmake
install(TARGETS my_app
    EXPORT MyProjectTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
```

---

## GNUInstallDirs

Standard install directories များကို သတ်မှတ်ပေးသည် —

```cmake
include(GNUInstallDirs)

install(TARGETS my_app
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}       # bin/
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}       # lib/ or lib64/
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(DIRECTORY include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)
```

| Variable | Default Value |
|----------|---------------|
| `CMAKE_INSTALL_BINDIR` | `bin` |
| `CMAKE_INSTALL_LIBDIR` | `lib` or `lib64` |
| `CMAKE_INSTALL_INCLUDEDIR` | `include` |
| `CMAKE_INSTALL_DATADIR` | `share` |
| `CMAKE_INSTALL_DOCDIR` | `share/doc` |

---

## Headers Install လုပ်ခြင်း

```cmake
# Directory တစ်ခုလုံး
install(DIRECTORY include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    FILES_MATCHING
        PATTERN "*.hpp"
        PATTERN "*.h"
)

# သီးခြားဖိုင်များ
install(FILES
    include/mylib/calculator.hpp
    include/mylib/utils.hpp
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/mylib
)
```

---

## Export နှင့် Config Package

### Export Targets

```cmake
install(TARGETS engine utils
    EXPORT MyProjectTargets
)

install(EXPORT MyProjectTargets
    FILE MyProjectTargets.cmake
    NAMESPACE MyProject::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyProject
)
```

### Package Config File

```cmake
# cmake/MyProjectConfig.cmake.in
@PACKAGE_INIT@

include(CMakeFindDependencyMacro)
find_dependency(Threads)

include("${CMAKE_CURRENT_LIST_DIR}/MyProjectTargets.cmake")

check_required_components(MyProject)
```

```cmake
# CMakeLists.txt
include(CMakePackageConfigHelpers)

configure_package_config_file(
    cmake/MyProjectConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/MyProjectConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/MyProject
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/MyProjectConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/MyProjectConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/MyProjectConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIB_DIR}/cmake/MyProject
)
```

---

## CPack ဖြင့် Packaging

### Basic CPack Configuration

```cmake
set(CPACK_PACKAGE_NAME "MyProject")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "A sample project")
set(CPACK_PACKAGE_VENDOR "My Company")

include(CPack)
```

### Package ဖန်တီးခြင်း

```bash
cmake -B build
cmake --build build
cd build
cpack
```

### Generator-Specific Settings

```cmake
# Debian package
set(CPACK_GENERATOR "DEB")
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "maintainer@example.com")
set(CPACK_DEBIAN_PACKAGE_DEPENDS "libc6 (>= 2.17)")

# RPM package
set(CPACK_GENERATOR "RPM")
set(CPACK_RPM_PACKAGE_LICENSE "MIT")

# Windows installer (NSIS)
set(CPACK_GENERATOR "NSIS")
set(CPACK_NSIS_DISPLAY_NAME "My Project")
set(CPACK_NSIS_INSTALL_ROOT "$PROGRAMFILES64")

# Multiple generators
set(CPACK_GENERATOR "TGZ;ZIP")
```

### Component-Based Packaging

```cmake
install(TARGETS my_app
    RUNTIME DESTINATION bin
    COMPONENT applications
)

install(TARGETS my_lib
    LIBRARY DESTINATION lib
    COMPONENT libraries
)

install(DIRECTORY include/
    DESTINATION include
    COMPONENT headers
)

# CPack components
set(CPACK_COMPONENTS_ALL applications libraries headers)
set(CPACK_COMPONENT_APPLICATIONS_DISPLAY_NAME "Applications")
set(CPACK_COMPONENT_LIBRARIES_DISPLAY_NAME "Libraries")
set(CPACK_COMPONENT_HEADERS_DISPLAY_NAME "Development Headers")
```

---

## cmake --install

```bash
# Default install
cmake --install build

# Custom prefix
cmake --install build --prefix /opt/myproject

# Specific component
cmake --install build --component headers
```

---

## နောက်တစ်ဆင့်

Intermediate level ပြီးပါပြီ! 🎉 နောက် level မှာ advanced topics များ —

- Generator Expressions
- Custom Modules
- Cross-compilation
- CMake Presets
- CI/CD Integration

→ [03-advanced/](../03-advanced/01-generator-expressions.md)
