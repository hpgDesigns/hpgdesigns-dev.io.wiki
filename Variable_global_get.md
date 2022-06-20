## Description

Gets the value of the global variable and returns the result.

## Parameters

| Parameter | Data Type | Description                 |
| --------- | --------- | --------------------------- |
| name      | string    | name of the global variable |

## Return Values

**variant**: Returns the value of the global variable.

## Example Call

``` edl
// demonstrates obtaining the value of global.cat
var val;
val = variable_global_get("cat");
```

__NOTOC__