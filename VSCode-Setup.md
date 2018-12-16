Goals:
* Set up VSCode.
* Build via CMake + MSVC.
* Code completion for C++, including std headers.
* Configure a hello world project.

Resources:
https://code.visualstudio.com/docs/setup/setup-overview

# Setting up Cpp

https://code.visualstudio.com/docs/languages/cpp
* Interestingly doesn't mention MSVC!
* Edit `c_cpp_properties.json`: `Ctrl-Shift-P` -> `C/Cpp: Edit configurations`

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