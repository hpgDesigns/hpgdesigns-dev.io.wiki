## Description

Gets the y coordinate of the n<sup>th</sup> point of a given
shape.

## Parameters

| Parameter | Description                                                  |
| --------- | ------------------------------------------------------------ |
| id        | index of the shape                                           |
| pn        | n<sup>th</sup> point of the shape to get the y coordinate of |

## Return Values

**double**: Returns the y coordinate of the n<sup>th</sup> point of the
given shape.

## Example Call

``` edl
// demonstrates getting the y coordinate of the second point of a shape
py = b2d_shape_get_point_y(myshape, 1);
```

__NOTOC__