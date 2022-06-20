## Description

Sets the shape of the given particle
type.

## Parameters

| Parameter | Data Type | Description                                                                          |
| --------- | --------- | ------------------------------------------------------------------------------------ |
| ind       | integer   | index of the particle type                                                           |
| shape     | integer   | shape of the particles, [particle type constant](Particle_type_constants "wikilink") |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates setting the shape of a particle type
part_type_shape(type, pt_shape_star);
```

__NOTOC__