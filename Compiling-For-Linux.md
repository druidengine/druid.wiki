# Requirements

- g++ 15+ or Clang 20+
- ninja 1.10+
- [CMake](https://cmake.org) version 3.31 or later. CMake is used for cross-platform build configurations and is supported by the [vcpkg](https://github.com/microsoft/vcpkg) package manager.
- **Optional** [Visual Studio Code](https://code.visualstudio.com/). Druid optionally supports development via ninja build and Visual Studio Code.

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