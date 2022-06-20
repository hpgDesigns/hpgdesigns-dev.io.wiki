## Notation

## Description

*NOTE: Shader programs must be attached to shaders before they are
linked and compiled, and they must be linked and validated before they
can be used.*
Detaches a given shader from a given shader program.

## Parameters

  - **id**: index of the shader program
  - **sid**: index of the shader

## Return Values

**none**: This function has no return values.

## Example Call

``` gml
// demonstrates detaching a shader to a shader program
shader_program_detach(myshpr, mysh);
```

__NOTOC__

[Category:Function:All](Category:Function:All "wikilink")