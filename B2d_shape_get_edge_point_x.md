## Description

Gets the x coordinate of the n<sup>th</sup> point of the n<sup>th</sup>
edge of a given
shape.

## Parameters

| Parameter | Description                                                 |
| --------- | ----------------------------------------------------------- |
| id        | index of the shape                                          |
| en        | n<sup>th\></sup> edge of the shape                          |
| pn        | n<sup>th</sup> point of the edge to get the x coordinate of |

## Return Values

**double**: Returns the x coordinate of the n<sup>th</sup> point of the
n<sup>th</sup> edge of the given
shape.

## Example Call

``` edl
// demonstrates getting the x coordinate of the second point of the third edge of a shape
px = b2d_shape_get_edge_point_x(myshape, 2, 1);
```

__NOTOC__