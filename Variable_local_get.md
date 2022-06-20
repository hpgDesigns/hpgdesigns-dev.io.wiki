## Description

Gets the value of the local variable and returns the result.

## Parameters

| Parameter | Data Type | Description                |
| --------- | --------- | -------------------------- |
| name      | string    | name of the local variable |

## Return Values

**variant**: Returns the value of the local variable.

## Example Call

``` edl
// demonstrates obtaining the value of cat
var val;
val = variable_local_get("cat");
```

__NOTOC__