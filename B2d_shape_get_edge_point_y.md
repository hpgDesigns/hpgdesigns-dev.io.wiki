## Description

Gets the y coordinate of the n<sup>th</sup> point of the n<sup>th</sup>
edge of a given shape.
*Note: This function is only applicate for chain or loop
shapes.*

## Parameters

| Parameter | Description                                                 |
| --------- | ----------------------------------------------------------- |
| id        | index of the shape                                          |
| en        | n<sup>th\></sup> edge of the shape                          |
| pn        | n<sup>th</sup> point of the edge to get the y coordinate of |

## Return Values

**double**: Returns the y coordinate of the n<sup>th</sup> point of the
n<sup>th</sup> edge of the given
shape.

## Example Call

``` edl
// demonstrates getting the y coordinate of the second point of the third edge of a shape
py = b2d_shape_get_edge_point_y(myshape, 2, 1);
```

__NOTOC__