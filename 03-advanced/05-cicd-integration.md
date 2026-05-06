# 05 — CI/CD Integration

> **Level**: 🔴 Advanced

---

## CI/CD ဆိုတာ ဘာလဲ?

CI/CD (Continuous Integration / Continuous Delivery) သည် code changes များကို automatically build, test, deploy လုပ်ပေးသော practice ဖြစ်သည်။

---

## GitHub Actions

### Basic Workflow

```yaml
# .github/workflows/ci.yml
name: CMake CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        build_type: [Debug, Release]

    steps:
      - uses: actions/checkout@v4

      - name: Configure
        run: cmake -B build -DCMAKE_BUILD_TYPE=${{ matrix.build_type }}

      - name: Build
        run: cmake --build build --config ${{ matrix.build_type }}

      - name: Test
        run: ctest --test-dir build --config ${{ matrix.build_type }} --output-on-failure
```

### Multi-Compiler Matrix

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        compiler:
          - { cc: gcc, cxx: g++, version: 12 }
          - { cc: gcc, cxx: g++, version: 13 }
          - { cc: clang, cxx: clang++, version: 16 }
          - { cc: clang, cxx: clang++, version: 17 }

    steps:
      - uses: actions/checkout@v4

      - name: Install compiler
        run: |
          sudo apt-get update
          sudo apt-get install -y ${{ matrix.compiler.cc }}-${{ matrix.compiler.version }}

      - name: Configure
        run: |
          cmake -B build \
            -DCMAKE_C_COMPILER=${{ matrix.compiler.cc }}-${{ matrix.compiler.version }} \
            -DCMAKE_CXX_COMPILER=${{ matrix.compiler.cxx }}-${{ matrix.compiler.version }} \
            -DCMAKE_BUILD_TYPE=Release

      - name: Build
        run: cmake --build build

      - name: Test
        run: ctest --test-dir build --output-on-failure
```

---

## GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - package

.build_template: &build_template
  stage: build
  script:
    - cmake -B build -DCMAKE_BUILD_TYPE=$BUILD_TYPE
    - cmake --build build

build:debug:
  <<: *build_template
  variables:
    BUILD_TYPE: Debug

build:release:
  <<: *build_template
  variables:
    BUILD_TYPE: Release

test:
  stage: test
  script:
    - ctest --test-dir build --output-on-failure

package:
  stage: package
  script:
    - cd build
    - cpack -G TGZ
  artifacts:
    paths:
      - build/*.tar.gz
```

---

## CTest + CDash Integration

```cmake
# CTestConfig.cmake
set(CTEST_PROJECT_NAME "MyProject")
set(CTEST_NIGHTLY_START_TIME "01:00:00 UTC")
set(CTEST_DROP_METHOD "https")
set(CTEST_DROP_SITE "my.cdash.org")
set(CTEST_DROP_LOCATION "/submit.php?project=MyProject")
set(CTEST_DROP_SITE_CDASH TRUE)
```

```cmake
# CTestScript.cmake
ctest_empty_binary_directory(${CTEST_BINARY_DIRECTORY})

ctest_start("Continuous")
ctest_update()
ctest_configure()
ctest_build()
ctest_test()
ctest_submit()
```

---

## Static Analysis in CI

### clang-tidy

```yaml
- name: clang-tidy
  run: |
    cmake -B build -DCMAKE_CXX_CLANG_TIDY="clang-tidy;-checks=*"
    cmake --build build 2>&1 | tee clang-tidy-report.txt
```

### cppcheck

```yaml
- name: cppcheck
  run: |
    cppcheck --enable=all --std=c++17 --error-exitcode=1 src/
```

---

## Sanitizers in CI

```yaml
jobs:
  sanitizers:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        sanitizer: [address, thread, undefined]

    steps:
      - uses: actions/checkout@v4

      - name: Build with sanitizer
        run: |
          cmake -B build \
            -DCMAKE_BUILD_TYPE=Debug \
            -DENABLE_${{ matrix.sanitizer }}=ON
          cmake --build build

      - name: Test
        run: ctest --test-dir build --output-on-failure
```

---

## Code Coverage

```yaml
- name: Coverage
  run: |
    cmake -B build \
      -DCMAKE_BUILD_TYPE=Debug \
      -DENABLE_COVERAGE=ON
    cmake --build build
    ctest --test-dir build

    # Generate report
    gcovr --root . --build-directory build \
      --xml --output coverage.xml

- name: Upload coverage
  uses: codecov/codecov-action@v3
  with:
    file: coverage.xml
```

```cmake
# CMakeLists.txt
option(ENABLE_COVERAGE "Enable coverage" OFF)
if(ENABLE_COVERAGE)
    target_compile_options(my_app PRIVATE --coverage)
    target_link_options(my_app PRIVATE --coverage)
endif()
```

---

## Docker-based CI

```dockerfile
# Dockerfile
FROM ubuntu:22.04

RUN apt-get update && apt-get install -y \
    cmake \
    g++ \
    ninja-build \
    git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /project
COPY . .

RUN cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
RUN cmake --build build
RUN ctest --test-dir build --output-on-failure
```

```yaml
# GitHub Actions with Docker
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ubuntu:22.04

    steps:
      - uses: actions/checkout@v4

      - name: Install deps
        run: |
          apt-get update
          apt-get install -y cmake g++ ninja-build

      - name: Build & Test
        run: |
          cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
          cmake --build build
          ctest --test-dir build --output-on-failure
```

---

## Release Automation

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]

    steps:
      - uses: actions/checkout@v4

      - name: Build
        run: |
          cmake -B build -DCMAKE_BUILD_TYPE=Release
          cmake --build build

      - name: Package
        run: |
          cd build
          cpack -G TGZ

      - name: Upload
        uses: softprops/action-gh-release@v1
        with:
          files: build/*.tar.gz
```

---

## 🎉 Advanced Level ပြီးပါပြီ!

CMake Learning Path တစ်ခုလုံး ပြီးဆုံးပါပြီ! 🎊

### အကျဉ်းချုပ်

| Level | Topics |
|-------|--------|
| 🟢 Beginner | Installation, First Project, Syntax, Commands |
| 🟡 Intermediate | Libraries, Dependencies, Subdirectories, Testing, Packaging |
| 🔴 Advanced | Generator Expressions, Custom Modules, Cross Compilation, Presets, CI/CD |

### နောက်ထပ် သင်ယူရန်

- [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
- [Mastering CMake](https://cmake.org/cmake/help/book/mastering-cmake/)
- [Professional CMake](https://crascit.com/professional-cmake/)
- [CMake Discourse Forum](https://discourse.cmake.org/)

→ [Main README](../README.md)
