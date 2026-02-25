# AGENTS.md

## Cursor Cloud specific instructions

### Overview

MaterialX is a C++14 library (CMake build system) for representing rich material and look-development content in computer graphics. It includes Python bindings (PyBind11), GLSL/OSL/MDL/MSL shader generators, a viewer app (NanoGUI), and a graph editor (ImGui).

### Building

The project uses CMake. The standard development build command is:

```bash
CC=gcc-13 CXX=g++-13 cmake -S . -B build \
  -DMATERIALX_BUILD_PYTHON=ON \
  -DMATERIALX_BUILD_VIEWER=ON \
  -DMATERIALX_BUILD_GRAPH_EDITOR=ON \
  -DMATERIALX_TEST_RENDER=OFF \
  -DMATERIALX_WARNINGS_AS_ERRORS=ON \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build --target install --config Release --parallel $(nproc)
```

**Gotchas:**
- The default C++ compiler (Clang 18) cannot link because `-lstdc++` is missing. You must explicitly set `CC=gcc-13 CXX=g++-13`.
- Git submodules (NanoGUI, ImGui, ImGuiNodeEditor) must be initialized before building: `git submodule update --init --recursive`.
- `MATERIALX_TEST_RENDER=OFF` is needed in headless environments (no GPU). Render tests require a virtual framebuffer (Xvfb) and `LIBGL_ALWAYS_SOFTWARE=1`.
- The build installs to `build/installed/` by default.

### Python bindings

After building, install the Python package:

```bash
pip install -e build/installed/python
```

The Python module is `MaterialX`. Shader generation lives in sub-modules:
- `MaterialX.PyMaterialXGenShader` (GenContext, findRenderableElements, etc.)
- `MaterialX.PyMaterialXGenGlsl` (GlslShaderGenerator)

### Testing

- **C++ tests**: `cd build && ctest -VV --output-on-failure --build-config Release` (74 tests)
- **Python tests**: `cd python && python3 MaterialXTest/main.py && python3 MaterialXTest/genshader.py`
- **Lint/format**: Coding style is enforced by `.clang-format`; run `clang-format` on source files. See CI workflow (`.github/workflows/main.yml`) for the exact find+clang-format command.

### System dependencies (Linux)

Required apt packages: `xorg-dev mesa-utils libgl1-mesa-dev libglu1-mesa-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev python3-dev libstdc++-13-dev`.

### Key paths

- C++ source: `source/`
- Python bindings: `source/PyMaterialX/`, installed to `build/installed/python/MaterialX/`
- Python tests: `python/MaterialXTest/`
- Python scripts: `python/Scripts/`
- Standard libraries (mtlx): `libraries/`
- Example materials: `resources/Materials/Examples/`
- CI config: `.github/workflows/main.yml`
