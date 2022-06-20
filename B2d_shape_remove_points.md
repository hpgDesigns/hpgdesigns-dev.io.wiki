## Description

Removes the given range of points from the given shape.

## Parameters

| Parameter | Description                |
| --------- | -------------------------- |
| id        | index of the shape         |
| startn    | n<sup>th</sup> first point |
| endn      | n<sup>th</sup> last point  |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates removing the last two points of a shape
b2d_shape_add_point(myshape, width, -height);
b2d_shape_add_point(myshape, width, height);
b2d_shape_add_point(myshape, -width, height);
b2d_shape_remove_points(myshape, 1, 2);
```

__NOTOC__