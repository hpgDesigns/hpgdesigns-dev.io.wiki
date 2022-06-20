__NOTOC__  {{-}}

## Notation

## Description

Returns a [color](color "wikilink") based off the Hue, Saturation and
Value arguments. Useful in functions like draw_set_color or
draw_<insert shape name here>_color

## Parameters

  - **hue**, the hue of the color, between 0 and 255
  - **saturation**, the saturation of the color, between 0 and 255
  - **value**, the intensity of the color, between 0 and 255

## Return Values

Unknown.

## Example Call

``` gml
//Draws a line that goes from being black to a nice lime green.
draw_line_color(0, 0, 200, 200, make_color_hsv(50, 0, 0), make_color_hsv(50, 255, 255));
```

## See also

  - Makes a color, but using Red, Green and Blue values instead.

  - [draw_line_color](draw_line_color "wikilink")