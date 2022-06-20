__NOTOC__  This function is part of the function set [Drawing
text](Drawing_text "wikilink")

## Notation

## Description

Draws a regular text **string** with top left corner placed at
(**x**,**y**) position using the specified corner colors **c1**, **c2**,
**c3**, **c4** and the specified **alpha**. Colors are interpolated
between corners. **xscale** and **yscale** is the horizontal scale and
vertical scale (default: 1). **angle** is the direction to which rotate
the text. 0 is right direction and 90 is up.

A \# symbol or carriage return chr(13) or linefeed chr(10) are
interpreted as newline characters. Note that EDL string settings can
allow you to use the \\n escape sequence in place of the \# symbol.

To change the text alignment you can use  and  functions.

## Parameters

  - **x**, **y**: The coordinates to draw the text at. (0,0) indicates
    the top-left corner of the room.
  - **string**: The textual string to display.
  - **xscale**: Horizontal scaling of the text. Value of 1 being no
    scaling.
  - **yscale**: Vertical scaling of the text. Value of 1 being no
    scaling.
  - **angle**: Direction to which rotate the text. 0 is right direction
    and 90 is up.
  - **c1**: Color of the top left corner of the string.
  - **c2**: Color of the top right corner of the string.
  - **c3**: Color of the bottom right corner of the string.
  - **c4**: Color of the bottom left corner of the string.
  - **alpha**: Alpha component for the
color.

## Return Values

none

## Example Call

``` gml
draw_text_transformed_color(200,200,"Rotated and colored text",1,1,-45,c_black,c_gray,c_red,c_blue,0.8);
```