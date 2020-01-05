# TheHolyShaderLanguage (THSL)

#### Table Of Content:
- [Introduction](#introduction-)
- [Data Types](#data-types)
- [General Syntax](#general-syntax)
- [Operators](#operators)
- [Pipeline Layout](#pipeline-layout)
- [Example](#example-)
- [Pre-processor](#pre-processor)

## Introduction

THSL is a shader language that shares a similar syntax like C and works pretty much like any other shader language. <br/>
So what's different from THSL and GLSL? Not much just a few thing here and there that I want.

So let's start from the beginning. Or go straight to the [Example](#example-)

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
- `float`
- `float32`
- `float64`

As with the integer types the number specifies the bit width. `float` will be defined to the default floating-point precision.

#### Vectors:
- `vec2<T>`
- `vec3<T>`
- `vec4<T>`

`T` specifies the component type. Defaults to `float32` if nothing is specified<br/>

##### Constructor: 
All parameters must be of the same type as the component type of the vector. Parameters can be vectors or scalars as long as all the parameters combined has the same number of components as the vector to be constructed.

Example: `vec4(vec2, scalar, scalar)`

#### Matrices:
- `mat3<T>`
- `mat4<T>`

`T` specifies the component type. Defaults to `float32` if nothing is specified<br/>

##### Constructor:
All parameters must be vectors with the same amount of rows as the matrix has rows and the same component type.

Example: `mat3(vec3, vec3, vec3)`

##### Note:
> `bool`, `int32`, `uint32` and `float32` are currently the only supported types for shaders. The others will be supported for compute kernels. 

#### Misc
- `void` - well.... void. It has no real use case in a shader other than as a return type.
- `const` - Indicates that something is read-only.
- `&` - Marks a parameter as a reference.

Other things like samplers etc will be a thing later but not now.

## General Syntax

#### Control-flow Keywords:
- `if`
- `switch`
- `else`
- `for`
- `while`
- `break`
- `continue`
- `return`

It's exactly what you expect so why bother?

##### Data Structures:

- `struct` - just like a struct in C except that it allows member functions.

##### Arrays:

An array is defined like this: `uint8[21] array;`. The type can be any type but void, including user defined structs. The number is the how many elements the array consists of.

##### Note:
> Defining a `struct` within a `struct` is not allowed.

## Operators

#### Unary:
- `++` - Increment.
- `--` - Decrement.
- `-` - Negate.
- `(type)` - Regular C style cast.

##### Note
> `++` and `--` can only be used on scalars.

#### Function:
- `()` - Function call

#### Array:
- `[]` - Array subscripting

#### Element Selection:
- `.` - Selects a member element in a [`struct`](#data-structures-)

#### Ternary:
- `?:` - The same as in C/C++

#### Bitwise:
- `&` - And.
- `|` - Or.
- `^` - Xor.
- `~` - Not.
- `<<` - Left shit
- `>>` - Right shift

##### Note:
> Bitwise operators can only be used on integer types.

#### Logical:
- `&&` - And.
- `||` - Or.
- `!` - Not.
- `==` - Equals.
- `!=` - Not equals.

##### Note: 
> May only be used on boolean values. Interger types can be used for boolean operations, where a non zero value indicates true and zero is false.

#### Mathmatical:
- `>` - Greater than.
- `<` - Less Than.
- `>=` - Greater than or equal.
- `<=` - Less then or equal.

#### Arithmetic:
- `+` - Addition.
- `-` - Subtraction.
- `*` - Multiplication.
- `/` - Division.
- `+=` - Addition to a variable.
- `-=` - Subtraction of a variable.
- `*=` - Multiplication of a variable.
- `/=` - Division of a variable.

<br/>
Mathmatical and arithmetic operators can be used on all integer and floating-point data types. Left hand operand determines if operation is signed or unsigned if necessary<br/>

##### Implicit Conversions:

If operands have missmatching types they will be converted to the same type, float has higher priority than bit width.
Matricies and different component count vectors cannot be converted.

#### Operator precedence:

Precedence | Operator                                                                       | Associativity
 --------- |  -------                                                                       |  -----------
 1         | `a++`<br/><br/>`a--`<br/><br/>`a()`<br/><br/>`[]`<br/><br/>`.`                 | Left To Right
 2         | `++a`<br/><br/>`--a`<br/><br/>`-a`<br/><br/>`!`<br/><br/>`~`<br/><br/>`(cast)` | Right To Left
 3         | `*`<br/><br/>`/`                                                               | Left To Right
 4         | `+`<br/><br/>`-`                                                               | Left To Right
 5         | `<<`<br/><br/>`>>`                                                             | Left To Right
 6         | `<`<br/><br/>`<=`<br/><br/>`>`<br/><br/>`>=`                                   | Left To Right
 7         | `==`<br/><br/>`!=`                                                             | Left To Right
 8         | `&`                                                                            | Left To Right
 9         | `^`                                                                            | Left To Right
 10        | `\|`                                                                           | Left To Right
 11        | `&&`                                                                           | Left To Right
 12        | `\|\|`                                                                         | Left To Right
 13        | `?:`                                                                           | Right To Left
 14        | `=`<br/><br/>`+=`<br/><br/>`-=`<br/><br/>`*=`<br/><br/>`\=`                    | Right To Left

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

layout (binding = 0, set = 0) uniform { 
    mat4 MVP;
};

out vec4 pos = THSL_Position;

void main() {
    pos = MVP * positions;
    color = colors;
}
```

##### Fragment Shader:
```
//User defined output, this is the output to the framebuffer.
layout (location = 0) out vec4 outColor;

//Input from vertex shader
layout (location = 0) in vec4 color;

void main() {
    outColor = color;
}
```

## Pre-processor
The pre-processor is the first thing that runs when compiling, just like in C/C++.

#### Pre-processor directives:
- `include` - Includes a file into the file that it's used in, basically copy-pasting it.
- `define` - Defines a new macro.
- `undef` - Undefines a macro.
- `if` - Evaluates a statment and runs the directives in that block. All [Mathmatical](#mathmatical-), [Logical](#logical-) and [Bitwise](#bitwise-) operators are supported. [Arithmetic](#arithmetic-) operators(`+`, `-`, `*`, `\`) are supported if used with constants. Example: `#if 1+1 > 0`
- `else` - If a previous `if` or `elif` directive evaluates to false, this block runs.
- `elif` - If a previous `if` or `elif` directive evaluates to false, this block runs if the statment evaluates to true. 
- `endif` - Ends a `if` block.
- `defined` - Used in conjunction with `if`, `defined` returns true if a macro is defined otherwise false.
- `ifdef` - Basically just `if defined` but in a more compact directive.
- `message` - Prints a message to the log.
- `error` - Prints a message and aborts compilation.

All pre-processor directives are prefixed with a `#`.

