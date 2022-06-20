## Notation

## Description

*NOTE: Shader programs must be attached to shaders before they are
linked and compiled, and they must be linked and validated before they
can be used.*
Tells a given shader program to link and returns whether it was
successful.

## Parameters

  - **id**: index of the shader program to link

## Return Values

**bool**: Returns (true or false) whether linking was successful.

## Example Call

``` gml
// demonstrates telling a shader program to link
shader_program_link(myshpr);
```

__NOTOC__

[Category:Function:All](Category:Function:All "wikilink")