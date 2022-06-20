## Description

Gets whether or not the given particle type exists and returns the
result.

## Parameters

| Parameter | Data Type | Description                |
| --------- | --------- | -------------------------- |
| ind       | integer   | index of the particle type |

## Return Values

**boolean**: Returns whether the particle type exists.

## Example Call

``` edl
// demonstrates checking if a particle type exists
if (part_type_exists(type)) {
  // type does exist
} else {
  // type does not exist
}
```

__NOTOC__