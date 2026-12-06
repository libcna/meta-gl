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
