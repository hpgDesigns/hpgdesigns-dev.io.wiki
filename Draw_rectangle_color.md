__NOTOC__  {{-}} This function is part of the function set [Drawing
shapes](Drawing_shapes "wikilink")

## Notation

## Description

Draws a gradient rectangle from point x1,y1 to point x2,y2, like
[draw_rectangle](draw_rectangle "wikilink"). The col\# arguments
indicate the 4 corner colors, clockwise from top-left.

## Parameters

  - col1 is the top left corner color.
  - col2 is the top right corner color.
  - col3 is the bottom right corner color.
  - col4 is the bottom left corner
color.

## Return Values

Unknown.

## Example Call

``` gml
//draws a nice rectangle, with sea-ish colors along the x axis, which fade to black as you go down the y axis.
draw_rectangle_color(0,0,100,100,make_color_rgb(0,200,100),make_color_rgb(0,100,200),c_black,c_black,false)
```

## See Also

[make_color_rgb](make_color_rgb "wikilink")