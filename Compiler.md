# TheHolyCompiler

#### Table Of Content:

-   [Introduction](#introduction)
-   [Compiler Options](#compiler-options)
-   [Options Description](#options-description)

## Introduction

This is the TheHolyCompiler documentation!

## Compiler Options

-   [`-noW`](#o-now)
-   [`-soE`](#o-soe)
-   [`-eD`](#o-ed)
-   [`-eDI`](#o-edi)
-   [`-D`](#o-d)
-   [`-I`](#o-i)
-   [`-pp`](#o-pp)
-   [`-out`](#o-out)
-   [`-deffp64`](#o-deffp64)
-   [`-noIMP`](#o-noimp)
-   [`-vertex`](#o-vertex)
-   [`-fragment`](#o-fragment)
-   [`-float16`](#o-float16)
-   [`-float64`](#o-float64)
-   [`-int8`](#o-int8)
-   [`-int16`](#o-int16)
-   [`-int64`](#o-int64)

##### Options Description:


<a name="o-now"></a>`-noW`: Warnings are enabled by default, this option will disable all of them. <br/><br/>
<a name="o-soe"></a>`-soE`: Stops compilation if an error is encountered. <br/><br/>
<a name="o-ed"></a>`-eD`: Enables compiler debug messages.<br/><br/>
<a name="o-edi"></a>`-eDI`: Enables debug information.<br/><br/>
<a name="o-d"></a>`-D`: Defines a macro. Usage `-D=SOME_MACRO,ANOTHER_MACRO`, multiple macros can be defined by separating them with commas. Multiple `-D` options can be specified.<br/><br/>
<a name="o-i"></a>`-I`: Adds a path to the include path. Usage `-I="C:/Amazing/FOlder With Spaces/"`. `""` Can be excluded if the path doesn't contain any spaces. Multiple paths can be specified if separated by a comma. Multiple `-I` options can be specified.<br/><br/>
<a name="o-pp"></a>`-pp`: Only runs the preprocessor<br/><br/>
<a name="o-out"></a>`-out`: Sets the output directory. `-out="C:/Really Nice/Folder/"`<br/><br/>
<a name="o-deffp64"></a>`-deffp64`: Sets default floating-point precision to 64 bits<br/><br/>
<a name="o-noimp"></a>`-noIMP`: Disables implicit conversions<br/><br/>
<a name="o-vertex"></a>`-vertex`: Specifies that the shader to be compiled is the vertex shader stage.<br/><br/>
<a name="o-fragment"></a>`-fragment`: Specifies that the shader to be compiled is the fragment shader stage.<br/><br/>
<a name="o-float16"></a>`-float16`: Enables 16 bit floating-point precision.<br/><br/>
<a name="o-float64"></a>`-float64`: Enables 64 bit floating-point precision.<br/><br/>
<a name="o-int8"></a>`-int8`: Enables 8 bit integers.<br/><br/>
<a name="o-int16"></a>`-int16`: Enables 16 bit integers.<br/><br/>
<a name="o-int64"></a>`-int64`: Enables 64 bit integers.<br/><br/>
<a name=""></a>``:<br/><br/>
