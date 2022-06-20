<table class="plainlinks imbox
{{#switch:{{{type|}}}
| speedy     = imbox-speedy
| delete     = imbox-delete
| content    = imbox-content
| style      = imbox-style
| move       = imbox-move
| protection = imbox-protection
| license    = imbox-license
| featured   = imbox-featured
| notice          <!-- notice = default -->
| #default   = imbox-notice
}}" style="{{{style|}}}">

<tr>

{{\#ifeq:|none
|

<td class="mbox-empty-cell">

</td>

|

<td class="mbox-image">

` {{#if:`
` | `
` | {{#switch:`
`   | speedy     = `![`Imbox_speedy_deletion.png`](Imbox_speedy_deletion.png
"Imbox_speedy_deletion.png")` `
`   | delete     = `![`Imbox_deletion.png`](Imbox_deletion.png
"Imbox_deletion.png")` `
`   | content    = `![`Imbox_content.png`](Imbox_content.png
"Imbox_content.png")
`   | style      = `![`Edit-clear.svg`](Edit-clear.svg
"Edit-clear.svg")
`   | move       = `![`Imbox_move.png`](Imbox_move.png
"Imbox_move.png")
`   | protection = `![`Imbox_protection.png`](Imbox_protection.png
"Imbox_protection.png")
`   | license    = `![`Imbox_license.png`](Imbox_license.png
"Imbox_license.png")
`   | featured   = `![`Imbox_featured.png`](Imbox_featured.png
"Imbox_featured.png")
`   | notice          `
`   | #default   = `![`Imbox_notice.png`](Imbox_notice.png
"Imbox_notice.png")
`   }}`
` }}`

</td>

}}

<td class="mbox-text" style="{{{textstyle|}}}">

</td>

{{\#if: |

<td class="mbox-imageright">

</td>

}}

</tr>

{{\#if:
|

<tr>

<td colspan={{#if:{{{imageright|}}}|3|2}} class="mbox-text" style="{{{textstyle|}}}">

</td>

</tr>

}}

</table>

{{\#switch: | | speedy | delete | content | style | move | protection |
license | featured | notice = | \#default =

<div style="text-align: center;">

This message box is using an invalid "type=" parameter and needs fixing.

</div>

\[\[Category:Wikipedia_message_box_parameter_needs_fixing|
<includeonly>{{\#ifeq:||{{\#ifeq:|Template|}}}}</includeonly>

[Category:File message boxes](Category:File_message_boxes "wikilink")