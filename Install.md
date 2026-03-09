# Installation and Build

`.smush` is built from this repository with CMake and Visual Studio Build Tools on this machine.

Recommended build:

```powershell
.\build.ps1
```

That script builds a Release executable and deploys `smushc.exe` to the configured PATH tools directory.

Manual build:

```powershell
cmake -S . -B build
cmake --build build
```

What the executable contains:

- frontend
- typed IR and optimizer
- bytecode lowering
- bytecode VM
- SEoLC runtime
- embedded stdlib
- embedded splash asset

Current packaging/runtime notes:

- `smushc.exe` is intended to stay standalone
- stdlib modules are embedded
- the UI layer has a native backend plus fallback behavior depending on the build/runtime setup
