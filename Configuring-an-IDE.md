# [Visual Studio](https://github.com/druidengine/druid/wiki/ide-visual-studio)
- [Visual Studio Code](https://github.com/druidengine/druid/wiki/ide-visual-studio-code)
- [CLion](https://github.com/druidengine/druid/wiki/ide-clion)


## Git

1. **Download Git:**
   - Go to the [Git Downloads](https://git-scm.com/download/win) page.
   - Click **Download** to get the latest Windows installer.

2. **Install Git:**
   - Run the installer.
   - Accept default options unless you have specific preferences (e.g., using Git from the command line and third-party software).

3. **Verify Installation:**
   - Open Command Prompt or PowerShell.
   - Run:
     ```cmd
     git --version
     ```
   - You should see the installed Git version.

<img alt="image" src="https://github.com/user-attachments/assets/7684a959-6e69-4a87-9e15-21883df3f45f" />

## CMake

1. **Download CMake:**
   - Go to the [CMake Downloads](https://cmake.org/download/) page.
   - Download the **Windows x64 Installer**.

2. **Install CMake:**
   - Run the installer.
   - Ensure the option **Add CMake to the system PATH for all users** is checked.
   - Complete the installation.

3. **Verify Installation:**
   - Open Command Prompt or PowerShell.
   - Run:
     ```cmd
     cmake --version
     ```
   - The installed version should appear.

<img alt="image" src="https://github.com/user-attachments/assets/946e5770-1c09-4886-a397-1c49f9bcc213" />

## Ninja

1. **Download Ninja:**
   - Go to the [Ninja GitHub Releases](https://github.com/ninja-build/ninja/releases) page.
   - Download the latest **ninja-win.zip**.

2. **Install Ninja:**
   - Extract `ninja.exe` to a folder, e.g., `C:\Tools\ninja`.
   - Add this folder to your system **PATH**:
     - Open Start → search **Environment Variables** → Edit system environment variables.
     - Under **System Variables**, select **Path** → **Edit** → **New**, then paste the Ninja folder path.

3. **Verify Installation:**
   - Open Command Prompt or PowerShell.
   - Run:
     ```cmd
     ninja --version
     ```
   - The installed version should appear.

<img alt="image" src="https://github.com/user-attachments/assets/381b1130-9109-46df-9435-012ecbf0aab2" />

# Linux (Ubuntu)

## GCC

1. **Install g++:**

```bash
sudo apt install g++
```

2. **Verify version:**

```bash
g++ --version
```

<img alt="image" src="https://github.com/user-attachments/assets/098881d2-d6be-49ec-9ad1-329f66da9bd4" />

## Visual Studio Code

Follow installation instructions found [here](https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux).

Verify installation by running vscode:

```bash
code
```
<img alt="image" src="https://github.com/user-attachments/assets/3a13d96d-70b8-41e3-ac3b-5c0a8e439828" />

## Git

1. **Install Git:**

```bash
sudo apt install git
```
2. **Verify version**:

```bash
git --version
```
<img alt="image" src="https://github.com/user-attachments/assets/d73edc97-5c10-41e5-8d4c-0305839f3ae0" />


## CMake

1. **Install cmake:**

```bash
sudo apt install cmake-gui
```
2. **Verify version:**

```bash
cmake --version
```
<img alt="image" src="https://github.com/user-attachments/assets/b3f9ea12-1f55-4099-a48d-ec82bb166d66" />

## Ninja

1. **Install ninja:**

```bash
sudo apt install ninja-build
```

2. **Verify version:**

```bash
ninja --version
```

<img alt="image" src="https://github.com/user-attachments/assets/f6fe793a-a921-4681-8acf-1b425a6d19a6" />


# Mac OS

## Brew

It is recommended that [homebrew](https://brew.sh/) is used to install all necessary tools as the automated CI/CD pipelines do the same.

## Clang

## Visual Studio Code

## CMake

## Ninja







