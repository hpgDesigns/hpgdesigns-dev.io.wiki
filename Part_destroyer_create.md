## Description

Creates a new particle destroyer in the given particle system and
returns the index. A particle destroyer will destroy particles when they
enter its area.

## Parameters

| Parameter | Data Type | Description                  |
| --------- | --------- | ---------------------------- |
| sys       | integer   | index of the particle system |

## Return Values

**integer**: Returns the index of the newly created particle destroyer.

## Example Call

``` edl
// demonstrates creating a particle destroyer
var dest;
dest = part_destroyer_create(sys);
```

__NOTOC__