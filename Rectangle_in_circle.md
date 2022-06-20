## Description

Checks for an intersection of the given source rectangle with the given
destination circle.

## Parameters

| Parameter | Data Type | Description                               |
| --------- | --------- | ----------------------------------------- |
| sx1       | double    | left coordinate of the source rectangle   |
| sy1       | double    | top coordinate of the source rectangle    |
| sx2       | double    | right coordinate of the source rectangle  |
| sy2       | double    | bottom coordinate of the source rectangle |
| x         | double    | x coordinate of the circle center         |
| y         | double    | y coordinate of the circle center         |
| rad       | double    | radius of the circle                      |

## Return Values

**integer**: Returns the intersection of the shapes, 0 for none, 1 for
encompassed, and 2 for overlapping.

## Example Call

``` edl
// demonstrates checking the intersection of a rectangle with a circle
```

__NOTOC__

[Category:Function:Real](Category:Function:Real "wikilink")