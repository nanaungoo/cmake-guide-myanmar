# CMake Learning Path — Beginner to Advanced

> **ဘာသာစကား**: မြန်မာ (Myanmar) | Technical terms များကို English အတိုင်း ထားရှိပါသည်။
>
> **CMake Version**: 4.3.x (Latest Stable)
>
> **Reference**: [cmake.org/documentation](https://cmake.org/documentation/)

---

## 📚 သင်ခန်းစာ အစီအစဉ် (Learning Path Overview)

CMake သည် source code များကို build လုပ်ရန် cross-platform build system generator တစ်ခုဖြစ်သည်။ C, C++ အပြင် အခြားသော programming languages များအတွက်လည်း အသုံးပြုနိုင်ပါသည်။

ဒီ Learning Path မှာ —

| Level | ရှင်းလင်းချက် | Directory |
|-------|---------------|-----------|
| 🟢 **Beginner** | CMake အခြေခံ, installation, first project | `01-beginner/` |
| 🟡 **Intermediate** | Libraries, dependencies, testing, packaging | `02-intermediate/` |
| 🔴 **Advanced** | Custom modules, cross-compilation, CI/CD, generator expressions | `03-advanced/` |

---

## 🗂️ ဖိုင် အစီအစဉ် (Repository Structure)

```
cmake-learning-path/
├── README.md                  ← ဒီဖိုင် (Main Index)
├── 01-beginner/
│   ├── 01-what-is-cmake.md
│   ├── 02-installation.md
│   ├── 03-first-project.md
│   ├── 04-cmake-syntax.md
│   └── 05-basic-commands.md
├── 02-intermediate/
│   ├── 01-libraries-and-targets.md
│   ├── 02-find-package.md
│   ├── 03-subdirectories.md
│   ├── 04-testing-with-ctest.md
│   └── 05-installing-and-packaging.md
├── 03-advanced/
│   ├── 01-generator-expressions.md
│   ├── 02-custom-modules.md
│   ├── 03-cross-compilation.md
│   ├── 04-cmake-presets.md
│   └── 05-cicd-integration.md
└── assets/
    └── diagrams.md
```

---

## 🚀 စတင်ရန် (Getting Started)

1. Level အလိုက် folder များကို အစဉ်လိုက် ဖတ်ပါ
2. တစ်ခုချင်းစီရှိ code examples များကို ကိုယ်တိုင် run ကြည့်ပါ
3. [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) ကို reference အဖြစ် အသုံးပြုပါ
4. [CMake Discourse Forum](https://discourse.cmake.org/) မှာ မေးခွန်းများ မေးနိုင်ပါသည်

---

## 📖 အကိုးအကား (References)

- [CMake Official Documentation](https://cmake.org/cmake/help/latest/)
- [CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
- [Mastering CMake (Open Source)](https://cmake.org/cmake/help/book/mastering-cmake/)
- [Professional CMake: A Practical Guide](https://crascit.com/professional-cmake/)
- [CMake Community Wiki](https://gitlab.kitware.com/cmake/community/-/wikis/home)
- [CMake Discourse Forum](https://discourse.cmake.org/)

---

*Last updated: 2026-05-07 | Based on CMake 4.3.2*
