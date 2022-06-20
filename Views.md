In ENIGMA, a [view](Views "wikilink") is a region on the screen assigned
to display a region in your game world. By default, a room contains one
view which displays the entire content of the room on a window of equal
size. That is, if your room is 640x480, a 640x480 window will be created
to display the contents of your room. This still applies even if your
room is larger than the size of the display. In these cases, you
probably want to assign views.

Using the [Room Editor](Room_Editor "wikilink"), you can assign up to
eight views. Conceptually, a view is given as a
[viewport](#viewport "wikilink"), a [viewing
region](#view_region "wikilink"), a [view
angle](#view_tilt_angle "wikilink"), and a [view
object](#view_object "wikilink") with a [view
border](#view_border "wikilink") and [view
speed](#view_speed "wikilink").

## View concepts

### Viewport

A **viewport** is a region in the window, or on the screen. Its
dimensions correspond to actual user units, as displayed on the user's
monitor. Thus, the largest useful viewport size is the user's
resolution. A very common default viewport size is 640x480. A less
common, more modern default viewport size is 800x600. These are
typically positioned at (0, 0), except where other views occupy the
top-left region of the window. Viewports used for status boxes or menus
are usually smaller, and positioned elsewhere on the screen. In many
games, these values remain hard-coded. In other games, they are computed
using methods such as
[display_get_width](display_get_width "wikilink")/[display_get_height](display_get_height "wikilink").

If your game window is positioned on your screen at (100, 100), and your
window border is 4px thick with a 24px title bar (this is controlled by
the window manager and is not accessible to ENIGMA), the upper-left
corner of your actual game viewport will be at (104, 124), and this will
be the real coordinate of a viewport positioned at (0, 0). You can use
window functions such as
[window_position_get_x](window_position_get_x "wikilink")/[window_position_get_y](window_position_get_y "wikilink")
to fetch the (100, 100). Presently, no functions exist to accurately
fetch the border and title bar size. (It may be possible to fetch the
(104,124) on Windows using the GL/DX display HWND separately.)

### View Region

This is the area in the game that a view represents. It can have any
real size, and any real position. Most commonly, the position
coordinates range from zero to [room_width](room_width "wikilink") and
[room_height](room_height "wikilink") for x and y, respectively, and
the width and height are usually identical to the
[viewport](#viewport "wikilink") width and height. This prevents
unsightly stretching or scaling. In games where those are desirable, the
view region width and height are usually related to the viewport width
and height by some inverse power-of-two, eg, a half or a quarter. This
causes pixelation reminiscent of retro games.

When there is disparity between the viewport dimensions and the view
region dimensions, the view region dimensions define the in-game
coordinates.

### View Tilt Angle

For any occasion wherein pivoting the angle of the current view about an
unspecified point is useful, ENIGMA also offers the GM:S `view_angle`.

### View Object

For your convenience, ENIGMA provides functionality to automatically
move views to follow an object. If you assign an object to a view, the
[viewing region](#view_region "wikilink") will automatically move around
the room to keep the first instance of that object in sight.

### View Border

If you have assigned a [view object](#view_object "wikilink"), the
**view border** is a margin of viewing space guaranteed to be found
around the player. A view border of (0,0) will likely be regarded as
annoying, as the player will not be able to see what is ahead while
moving. Typically a value slightly less than half the view region width
and height are used for the border width and height. For example, if you
view is sized 640x480, a good border size might be 300, 220.

This border is not related to the window border and does not correspond
to real screen coordinates. It uses in-game coordinates.

### View Speed

If you have assigned a [view object](#view_object "wikilink"), the
**view speed** is the maximum speed at which the view object is
followed.

## View Variables

While you may occasionally want to use functions such as
[room_set_view](room_set_view "wikilink") to assign to a room, you
more likely will want to set view parameters immediately. Changing the
views in each room this way can be done up front, but will only take
effect once the room is reloaded, as no relationship is guaranteed
between the default room view assignment and the (mutable) room
variables during gameplay.

You can edit view properties live using the following variables:

<table>
<caption><strong>Live View Variables</strong></caption>
<thead>
<tr class="header">
<th><p>Variable Name</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Viewport variables</p></td>
<td></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_xport</p>
</h3></td>
<td><p>The x-coordinate, in screen space, of the port of this view in the window. This, and other variables in this category, will almost certainly be integers.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_yport</p>
</h3></td>
<td><p>The y-coordinate, in screen space, of the port of this view in the window.</p></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_wport</p>
</h3></td>
<td><p>The width, in screen space, of the port of this view in the window.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_hport</p>
</h3></td>
<td><p>The height, in screen space, of the port of this view in the window.</p></td>
</tr>
<tr class="even">
<td><p>View region variables</p></td>
<td></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_xview</p>
</h3></td>
<td><p>The x-coordinate, in game space, of the port of this view in the window. This, and other variables in this category, may be integers or floating point numbers, depending on the in-game coordinate system.</p></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_yview</p>
</h3></td>
<td><p>The y-coordinate, in game space, of the port of this view in the window.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_wview</p>
</h3></td>
<td><p>The width, in game space, of the port of this view in the window.</p></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_hview</p>
</h3></td>
<td><p>The height, in game space, of the port of this view in the window.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_angle</p>
</h3></td>
<td><p>The angle at which to tilt this view about an arbitrary axis, probably given by the center of the current view.</p></td>
</tr>
<tr class="even">
<td><p>View object/border variables</p></td>
<td></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_object</p>
</h3></td>
<td><p>An identifying ID of the object to follow. Assigning to an instance ID will cause the view to follow that instance so long as it exists. Assigning an object index, such as <code>obj_player</code>, will cause the first instance of that object to be followed, which is ideal if there is only one instance of said object. Assigning the special value <code>noone</code> will cease following objects.</p></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_hbor</p>
</h3></td>
<td><p>The horizontal border to allow around the object being followed, in game space. This guarantees, to the extent logically possible, that at least <code>view_hbor</code> pixels lie between the object and the left or right of the screen.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_vbor</p>
</h3></td>
<td><p>The vertical border to allow around the object being followed, in game space. This guarantees, to the extent logically possible, that at least <code>view_vbor</code> pixels lie between the object and the top or bottom of the screen.</p></td>
</tr>
<tr class="even">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_hspeed</p>
</h3></td>
<td><p>The maximum horizontal speed at which to follow objects, in game space.</p></td>
</tr>
<tr class="odd">
<td><h3 style="font-size: inherit; font-family: monospace, courier, courier new">
<p>view_vspeed</p>
</h3></td>
<td><p>The maximum vertical speed at which to follow objects, in game space.</p></td>
</tr>
</tbody>
</table>