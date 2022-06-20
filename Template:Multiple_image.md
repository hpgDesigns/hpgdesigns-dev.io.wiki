{{\#if:|

<div class="thumb {{#switch: {{{align|}}} | left = tleft | center|centre = tnone | right|#default = tright}}" style="width: {{#switch:{{{direction|}}}<!--
If stacked vertically, box width = largest width + 12 px (6 px margin on left and right) -->
| vertical               = {{#expr:
    {{#if:{{{width|}}}
      | {{{width}}}
      | {{Max/27 | {{{width1|}}} | {{{width2|}}} | {{{width3|}}} | {{{width4|}}} | {{{width5|}}} | {{{width6|}}} | {{{width7|}}} | {{{width8|}}} | {{{width9|}}} | {{{width10|}}} }}
    }}
    + 12
  }}
| horizontal | #default  = {{#if:{{{width|}}}<!--
   If stacked horizontally and a single common width was passed for use in all images,
   box width = (common width + 4px) * number of images + 8.
   This creates a 4px margin between the images, and a 6px margin on each side -->
   |{{#expr:
      ({{{width}}}+4)
      *
      {{Template:Multiple image/numImgs | {{{image1|}}} | {{{image2|}}} | {{{image3|}}} | {{{image4|}}} | {{{image5|}}} | {{{image6|}}} | {{{image7|}}} | {{{image8|}}} | {{{image9|}}} | {{{image10|}}} }}
      +
      8
      }}<!--
   If stacked horizontally and a custom width was passed for each image,
   box width = sum of all widths + 4 pixels of margin between each pair of images + 16 pixels of margin (8 on each side of the box) (why not 6px as in other cases?...)-->
   |{{#expr:
      {{{width1|0}}}+{{{width2|0}}}+{{{width3|0}}}+{{{width4|0}}}+{{{width5|0}}}+{{{width6|0}}}+{{{width7|0}}}+{{{width8|0}}}+{{{width9|0}}}+{{{width10|0}}}
      +
      4 * ({{Template:Multiple image/numImgs | {{{image1|}}} | {{{image2|}}} | {{{image3|}}} | {{{image4|}}} | {{{image5|}}} | {{{image6|}}} | {{{image7|}}} | {{{image8|}}} | {{{image9|}}} | {{{image10|}}} }} - 2)
      +
      16
      }}
   }}
}}px; {{#switch: {{{align|}}} | center | centre = margin: 0 auto;}}{{#if:{{{background color|}}}|background-color: {{{background color}}} }}">

\<div class="thumbinner" {{\#if:|style="background-color: "}}\>
{{\#if:|

<div style="clear: both; font-weight: bold; text-align: {{{header_align|center}}}; background-color: {{{header_background|transparent}}}">

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width1}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width2}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width3}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width4}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width5}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width6}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width7}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width8}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width9}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div style="{{#ifeq: {{{direction|horizontal}}}|horizontal|float: left;}} margin: 1px; width: {{#expr: 2 + {{#if:{{{width|}}}|{{{width}}}|{{{width10}}}}}}}px">

<div class="thumbimage">

\[\[file:|{{\#if:|

<div class="thumbcaption" style="clear:left">

</div>

}}

</div>

}}{{\#if:|

<div class="thumbcaption" style="clear: left; text-align: {{{footer_align|left}}}; background: {{{footer_background|transparent}}}">

</div>

}}

</div>

</div>

}}<noinclude> </noinclude>