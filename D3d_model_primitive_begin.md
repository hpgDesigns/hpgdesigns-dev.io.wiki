## Notation

## Description

Begins a new vertex array primitive on the model.

## Parameters

  - **ind**: index of the model
  - **kind**: kind of primitive to begin

## Return Values

**none**: This function has no return values.

## Example Call

``` gml
// Create a model and start and end a primitive on it
mod = d3d_model_create();
d3d_model_primitive_begin(mod, pr_trianglestrip);
d3d_model_primitive_end(mod);
```

__NOTOC__