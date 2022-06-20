## Description

Creates a new particle attractor in the given particle system and
returns the index. A particle attractor will attract particles towards
it.

## Parameters

| Parameter | Data Type | Description                  |
| --------- | --------- | ---------------------------- |
| sys       | integer   | index of the particle system |

## Return Values

**integer**: Returns the index of the newly created particle attractor.

## Example Call

``` edl
// demonstrates creating a particle attractor
var attr;
attr = particle_attractor_create(sys);
```

__NOTOC__