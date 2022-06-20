## Description

Clears the properties of the given particle attractor in the given
particle system to their default values.

## Parameters

| Parameter | Data Type | Description                     |
| --------- | --------- | ------------------------------- |
| sys       | integer   | index of the particle system    |
| ind       | integer   | index of the particle attractor |

## Return Values

**void**: This function does not return
anything.

## Example Call

``` edl
// demonstrates setting the default property values of a particle attractor
part_attractor_clear(sys, attr);
```

__NOTOC__