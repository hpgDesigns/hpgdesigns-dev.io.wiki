## Description

Destroys the given particle emitter in the given particle system, this
is necessary to save memory if it is no longer being used.

## Parameters

| Parameter | Data Type | Description                   |
| --------- | --------- | ----------------------------- |
| sys       | integer   | index of the particle system  |
| ind       | integer   | index of the particle emitter |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates destroying a particle emitter
part_emitter_destroy(sys, emitter);
```

__NOTOC__