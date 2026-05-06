# 01 — CMake ဆိုတာ ဘာလဲ? (What is CMake?)

> **Level**: 🟢 Beginner

---

## CMake ဆိုတာ ဘာလဲ?

CMake (Cross-platform Make) သည် **build system generator** တစ်ခုဖြစ်ပါသည်။ CMake ကိုယ်တိုင်က build tool မဟုတ်ပါ — CMake သည် သင့် platform နှင့် ကိုက်ညီသော **native build system** ကို generate လုပ်ပေးပါသည်။

### CMake ရဲ့ အဓိက အချက်များ

| အချက် | ရှင်းလင်းချက် |
|-------|-------------|
| **Cross-platform** | Windows, Linux, macOS အပါအဝင် platforms အမျိုးမျိုးတွင် အလုပ်လုပ်သည် |
| **Generator** | Makefile, Ninja, Visual Studio, Xcode project files များကို generate လုပ်ပေးသည် |
| **Language Support** | C, C++, Fortran, CUDA, ASM, Swift, Python အစရှိသဖြင့် |
| **Open Source** | BSD License ဖြင့် အခမဲ့ အသုံးပြုနိုင်သည် |

---

## CMake ရဲ့ သမိုင်းအကျဉ်း

- **2000** — Kitware, Inc. မှ Bill Hoffman ဖန်တီးခဲ့သည်
- **ဒီနေ့** — CMake သည် C/C++ ecosystem ရှိ build system အများစု၏ de facto standard ဖြစ်လာသည်
- **Version 4.x** — Modern CMake practices များဖြင့် target-based approach ကို အဓိက အသုံးပြုသည်

---

## CMake ရဲ့ Component များ

```
┌─────────────────────────────────────────────┐
│                 CMake                        │
├─────────────┬───────────────┬───────────────┤
│  cmake(1)   │   ctest(1)    │   cpack(1)    │
│  Build      │   Testing     │   Packaging   │
│  System     │   Driver      │   Tool        │
│  Generator  │               │               │
└─────────────┴───────────────┴───────────────┘
```

### cmake(1) — Build System Generator

`cmake` executable သည် `CMakeLists.txt` ဖိုင်ကို ဖတ်ပြီး platform-specific build files များကို generate လုပ်ပေးသည်။

### ctest(1) — Testing Driver

CTest သည် `CMakeLists.txt` ထဲမှာ define လုပ်ထားသော test cases များကို run ပြီး results များကို report လုပ်ပေးသည်။

### cpack(1) — Packaging Tool

CPack သည် build လုပ်ထားသော project ကို installer (`.exe`, `.deb`, `.rpm`, `.dmg` အစရှိသဖြင့်) အဖြစ် package လုပ်ပေးသည်။

---

## CMake vs အခြား Build Systems

| Feature | CMake | Make | Meson | Autotools |
|---------|-------|------|-------|-----------|
| Cross-platform | ✅ | ❌ (Unix) | ✅ | ❌ (Unix) |
| IDE Support | ✅ | ❌ | Partial | ❌ |
| Dependency Management | ✅ | ❌ | ✅ | Partial |
| Learning Curve | Medium | Low | Low | High |
| Community Size | Very Large | Large | Growing | Large |

---

## နောက်တစ်ဆင့်

နောက်သင်ခန်းစာမှာ CMake ကို သင့် system ပေါ်မှာ **install** လုပ်ပုံကို သင်ယူပါမည်။

→ [02 — Installation](02-installation.md)
