# Developers

## Development and API design rules

Allowed and encouraged:

- `enum class`
- `std::span`
- `constexpr if`
- simple `concept`s
- type traits
- tag dispatching where useful
- lightweight strong typedefs / small wrapper structs
- raw pointer overloads remain available where OpenGL uses `nullptr` to mean allocation without initial data

Use carefully:

- `std::ranges`, only when it stays simple and portable
- `consteval`, only for small compile-time validation helpers

Do not introduce:

- C++ modules
- C++26-only features
- `std::expected` as the core low-level error model
- heavy template metaprogramming
- complex range pipelines
- large framework abstractions
- RAII resource ownership
- engine abstractions
- an object-oriented rendering API

### Prefer `enum class` over raw `GLenum`

Use separate enum types for separate OpenGL domains.

Examples:

```cpp
enum class TextureTarget : uint32_t;
enum class BufferTarget : uint32_t;
enum class ShaderType : uint32_t;
enum class TextureMinFilter : uint32_t;
enum class TextureMagFilter : uint32_t;
enum class TextureWrapMode : uint32_t;
```

Do not use one generic enum for unrelated OpenGL concepts.

### Keep the API procedural

meta-gl functions should look like safe OpenGL functions, not like engine objects.

Good:

```cpp
void bindTexture(TextureTarget target, TextureId texture);
void setTextureParameter(TextureTarget target, TextureMinFilter filter);
template<typename T>
void bufferData(BufferTarget target, std::span<const T> data, BufferUsage usage);
```

Avoid:

```cpp
class Texture;
class Buffer;
class ShaderProgram;
```

Those belong in easy-gl.

### Use lightweight handle types

Prefer explicit handle wrappers over raw `GLuint` where it improves safety.

Example:

```cpp
struct TextureId { GLuint value{}; };
struct BufferId  { GLuint value{}; };
struct ProgramId { GLuint value{}; };
```

These types must not own resources. They are just typed identifiers.

### Use `std::span` for data input

Prefer:

```cpp
template<typename T>
void bufferData(BufferTarget target, std::span<const T> data, BufferUsage usage);
```

Avoid raw pointer + size pairs unless required for direct GL compatibility.

### Use `constexpr if` for typed GL variants

For APIs such as uniforms or vertex attributes, prefer one readable template dispatch instead of many copy-pasted overloads.

Example pattern:

```cpp
template<typename T>
void uniform1(UniformLocation location, T value) {
    if constexpr (std::same_as<T, float>) {
        glUniform1f(location.value, value);
    } else if constexpr (std::same_as<T, int>) {
        glUniform1i(location.value, value);
    } else if constexpr (std::same_as<T, unsigned int>) {
        glUniform1ui(location.value, value);
    } else {
        static_assert(always_false<T>, "Unsupported uniform type");
    }
}
```

### Use concepts only when they simplify the code

Small concepts are allowed for clear API boundaries.

Good:

```cpp
template<typename T>
concept UniformScalar =
    std::same_as<T, float> ||
    std::same_as<T, int> ||
    std::same_as<T, unsigned int>;
```

Avoid large concept hierarchies that make compiler errors hard to understand.

## Error handling

meta-gl should not become a large error-handling framework.

Prefer:

- debug assertions
- optional debug validation helpers
- OpenGL debug callback support where appropriate
- simple return values for query-like operations

Avoid making every function return `expected` or custom result objects.

## Dependencies

Keep dependencies minimal.

Do not add large external libraries for basic OpenGL wrapping.

## Preferred first steps

Good initial refactoring steps:

1. Introduce typed OpenGL enum classes for one domain, such as texture targets.
2. Replace a few raw `GLenum` parameters with those enum classes.
3. Add `std::span` to buffer upload functions.
4. Add typed dispatch for one uniform function family.
5. Add typed handle wrappers for textures, buffers, shaders, and programs.

Avoid large all-at-once rewrites.

## Tests and CI

CTest currently defines nine tests:

1. `metagl-compile-tests` — concepts, enum domains, bitfields, template
   dispatch, handle isolation, and enum-name coverage.
2. `metagl-mock-loader-test` — loading, version-tier validation, failure
   recovery, context lifecycle/listeners (snapshot-safe), extensions, and debug flush.
3. `metagl-release-contract-tests` — verification of enforced `std::terminate()`
   for invalid sizes, incomplete ranges, and invalid transpose (R10).
4. `metagl-thread-tests` — verification of independent `thread_local` context
   states in concurrent threads (R51).
5. `metagl-soname-test` — automated Linux SONAME assertion ensuring ABI
   consistency with the R04 policy (R06).
6. `metagl-desktop-tier-test` — desktop OpenGL ES-tier boundary coverage at
   3.3/4.1/4.3, with and without `GL_ARB_ES3_1/3_2_compatibility` (R76–R78).
7. `metagl-export-symbols-test` — Linux exported dynamic-symbol policy check
   (`nm -D`: function-only, `metagl::` namespace, `detail::` allowlist,
   landmark public symbols) enforcing the R44 ABI surface (R47).
8. `metagl-api-consistency-test` — declaration, definition, loader-name, and
   exact GLES mandatory-function consistency.
9. `metagl-installed-package-test` — install plus an external consumer build
   verifying static/shared linkage and runtime execution (R12–R14).

GitHub Actions runs:

- Linux GCC static;
- Linux Clang shared;
- Windows MSVC shared;
- Linux Clang ASan and UBSan;
- **Release Automation**: Automated tag-triggered build, checksum, and GitHub Release (R72).

The Windows build stages the shared `meta-gl` runtime beside in-tree tests and
examples, so their executables can find the DLL.

Useful local verification:

```bash
cmake -S . -B build/release-check -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_SHARED_LIBS=ON \
  -DMETAGL_BUILD_TESTS=ON \
  -DMETAGL_BUILD_EXAMPLES=ON \
  -DMETAGL_BUILD_GPU_TESTS=ON
cmake --build build/release-check --parallel
ctest --test-dir build/release-check --output-on-failure

python3 tools/verify_api.py

cmake -S . -B build/docs -G Ninja -DMETAGL_BUILD_DOCS=ON
cmake --build build/docs --target metagl-docs
```

## Known limitations

- Pre-1.0 ABI/SONAME policy is set to SOVERSION 0 (R04).
- Checked size, element-count and matrix-count preconditions use `std::terminate()` in Release (R07).
- Emscripten code and presets are present, but context loss/restore has not yet
  been exercised by an automated test in a real browser/WebGL runtime (R66).
- The real-GPU CI smoke test currently covers Linux EGL/Mesa only. Native WGL,
  GLX, ANGLE, macOS, and vendor drivers are not runtime-tested in CI
  (R67–R71).
- For an initialized current context, `AllFunctionsLoaded()` answers whether
  every tracked loader slot is non-null; it returns false after context loss
  and cannot prove that a mock or driver implementation behaves correctly.
- The mechanical API surface is still hand-maintained (R60–R65).
- Buffered Windows debug logging must be flushed explicitly with
  `metagl::FlushDebugLog()` before DLL teardown, or built with
  `METAGL_DEBUG_IMMEDIATE=ON`; its long-term shutdown policy is R75.
- Desktop OpenGL 3.3+ ES-tier equivalence is an internal-only diagnostic
  (`metagl::detail::GetDesktopEsTier()`, R76–R78); it never affects
  `Capabilities` or `Initialize()`'s success/failure, by design.

## Key files

| Path | Purpose |
|---|---|
| `include/metagl/Functions.hpp` | Public typed wrapper declarations and templates |
| `include/metagl/Enums.hpp` | OpenGL enum domains and bitfield traits |
| `include/metagl/Types.hpp` | GL aliases, handles, concepts, checked conversions |
| `include/metagl/Loader.hpp` | Initialization, restore, and function availability |
| `include/metagl/Context.hpp` | Context state and generation |
| `include/metagl/Capabilities.hpp` | Version/backend/extension capabilities |
| `include/metagl/ContextEvents.hpp` | Context lifecycle listeners |
| `include/metagl/Debug.hpp` | Optional debug wrapper layer |
| `include/metagl/Emscripten.hpp` | Browser context-loss callbacks |
| `include/metagl/DesktopEsTier.hpp` | Internal-only desktop OpenGL ES-tier diagnostic (R76–R78) |
| `src/Functions.cpp` | Loader table and 358 wrapper implementations |
| `src/RequiredFunctions.inc` | Khronos-verified GLES 3.0/3.1/3.2 mandatory entry-point sets |
| `src/Context.cpp` | Context/capability state and restore flow |
| `src/Debug.cpp` | Debug records, error checks, and flushing |
| `tools/verify_api.py` | API/loader/version-required-function consistency verifier |
| `.github/workflows/ci.yml` | Cross-platform build and test matrix |
| `plan.md` | The authoritative R01–R78 backlog, including the findings and rationale behind each task |
