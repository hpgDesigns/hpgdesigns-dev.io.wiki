## Description

Gets the x coordinate of the n<sup>th</sup> point of a given shape.

## Parameters

| Parameter | Description                              |
| --------- | ---------------------------------------- |
| id        | index of the shape                       |
| pn        | n<sup>th</sup> point of the shape to get |

## Return Values

**double**: Returns the x coordinate of the n<sup>th</sup> point of the
given shape.

## Example Call

``` edl
// demonstrates getting the x coordinate of the second point of a shape
px = b2d_shape_get_point_x(myshape, 1);
```

__NOTOC__