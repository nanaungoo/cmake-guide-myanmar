# 03 — First CMake Project

> **Level**: 🟢 Beginner

---

## Project Structure

CMake project တစ်ခု၏ အခြေခံ structure မှာ ဒီလိုဖြစ်ပါသည် —

```
my-project/
├── CMakeLists.txt      ← CMake configuration file
└── main.cpp            ← Source code
```

---

## Step 1: Source Code ဖန်တီးခြင်း

`main.cpp` ဖိုင်ကို ဖန်တီးပါ —

```cpp
// main.cpp
#include <iostream>

int main() {
    std::cout << "Hello, CMake!" << std::endl;
    return 0;
}
```

---

## Step 2: CMakeLists.txt ဖန်တီးခြင်း

`CMakeLists.txt` ဖိုင်ကို ဖန်တီးပါ —

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20)

project(HelloWorld
    VERSION 1.0.0
    LANGUAGES CXX
)

add_executable(hello main.cpp)
```

### ရှင်းလင်းချက်

| Command | ရှင်းလင်းချက် |
|---------|-------------|
| `cmake_minimum_required(VERSION 3.20)` | CMake minimum version ကို သတ်မှတ်ပေးသည်။ Version policy ကို activate လုပ်သည်။ |
| `project(HelloWorld ...)` | Project ကို define လုပ်သည်။ Name, version, language များ သတ်မှတ်နိုင်သည်။ |
| `add_executable(hello main.cpp)` | `hello` ဟု အမည်ရသော executable ကို `main.cpp` မှ build လုပ်ရန် သတ်မှတ်သည်။ |

---

## Step 3: Build လုပ်ခြင်း

### Configure Step

Terminal ကို ဖွင့်ပြီး project directory ထဲသို့ သွားပါ —

```bash
cd my-project
cmake -B build
```

`-B build` သည် build directory ကို `build` ဟု သတ်မှတ်ပေးသည်။ CMake သည် `build/` directory ထဲတွင် build files များကို generate လုပ်ပေးမည်။

### Build Step

```bash
cmake --build build
```

ဒါမှမဟုတ် build directory ထဲသို့ ဝင်ပြီး —

```bash
cd build
cmake --build .
```

### Run

```bash
# Linux / macOS
./build/hello

# Windows
.\build\Debug\hello.exe
```

Output:
```
Hello, CMake!
```

---

## Build Directory Strategy

### Out-of-Source Build (အကြံပြုထားသည်)

```
my-project/
├── CMakeLists.txt
├── main.cpp
└── build/              ← သီးခြား build directory
    ├── CMakeCache.txt
    ├── CMakeFiles/
    └── hello
```

Source code နှင့် build artifacts များကို သီးခြားထားခြင်းသည် CMake best practice ဖြစ်သည်။

### In-Source Build (ရှောင်ရန်)

Source directory ထဲတွင် build လုပ်ခြင်းကို ရှောင်ပါ —

```cmake
# CMakeLists.txt ထဲမှာ ကာကွယ်နိုင်သည်
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
    message(FATAL_ERROR "In-source builds are not allowed!")
endif()
```

---

## cmake-gui ဖြင့် Configure လုပ်ခြင်း

GUI ဖြင့် လုပ်ဆောင်လိုပါက —

1. `cmake-gui` ကို ဖွင့်ပါ
2. **Source Directory** တွင် project path ကို ထည့်ပါ
3. **Build Directory** ကို ရွေးပါ (ဥပမာ: `build`)
4. **Configure** ကို နှိပ်ပြီး generator ကို ရွေးပါ
5. **Generate** ကို နှိပ်ပါ

---

## နောက်တစ်ဆင့်

First project ကို build လုပ်ပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ CMake **syntax** ကို အသေးစိတ် သင်ယူပါမည်။

→ [04 — CMake Syntax](04-cmake-syntax.md)
