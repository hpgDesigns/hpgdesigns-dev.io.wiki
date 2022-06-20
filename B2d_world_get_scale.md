## Description

Gets the number of pixels equal to one meter for the given physics world
and returns the result.

## Parameters

| Parameter | Data Type | Description                |
| --------- | --------- | -------------------------- |
| id        | integer   | index of the physics world |

## Return Values

**integer**: Returns the pixel to meter scale of a physics world.

## Example Call

``` edl
// demonstrates obtaining the pixel to meter scale of a physics world
var scale;
scale = b2d_world_get_scale(myworld);
```

__NOTOC__