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
