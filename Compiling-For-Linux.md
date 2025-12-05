# Requirements

- g++ 15+ or Clang 20+
- ninja 1.10+
- [CMake](https://cmake.org) version 3.31 or later. CMake is used for cross-platform build configurations and is supported by the [vcpkg](https://github.com/microsoft/vcpkg) package manager.
- **Optional** [Visual Studio Code](https://code.visualstudio.com/). Druid optionally supports development via ninja build and Visual Studio Code.

# Install Tools and Dependencies

## Install Compilers and Tools

```bash
sudo apt update -y
sudo apt upgrade -y
sudo apt install -y curl tar git zip unzip make autoconf libtool ninja-build cmake
sudo apt install -y clang-20 clang-tidy-20 clang-format-20 llvm-20-tools g++-15
```

## Configure Default Compilers

```bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-15 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-15 10
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-20 200
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-20 200
sudo update-alternatives --install /usr/bin/clang-tidy clang-tidy /usr/bin/clang-tidy-20 200
sudo update-alternatives --install /usr/bin/clang-format clang-format /usr/bin/clang-format-20 200
sudo update-alternatives --install /usr/bin/run-clang-tidy run-clang-tidy /usr/bin/run-clang-tidy-20 200
sudo update-alternatives --install /usr/bin/llvm-profdata llvm-profdata /usr/bin/llvm-profdata-20 200
sudo update-alternatives --install /usr/bin/llvm-cov llvm-cov /usr/bin/llvm-cov-20 200
```

Verify configuration is successful

```bash
g++ --version
```

```bash
clang++ --version
```

## Install Druid Dependencies

```bash
sudo apt install -y libxinerama-dev libxcursor-dev xorg-dev libglu1-mesa-dev pkg-config libgl1-mesa-dev libx11-dev libxrandr-dev
```

# Downloading Druid Source

```bash
git clone https://github.com/druidengine/engine
```

Refer to [Getting the source](https://github.com/druidengine/druid/wiki/Getting-the-Source) for detailed instructions.

From here on an assumption is made that Druid was cloned to `/home/<username>/dev/druid` using [Ubuntu Desktop](https://ubuntu.com/download/desktop) operating system.

# Configuring Druid 

CMake is used to configure the project. This can be done via the Command Line Interface (CLI) or the Graphical User Interface (GUI).

```bash
cmake --preset x64-linux-gcc-debug
```

# Building Druid


```bash
cmake --build --preset x64-linux-gcc-debug
```