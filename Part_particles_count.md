## Description

Gets the number of particles in the given particle system and returns
the result.

## Parameters

| Parameter | Data Type | Description                  |
| --------- | --------- | ---------------------------- |
| ind       | integer   | index of the particle system |

## Return Values

**integer**: Returns the number of particles in the system.

## Example Call

``` edl
// demonstrates getting the particle count of a system
var count;
count = part_particles_count(sys);
```

__NOTOC__