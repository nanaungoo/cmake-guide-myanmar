# 04 — CMake Syntax

> **Level**: 🟢 Beginner

---

## CMake Language အကြောင်း

CMake သည် **own scripting language** တစ်ခု ရှိပါသည်။ CMakeLists.txt ဖိုင်များထဲတွင် ဒီ language ကို အသုံးပြုသည်။

---

## Basic Syntax

### Command Invocation

```cmake
command_name(arg1 arg2 arg3)
```

- Command များသည် **case-insensitive** ဖြစ်သည် (သို့သော် lowercase convention ကို အသုံးပြုပါ)
- Arguments များကို space ဖြင့် ခွဲပါ
- Parentheses `()` ဖြင့် ပတ်ပါ

### Comments

```cmake
# ဒါက single-line comment ဖြစ်ပါသည်

#[[ ဒါက bracket comment ဖြစ်ပါသည်
   multiple lines ရေးနိုင်ပါသည်
]]
```

---

## Variables

### Variable သတ်မှတ်ခြင်း

```cmake
set(MY_VARIABLE "Hello")
set(MY_NUMBER 42)
set(MY_LIST item1 item2 item3)
```

### Variable အသုံးပြုခြင်း

```cmake
message(STATUS "Value: ${MY_VARIABLE}")
message(STATUS "Number: ${MY_NUMBER}")
```

`${}` syntax ဖြင့် variable ကို dereference လုပ်ပါသည်။

### Variable Types

| Type | ဥပမာ | ရှင်းလင်းချက် |
|------|-------|-------------|
| **String** | `"Hello World"` | စာသား |
| **Number** | `42`, `3.14` | ကိန်းဂဏန်း |
| **Boolean** | `ON`, `OFF`, `TRUE`, `FALSE`, `YES`, `NO`, `1`, `0` | True/False |
| **List** | `a;b;c` သို့မဟုတ် `a b c` | စာရင်း |
| **Path** | `/usr/local/bin` | လမ်းကြောင်း |

### Cache Variable

```cmake
set(MY_CACHE_VAR "default" CACHE STRING "Description for the user")
```

Cache variable များသည် `CMakeCache.txt` ထဲတွင် သိမ်းဆည်းပြီး configure ပြန်လုပ်သောအခါ ပြောင်းလဲနိုင်သည်။

---

## Lists

```cmake
# Method 1: set()
set(MY_LIST apple banana cherry)

# Method 2: semicolon-separated
set(MY_LIST "apple;banana;cherry")

# List ထဲ item ထည့်ခြင်း
list(APPEND MY_LIST date)

# List length
list(LENGTH MY_LIST len)

# List ထဲက item ရှာခြင်း
list(FIND MY_LIST banana idx)
```

---

## Control Flow

### if/elseif/else

```cmake
if(MY_VARIABLE STREQUAL "Hello")
    message(STATUS "Variable is Hello")
elseif(MY_NUMBER GREATER 10)
    message(STATUS "Number is greater than 10")
else()
    message(STATUS "Something else")
endif()
```

### Comparison Operators

| Operator | ရှင်းလင်းချက် |
|----------|-------------|
| `STREQUAL` | String တူ/မတူ |
| `EQUAL` | Number တူ/မတူ |
| `LESS` / `GREATER` | နှိုင်းယှဉ်ခြင်း |
| `AND` / `OR` / `NOT` | Logical |
| `EXISTS` | File/directory ရှိ/မရှိ |
| `IS_DIRECTORY` | Directory ဟုတ်/မဟုတ် |

### foreach

```cmake
# Range
foreach(i RANGE 1 5)
    message(STATUS "Number: ${i}")
endforeach()

# List
foreach(item IN LISTS MY_LIST)
    message(STATUS "Item: ${item}")
endforeach()
```

### while

```cmake
set(counter 0)
while(counter LESS 5)
    math(EXPR counter "${counter} + 1")
    message(STATUS "Counter: ${counter}")
endwhile()
```

---

## Functions

```cmake
function(greet name)
    message(STATUS "Hello, ${name}!")
endfunction()

greet("CMake User")
```

### Function with Return Value

```cmake
function(add_numbers a b result)
    math(EXPR sum "${a} + ${b}")
    set(${result} ${sum} PARENT_SCOPE)
endfunction()

add_numbers(3 5 answer)
message(STATUS "Sum: ${answer}")  # Sum: 8
```

### Keyword Arguments

```cmake
function(my_function)
    # ARGN — unnamed arguments
    # ARGV — all arguments
    # ARGC — argument count
    foreach(arg IN LISTS ARGN)
        message(STATUS "Arg: ${arg}")
    endforeach()
endfunction()

my_function(one two three)
```

---

## Macros

```cmake
macro(print_info msg)
    message(STATUS "Info: ${msg}")
endmacro()

print_info("This is a macro")
```

### Function vs Macro

| Feature | function | macro |
|---------|----------|-------|
| Variable scope | Local (child scope) | Parent scope |
| `PARENT_SCOPE` | Required to modify parent | Not needed |
| `ARGV`, `ARGN` | ✅ | ✅ |
| အသုံးပြုပုံ | အများစု function ကို သုံးပါ | Simple text substitution |

---

## String Operations

```cmake
set(MY_STR "Hello, World!")

# Length
string(LENGTH "${MY_STR}" len)

# Substring
string(SUBSTRING "${MY_STR}" 0 5 sub)

# Replace
string(REPLACE "World" "CMake" result "${MY_STR}")

# Upper/Lower
string(TOUPPER "${MY_STR}" upper)
string(TOLOWER "${MY_STR}" lower)

# Regex match
string(REGEX MATCH "[A-Za-z]+" match "${MY_STR}")
```

---

## Math

```cmake
math(EXPR result "2 + 3 * 4")
message(STATUS "Result: ${result}")  # Result: 14

math(EXPR result "(2 + 3) * 4")
message(STATUS "Result: ${result}")  # Result: 20
```

---

## နောက်တစ်ဆင့်

CMake syntax အခြေခံများကို သင်ယူပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ **basic commands** များကို အသေးစိတ် ကြည့်ပါမည်။

→ [05 — Basic Commands](05-basic-commands.md)
