# 02 — CMake Installation

> **Level**: 🟢 Beginner

---

## System Requirements

- **OS**: Windows 10+, macOS 12+, Linux (any modern distro)
- **Disk Space**: ~200 MB
- **Compiler**: C/C++ compiler (GCC, Clang, MSVC, သို့မဟုတ် MinGW)

---

## Windows တွင် Install လုပ်နည်း

### Method 1: Official Installer (အကြံပြုထားသည်)

1. [cmake.org/download](https://cmake.org/download/) သို့ သွားပါ
2. Windows x64 Installer (.msi) ကို download လုပ်ပါ
3. Installer ကို run ပြီး **"Add CMake to the system PATH"** option ကို ရွေးပါ

### Method 2: winget

```powershell
winget install Kitware.CMake
```

### Method 3: Chocolatey

```powershell
choco install cmake
```

### Method 4: Visual Studio

Visual Studio 2022 ကို install လုပ်ထားပါက **"Desktop development with C++"** workload ထဲတွင် CMake ပါဝင်ပြီးဖြစ်သည်။

---

## macOS တွင် Install လုပ်နည်း

### Method 1: Homebrew (အကြံပြုထားသည်)

```bash
brew install cmake
```

### Method 2: Official Installer

[cmake.org/download](https://cmake.org/download/) မှ macOS `.dmg` file ကို download လုပ်ပါ။

---

## Linux တွင် Install လုပ်နည်း

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install cmake
```

### Fedora

```bash
sudo dnf install cmake
```

### Arch Linux

```bash
sudo pacman -S cmake
```

### Snap

```bash
sudo snap install cmake --classic
```

### Official Binary (နောက်ဆုံး version လိုချင်ပါက)

```bash
# Binary kit download
wget https://github.com/Kitware/CMake/releases/download/v4.3.2/cmake-4.3.2-linux-x86_64.tar.gz
tar -xzf cmake-4.3.2-linux-x86_64.tar.gz
sudo cp -r cmake-4.3.2-linux-x86_64/bin/* /usr/local/bin/
sudo cp -r cmake-4.3.2-linux-x86_64/share/* /usr/local/share/
```

---

## Installation စစ်ဆေးနည်း

Terminal သို့မဟုတ် Command Prompt ကို ဖွင့်ပြီး —

```bash
cmake --version
```

Output ကို ဒီလို မြင်ရပါမည် —

```
cmake version 4.3.2
CMake suite maintained and supported by Kitware (kitware.com/cmake).
```

---

## C/C++ Compiler Install လုပ်နည်း

CMake ကို အသုံးပြုရန် C/C++ compiler လိုအပ်ပါသည်။

### Windows

- **MSVC**: Visual Studio 2022 ကို install လုပ်ပါ (Community Edition အခမဲ့)
- **MinGW-w64**: `winget install mingw` ဖြင့် install လုပ်နိုင်ပါသည်

### macOS

```bash
xcode-select --install
```

### Linux (Ubuntu/Debian)

```bash
sudo apt install build-essential
```

### Linux (Fedora)

```bash
sudo dnf groupinstall "Development Tools"
```

---

## Installation စစ်ဆေးခြင်း

Compiler ရှိ/မရှိ စစ်ဆေးရန် —

```bash
# GCC
gcc --version

# Clang
clang --version

# MSVC (Windows Developer Command Prompt)
cl
```

---

## နောက်တစ်ဆင့်

CMake install လုပ်ပြီးပါပြီ။ နောက်သင်ခန်းစာမှာ **first CMake project** ကို ဖန်တီးပါမည်။

→ [03 — First Project](03-first-project.md)
