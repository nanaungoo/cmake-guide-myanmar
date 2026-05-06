# 04 — Testing with CTest

> **Level**: 🟡 Intermediate

---

## CTest ဆိုတာ ဘာလဲ?

CTest (CMake Test) သည် CMake ရဲ့ testing framework ဖြစ်ပါသည်။ Tests များကို define လုပ်ပြီး run ပေးသည်။

---

## Basic Test

```cmake
enable_testing()

add_executable(test_math test_math.cpp)
target_link_libraries(test_math PRIVATE mylib)

add_test(NAME test_math COMMAND test_math)
```

### Test Run ခြင်း

```bash
cmake -B build
cmake --build build
cd build
ctest
```

Output:
```
Test project /path/to/build
    Start 1: test_math
1/1 Test #1: test_math ................   Passed    0.01 sec

100% tests passed, 0 tests failed out of 1
```

---

## Google Test Integration

Google Test (gtest) သည် C++ testing framework အများဆုံး အသုံးပြုသော library ဖြစ်သည်။

### FetchContent ဖြင့် ယူခြင်း

```cmake
include(FetchContent)

FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0
)

# Windows အတွက်
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)

FetchContent_MakeAvailable(googletest)
```

### Test ဖန်တီးခြင်း

```cmake
enable_testing()

add_executable(test_calculator
    test_calculator.cpp
    test_utils.cpp
)

target_link_libraries(test_calculator
    PRIVATE
        MyProject::Calculator
        GTest::gtest_main
)

include(GoogleTest)
gtest_discover_tests(test_calculator)
```

### test_calculator.cpp

```cpp
#include <gtest/gtest.h>
#include <mylib/calculator.hpp>

TEST(CalculatorTest, Addition) {
    EXPECT_EQ(calculator::add(2, 3), 5);
}

TEST(CalculatorTest, Division) {
    EXPECT_DOUBLE_EQ(calculator::divide(10.0, 3.0), 3.3333333333333335);
}

TEST(CalculatorTest, DivisionByZero) {
    EXPECT_THROW(calculator::divide(1, 0), std::invalid_argument);
}
```

---

## Test Properties

```cmake
add_test(NAME test_integration COMMAND test_app --config ${CMAKE_CURRENT_SOURCE_DIR}/test.conf)

# Test properties
set_tests_properties(test_integration PROPERTIES
    TIMEOUT 30                          # 30 seconds timeout
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
    LABELS "integration;slow"
    ENVIRONMENT "TEST_DATA_DIR=${CMAKE_CURRENT_SOURCE_DIR}/data"
)
```

---

## Test Labels ဖြင့် Filter လုပ်ခြင်း

```bash
# Label ဖြင့် run
ctest -L integration

# Label ဖြင့် exclude
ctest -LE slow

# Regex ဖြင့်
ctest -R "test_math.*"
```

---

## CTest Script

CTest script ဖြင့် build + test + submit ကို automate လုပ်နိုင်သည်။

```cmake
# CTestConfig.cmake
set(CTEST_PROJECT_NAME "MyProject")
set(CTEST_NIGHTLY_START_TIME "00:00:00 UTC")
set(CTEST_DROP_METHOD "https")
set(CTEST_DROP_SITE "my.cdash.org")
set(CTEST_DROP_LOCATION "/submit.php?project=MyProject")
set(CTEST_DROP_SITE_CDASH TRUE)
```

---

## Fixture Tests

Tests များကြား dependency သတ်မှတ်ခြင်း —

```cmake
add_test(NAME setup_test COMMAND setup_helper)
add_test(NAME run_test COMMAND main_test)
add_test(NAME cleanup_test COMMAND cleanup_helper)

set_tests_properties(run_test PROPERTIES
    FIXTURES_SETUP setup_fixture
)

set_tests_properties(run_test PROPERTIES
    FIXTURES_REQUIRED setup_fixture
)

set_tests_properties(cleanup_test PROPERTIES
    FIXTURES_CLEANUP setup_fixture
)
```

---

## Test Output

```bash
# Verbose output
ctest --output-on-failure

# Parallel tests
ctest -j4

# Test with specific build config (multi-config generators)
ctest -C Debug

# Show test details
ctest --verbose
```

---

## CMakePresets + CTest

```json
{
    "version": 6,
    "configurePresets": [
        {
            "name": "default",
            "binaryDir": "${sourceDir}/build",
            "cacheVariables": {
                "BUILD_TESTING": "ON"
            }
        }
    ],
    "testPresets": [
        {
            "name": "default",
            "configurePreset": "default",
            "output": {
                "outputOnFailure": true,
                "verbosity": "verbose"
            }
        }
    ]
}
```

```bash
cmake --preset default
ctest --preset default
```

---

## နောက်တစ်ဆင့်

Testing ပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ **install** နှင့် **packaging** လုပ်နည်းကို သင်ပါမည်။

→ [05 — Installing and Packaging](05-installing-and-packaging.md)
