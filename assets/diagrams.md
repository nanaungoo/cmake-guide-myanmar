# Diagrams & Visual References

---

## CMake Build Flow

```
┌──────────────────┐
│  CMakeLists.txt   │
│  (Source Code)    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   cmake -B build  │ ← Configure Step
│   (Configure)     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Build System    │
│   Files Generated │
│   (Makefile/Ninja)│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ cmake --build     │ ← Build Step
│ (Compile & Link)  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Executable /    │
│   Library         │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   ctest           │ ← Test Step
│   (Run Tests)     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   cpack           │ ← Package Step
│   (Create Package)│
└──────────────────┘
```

---

## Target Dependency Graph

```
┌─────────────┐
│   my_app    │ ← Executable
└──────┬──────┘
       │ depends on
       ▼
┌─────────────┐     ┌─────────────┐
│   engine    │────▶│    utils    │ ← Libraries
└─────────────┘     └─────────────┘
       │                   │
       │ depends on        │ depends on
       ▼                   ▼
┌─────────────┐     ┌─────────────┐
│  pthread    │     │    Boost    │ ← External
└─────────────┘     └─────────────┘
```

---

## Visibility Keywords Diagram

```
                    ┌──────────────────────────┐
                    │       Library Target      │
                    │                          │
                    │  PUBLIC:  include dirs    │──┐
                    │  PRIVATE: source files    │  │
                    │  INTERFACE: headers only  │  │
                    └──────────────────────────┘  │
                              │                    │
                    ┌─────────▼────────────────┐  │
                    │     App Target           │◀─┘
                    │  Can use PUBLIC items     │
                    │  Cannot use PRIVATE items │
                    └──────────────────────────┘
```

---

## CMake Presets Hierarchy

```
CMakePresets.json (Team-shared)
├── Configure Presets
│   ├── base (hidden)
│   ├── debug (inherits base)
│   ├── release (inherits base)
│   └── cross-arm64 (inherits base)
├── Build Presets
│   ├── debug (configures debug)
│   └── release (configures release)
└── Test Presets
    ├── default
    └── quick (filtered)

CMakeUserPresets.json (Developer-specific, gitignored)
└── local-clang
```
