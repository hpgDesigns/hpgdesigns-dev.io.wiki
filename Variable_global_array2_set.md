## Description

Sets the value of the global 2-dimensional array with the given name.

## Parameters

| Parameter | Data Type | Description                       |
| --------- | --------- | --------------------------------- |
| name      | string    | global variable name of the array |
| ind1      | integer   | first index of the array          |
| ind2      | integer   | second index of the array         |
| value     | variant   | the value to set in the array     |

## Return Values

**void**: This function does not return
anything.

## Example Call

``` edl
// demonstrates setting a value in a global array by looking it up by string name
variable_global_array2_set("myarray", 0, 0, "Hello, JDI!");
```

__NOTOC__