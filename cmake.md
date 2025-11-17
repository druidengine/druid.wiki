# Introduction to CMake

CMake is a **cross-platform build system generator** that helps you describe how your C++ project should be built, tested, and installed—without tying you to any single compiler, IDE, or platform. Instead of manually writing build files for each environment (like Visual Studio solutions, Makefiles, or Ninja build scripts), you write a single set of configuration files (`CMakeLists.txt`), and CMake generates the appropriate build system for the user's machine.

For developers new to C++ or build tooling, CMake provides a clean and scalable way to organize source files, manage dependencies, control compilation settings, and support multiple platforms with minimal duplication.

This project uses CMake because:

- **It is the de-facto standard** in modern C++ development.  
- It integrates smoothly with **IDEs**, such as Visual Studio, CLion, and VSCode.  
- It makes it easy to structure a project as it grows, especially for **game engines** with multiple modules, libraries, and tools.  
- It is highly configurable and supports modern C++ features, unit tests, and external libraries through a consistent interface.  
- It allows contributors—especially beginners—to build the project reliably on Windows, macOS, and Linux.

If you'd like to learn more about CMake, visit the official website:  
**https://cmake.org/**