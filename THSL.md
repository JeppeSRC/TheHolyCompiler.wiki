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

`T` specifies the component type.<br/>

Vectors are by default composed of `float32` componets. 

#### Matrices:
- `mat3<T>`
- `mat4<T>`

`T` specifies the component type.<br/>

Matrices are by default composed of `float32` elements.

##### Note:
> `bool`, `int32`, `uint32` and `float32` are currently the only supported types for shaders. The others will be supported for compute kernels. 

#### Misc
- `void`

`void` is, well.... void.<br/>
Other things like samplers etc will be a thing later but not now.

## General Syntax

- `if`
- `else`
- `for`
- `while`
- `break`
- `continue`
- `return`

It's exactly what you expect so why bother?

- `struct`