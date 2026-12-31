A template project for C++.

### How to set up and run tests

```bash
uv install conan

conan install \
        --settings:host build_type=Release \
        --settings:host compiler.cppstd=17 \
        --output-folder build \
        --build=missing \
        ./conanfile.txt

cmake -S . -B build -DBUILD_TESTS=ON

cmake --build build

ctest --test-dir build
```

### Using CMake Presets

[CMakePresets.json](CMakePresets.json) defines ready-to-use configure, build, and test presets (`clang-debug`, `clang-release`, `gcc-debug`, `gcc-release`, and `msvc` on Windows). Each preset builds into `build/<presetName>`.

List available presets for your platform:

```bash
cmake --list-presets=all
```

Example using `clang-release`:

```bash
conan install \
        --settings:host build_type=Release \
        --settings:host compiler.cppstd=17 \
        --output-folder build/clang-release \
        --build=missing \
        ./conanfile.txt

cmake --preset clang-release
cmake --build --preset clang-release
ctest --preset clang-release
```

On Windows, configure with `--preset msvc` and build/test with `--preset msvc-release` or `--preset msvc-debug`. You can still override individual options on the command line (for example, `cmake --preset clang-release -DBUILD_TESTS=OFF`).
