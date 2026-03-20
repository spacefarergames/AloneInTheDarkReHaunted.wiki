# Build & Run

## Prerequisites
- CMake (version TBD — update once confirmed in `CMakeLists.txt`)
- A C++ compiler toolchain
  - Windows: Visual Studio (repo contains `vs2026.bat` / `vs2026/`)
- Git

Likely runtime dependencies (confirm in `CMakeLists.txt` and/or `README.md`):
- SDL (windowing/input)
- OpenAL (audio backend)
- BGFX (rendering backend)

## Windows (recommended)
### Configure
From a Developer Command Prompt:

```bat
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
```

### Build
```bat
cmake --build build --config Release
```

### Run
Run the produced executable from the build output directory.

> If the game requires external data files (archives/packs), ensure they are present in the expected working directory (see **Assets, Archives & Data Formats**).

## Shader embedding / generated sources (if applicable)
The repo contains:
- `generate_embedded.ps1`
- `embeddedShaders.*`

If you modify shader `.sc` files, regenerate embedded shader sources (document the exact command here once confirmed).

## Common build problems
- **Missing dependencies**: confirm which dependencies are vendored vs. system-installed.
- **Wrong working directory**: if assets are not found at runtime, run from the directory that contains required archives/paks or configure paths.