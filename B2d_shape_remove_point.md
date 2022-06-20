## Description

Removes the given point from the given shape.

## Parameters

| Parameter | Description                    |
| --------- | ------------------------------ |
| id        | index of the shape             |
| pn        | n<sup>th</sup> point to remove |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates removing the last point of a shape
b2d_shape_add_point(myshape, width, -height);
b2d_shape_add_point(myshape, width, height);
b2d_shape_add_point(myshape, -width, height);
b2d_shape_remove_point(myshape, 2);
```

__NOTOC__