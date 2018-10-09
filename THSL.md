# TheHolyShaderLanguage (THSL)

THSL is a shader language that shares a similar syntax like C and works pretty much like any other shader language. <br/>
So what's different from THSL and GLSL? Not much just a few thing here and there that I want.

So let's start from the beginning. Or go straight to the [Example](#Example)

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
- `void` - well.... void. It has no real use case in a shader other than as a return type.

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

- `struct` - just like a struct in C except that it allows member functions.

##### Note:
> Defining a `struct` within a `struct` is not allowed. This doesn't mean you can't nest structs only that you can't define one within another.

## Pipeline Layout
Describes how to specify the input and output layout of a shader stage.

- `layout` - Manually specifies the location index for `in` and `out` variables, or the binding and descriptor set for a `uniform` buffer.
- `in` - Specifies that it's an input variable.
- `out` - Specifies that it's an output variable.
- `uniform` - Defines a uniform buffer.

##### Note
> Usage of `layout` is optinal, location and binding will be automatically be incremented starting from 0 each time `in`, `out` or `uniform` is used. set is the only thing that wont be incremented. <br/>

#### Intrinsics

This is a list of built in variables that can be assigned to user defined variables.

- `THSL_Position` - Used for vertex position output from vertex shader stages. Must be a `vec4<float32>`.


## Example:
##### Vertex Shader:
```
layout (location = 0) in vec4 positions;
layout (location = 1) in vec2 colors;

//Output to fragment shader
layout (location = 0) out vec4 color;

layout (binding = 0, set = 0) uniform AUniformBuffer { 
    mat4 MVP;
};

vec4 pos = THSL_Position;

void main() {
    pos = MVP * positions;
    color = colors;
}
```

##### Fragment Shader: <a name="Example"/>
```
//User defined output, this is the output to the framebuffer.
layout (location = 0) out vec4 outColor;

//Input from vertex shader
layout (location = 0) in color;

void main() {
    outColor = color;
}

```
