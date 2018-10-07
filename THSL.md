# TheHolyShaderLanguage (THSL)

THSL is a shader language that shares a similar syntax like C and works pretty much like any other shader language. <br/>
So what's different from THSL and GLSL? Not much just a few thing here and there that I want.

So let's start from the beginning.

## Data Types

#### Integers:
- `int8 `
- `uint8`
- `byte`
- `bool`
- `int16`
- `uint16`
- `int32`
- `uint32`
- `int64`
- `uint64`

So this is pretty simple the number represents the bit width and the `u` prefix specifies that it's unsigned. If not prefixed with a `u` it's signed.<br/>

`byte` and `bool` are just synonyms to uint8.

#### Floating-points:
- `float32`
- `float64`

As with the integer types the number specifies the bit width.

#### Vectors:
- `vec2<T>`
- `vec3<T>`
- `vec4<T>`

`T` specifies the component type. Defaults to `float32` if nothing is specified<br/>

#### Matrices:
- `mat3<T>`
- `mat4<T>`

`T` specifies the component type. Defaults to `float32` if nothing is specified<br/>



##### Note:
> `bool`, `int32`, `uint32` and `float32` are currently the only supported types for shaders. The others will be supported for compute kernels. 

#### Misc
- `void`

`void` is, well.... void. It has no real use case in a shader other than as a return type.<br/>
Other things like samplers etc will be a thing later but not now.

## General Syntax

- `if`
- `switch`
- `else`
- `for`
- `while`
- `break`
- `continue`
- `return`

It's exactly what you expect so why bother?

- `struct`

A `struct` is just like a struct in C except that it allows member functions.

##### Note:
> Defining a `struct` within a `struct` is not allowed. This doesn't mean you can't nest structs only that you can't define one within another.

## Input/Output Stuff

- `layout`
- `in`
- `out`
- `uniform`

`layout` is used to manually specify the location index for `in` and `out` variables, or the binding and descriptor set for a `uniform` buffer.
`in` and `out` is used to specify the input and output variables.

##### Example:
```
layout (location = 0) in vec4 vertices;
layout (location = 1) in vec2 texCoords;

layout (location = 0) out vec4 dataToFragmentShader;

layout (binding = 0, set = 0) uniform AUniformBuffer { ... };
```

Usage of `layout` is optinal, location and binding will be automatically be incremented starting from 0 each time `in`, `out` or `uniform` is used. set is the only thing that wont be incremented. <br/>
