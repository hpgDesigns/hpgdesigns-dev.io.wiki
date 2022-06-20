## Description

Destroys the given particle deflector in the given particle system, this
is necessary to save memory if it is no longer being used.

## Parameters

| Parameter | Data Type | Description                     |
| --------- | --------- | ------------------------------- |
| sys       | integer   | index of the particle system    |
| ind       | integer   | index of the particle deflector |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates destroying a particle deflector
part_deflector_destroy(sys, defl);
```

__NOTOC__