## Description

Destroys the given particle system freeing it from memory, this is
necessary to save memory if it is no longer being used.

## Parameters

| Parameter | Data Type | Description                  |
| --------- | --------- | ---------------------------- |
| ind       | integer   | index of the particle system |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates destroying a particle system
part_system_destroy(sys);
```

__NOTOC__