This page contains notes about setting up a C++ build environment on Windows, with VSCode as the primary IDE.

Goals:
- [X] Set up VSCode.
- [ ] Configure via CMake.
- [ ] Build via MSVC.
- [ ] Configure a hello world project.
- [ ] Debug via MSVC tools? (possible?)
- [X] Code completion for C++, including std headers.

Basic instructions for VSCode: https://code.visualstudio.com/docs/setup/setup-overview

# C++ Setup

## Building via MinGW

The official guide from Microsoft (https://code.visualstudio.com/docs/languages/cpp) interestingly doesn't mention MSVC, everything is done for g++ (MinGW). Here is the gist of it:

1. Download MinGW from from Sourceforge (https://sourceforge.net/projects/mingw-w64/) and install x86_64 (what does the 'Exceptions' config option mean?). Add `bin` and `msys/bin` folder to `PATH`.
2. Configure the environment in VSCode: edit `c_cpp_properties.json`: `Ctrl-Shift-P` -> `C/Cpp: Edit configurations`. The official guide has an example config for MinGW.
3. To build, set up a `task.json`: `Ctrl-Shift-P` -> `Tasks: Configure Tasks`. Again, use the JSON contents from the official guide. You can have multiple build tasks in this file, e.g. for release and debug.
4. Build via `Ctrl-Shift-B`. Run from command line. Debug via `Ctrl-Shift-D` (first configure the path to `gdb.exe`).

Pitfalls:
* Need to restart either `CMD` prompt, or explorer (full system restart), for `.dll`s in `PATH` to be recognized. Otherwise, the executable will error out with e.g. `libstdc++...dll` not found.
* When building with the `-o` option, the name needs to be specified in a separate argument-list-entry. E.g.: `"-o", "vscode-hello.exe"`.

## Building via MSVC

There are apparently no instructions for this on the official page. See also:
* https://github.com/Microsoft/vscode-cpptools/issues/1839
* https://blogs.msdn.microsoft.com/vcblog/2016/10/24/building-your-c-application-with-visual-studio-code/#Taskforbuilding
* https://medium.com/audelabs/c-development-using-visual-studio-code-cmake-and-lldb-d0f13d38c563

A standalone version of the Visual Studio compiler tools can be installed via the _Visual Studio Build Tools_ (https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2017, scroll down).

Installation notes:
* Run the installer, make sure to only pick the build tools (not full Visual Studio). Install the following optional components:
  * Windows 10 SDK (newest).
  * Visual C++ Tools for CMake.
  * Core functions (test & build tools, not the exact name).
  * Windows 8.1 SDK and UCRT SDK.
  * C++-/CLI Support.
* Add the following locations to `PATH`, starting at the `VisualStudio` installation path:
  * `MSBuild\15.0\Bin` this contains `msbuild.exe`.
  * `VC\Tools\MSVC\14.16.27023\bin\Hostx64\x64` this contains `cl.exe`.

One way to get things working is via a `build.bat`:

### build.bat

```bat
@echo off
call "D:\work\VisualStudio\VC\Auxiliary\Build\vcvarsall.bat" x64
set compilerflags=/Od /Zi /EHsc
set linkerflags=/OUT:vscode-hello.exe
cl.exe %compilerflags% main.cpp /link %linkerflags%
```

This works without an additional entry in `c_cpp_configuration.json`, however, it looks like it will not scale.

### MSBuild + CMake

Configure `c_cpp_configuration.json`, add this entry:

```json
{
    "name": "MSVC",
    "includePath": [
        "D:\\work\\VisualStudio\\VC\\Tools\\MSVC\\14.16.27023\\include",
        "${workspaceFolder}/**"
    ],
    "defines": [
        "_DEBUG",
        "UNICODE",
        "_UNICODE"
    ],
    "intelliSenseMode": "msvc-x64",
    "cppStandard": "c++17"
}
```

Do I need a `"compilerPath"` option in the `c_cpp_properties.json`?

If you have multiple configurations, e.g. MSVC in addition to MinGW, you can pick the active configuration via `Ctrl-Shift-P` -> `C/Cpp: Select a configuration...`.

Add a build task (where do I get the default from?):

```json
{
    "label": "build msvc",
    "type": "shell",
    "command": "msbuild",
    "args": [
        // Ask msbuild to generate full paths for file names.
        "/property:GenerateFullPaths=true"
    ],
    "group": {
        "kind": "build",
        "isDefault": true
    }
}
```

Now, running this will give an error since there is no `.vsproject` file. Let's try askind CMake to generate one for us.

Install the _CMake_ and the _CMake Tools_ extensions.

Create a CMakeLists.txt:

```cmake
cmake_minimum_required(VERSION 3.0)
project(vscode-hello)
set(SOURCE main.cpp)
add_executable(${PROJECT_NAME} ${SOURCE})
```

Add a CMake task:


## Code Completion

Just install the 'C++ Intellisense' extension ´. This just works!
