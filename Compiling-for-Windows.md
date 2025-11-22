# Requirements

- [Visual Studio](https://visualstudio.microsoft.com/) version 2022 or later.
- [CMake](https://cmake.org) version 3.31 or later. CMake is used for cross-platform build configurations and is supported by the [vcpkg](https://github.com/microsoft/vcpkg) package manager.
- **Optional** [Visual Studio Code](https://code.visualstudio.com/). Druid optionally supports development via ninja build and Visual Studio Code.
- **Optional** [Ninja](https://ninja-build.org/) version 1.10 or later. Druid support ninja build configurations on windows for integration with Visual Studio Code development.

# Downloading Druid Source

```bash
git clone https://github.com/druidengine/engine
```

Refer to [Getting the source](https://github.com/druidengine/druid/wiki/Getting-the-Source) for detailed instructions.

From here on an assumption is made that Druid was cloned to `C:\druid`.

# Configuring Druid 

CMake is used to configure the project. This can be done via the Command Line Interface (CLI) or the Graphical User Interface (GUI).

```bash
cmake --preset x64-windows-msvc-debug
```

# Building Druid


```bash
cmake --build --preset x64-windows-msvc-debug
```