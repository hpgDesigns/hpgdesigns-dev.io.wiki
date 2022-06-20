## Description

Sets the n<sup>th</sup> point of a shape.

## Parameters

| Parameter | Description                              |
| --------- | ---------------------------------------- |
| id        | index of the shape                       |
| pn        | n<sup>th</sup> point of the shape to set |
| x         | x coordinate of the point                |
| y         | y coordinate                             |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates setting the third point of a shape
b2d_shape_set_point(myshape, 2, 50, 50);
```

__NOTOC__