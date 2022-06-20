## Description

Displays an "open file" dialog box. filter has the form
'name1|mask1|name2|mask2a;mask2b' where a typical mask is
'\*.ext'.

## Parameters

| Parameter | Description                                                                                                                                              |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *filter*  | The file filters to use. Some widget systems only support one filter, such as OsaScript and KDailog. Each file filter can support multiple masks.        |
| *fname*   | The default filename to display in the dialog's text box. Can also be a directory if you want the dialog to open to a specific folder on initialization. |
| *dir*     | The default directory to display when the dialog has initialized, if fname lists a file name and not a directory.                                        |
| *title*   | The title of the dialog box in the window caption.                                                                                                       |

## Return Values

**returntype**: Returns...

## Example Call

``` edl
// Example of using the function.
```

__NOTOC__