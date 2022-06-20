## Description

Sets the value of the local 1-dimensional array with the given name.

## Parameters

| Parameter | Data Type | Description                      |
| --------- | --------- | -------------------------------- |
| name      | string    | local variable name of the array |
| ind       | integer   | index of the array               |
| value     | variant   | the value to set in the array    |

## Return Values

**void**: This function does not return
anything.

## Example Call

``` edl
// demonstrates setting a value in a local array by looking it up by string name
variable_local_array_set("myarray", 0, 3.14);
```

__NOTOC__