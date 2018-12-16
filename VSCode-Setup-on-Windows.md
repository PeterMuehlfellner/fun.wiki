Goals:
* Set up VSCode.
* Build via CMake + MSVC.
* Code completion for C++, including std headers.
* Configure a hello world project.

Resources:
https://code.visualstudio.com/docs/setup/setup-overview

# Setting up Cpp

The official guide from Microsoft (https://code.visualstudio.com/docs/languages/cpp) interestingly doesn't mention MSVC, everything is done for g++ (MinGW).

## Getting something to work with MinGW

Download from  from Sourceforge (https://sourceforge.net/projects/mingw-w64/) and install x86_64 (what does the 'Exceptions' config option mean?). Add `bin` and `msys/bin` folder to `PATH`.

Edit `c_cpp_properties.json`: `Ctrl-Shift-P` -> `C/Cpp: Edit configurations`. The official guide has an example config for MinGW.

Set up a `task.json`: `Ctrl-Shift-P` -> `Tasks: Configure Tasks`. Again, use the JSON contents from the official guide.

Build via `Ctrl-Shift-B`. Run from command line. Pitfalls:
* Need to restart either `CMD` prompt, or explorer (full system restart), for `.dll`s in `PATH` to be recognized. Otherwise, the executable will error out with e.g. `libstdc++...dll` not found.
* When building with the `-o` option, the name needs to be specified in a separate argument-list-entry. E.g.: `"-o", "vscode-hello.exe"`.

Debug via `Ctrl-Shift-D`. Configure the path to `gdb.exe`

```cpp
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": ["${workspaceFolder}/**"],
            "defines": ["_DEBUG", "UNICODE", "_UNICODE"],
            "intelliSenseMode": "msvc-x64"
        }
    ],
    "version": 4
}
```

