Global locals refer to [variables](variable "wikilink") that every
[object](object "wikilink") has, but can store different values per
object.

Below is an incomplete list of global locals already defined by ENIGMA
and GM:

  - [x](x "wikilink") - the object's x (horizontal) coordinate in the
    room. 0 is the leftmost part of the room, with positive numbers
    going to the right.
  - [y](y "wikilink") - the object's y (vertical) coordinate in the
    room. 0 is the topmost part of the room, with positive numbers going
    down (in this sense, the y axis is flipped from what we would
    normally expect).
  - [id](id "wikilink")\[1\] - a unique identifier for this instance.
  - [sprite_index](sprite_index "wikilink") - the sprite currently
    assigned to this object.
  - [mask_index](mask_index "wikilink") - the
    [collision](collision "wikilink") mask currently assigned to this
    object.
  - [image_index](image_index "wikilink") - the current animation
    subimage, where 0 is the first subimage.
  - [image_speed](image_speed "wikilink") - the animation speed, in
    subimages per [step](step "wikilink"). 0 indicates no animation.
    Values between 0.0 and 1.0 will animate slowly, causing some
    subimages to display for multiple steps. 1 indicates normal
    animation (1 subimage per step). Values greater than 1 will animate
    quickly, causing some subimages to be skipped.
  - [image_number](image_number "wikilink")\[2\] - how many subimages
    the current sprite has.
  - *[image_single](image_single "wikilink") (deprecated)* -
    Combination of image_index and image_speed, where -1 indicates
    normal animation, and \>= 0 indicates that image_speed should be 0
    (no animation) and image_index should be the value. Since this
    variable is deprecated, use of it can lead to unpredictable results.

<!-- end list -->

  - [image_xscale](image_xscale "wikilink") - horizontal scale factor
    of the sprite. 1.0 indicates normal size, 0.5 indicates half size,
    2.0 indicates double size, -1.0 horizontally flips the image.
  - [image_yscale](image_yscale "wikilink") - vertical scale factor of
    the sprite.
  - [image_angle](image_angle "wikilink") - Angle to rotate the sprite,
    counter-clockwise, in degrees. 0 indicates no rotation.
  - [image_blend](image_blend "wikilink") - Blending
    [color](color "wikilink") of the sprite. Black creates a silhouette,
    white preserves the original image.
  - [image_alpha](image_alpha "wikilink") - Alpha transparency of the
    sprite. Values between 0.0 (fully transparent) and 1.0 (fully
    opaque).

<!-- end list -->

  - [sprite_height](sprite_height "wikilink")
  - [sprite_width](sprite_width "wikilink")
  - [sprite_xoffset](sprite_xoffset "wikilink")
  - [sprite_yoffset](sprite_yoffset "wikilink")

<!-- end list -->

  - [direction](direction "wikilink")
  - [speed](speed "wikilink")
  - [hspeed](hspeed "wikilink")
  - [vspeed](vspeed "wikilink")
  - [friction](friction "wikilink")
  - [gravity](gravity "wikilink")
  - [gravity_direction](gravity_direction "wikilink")

<!-- end list -->

  - [object_index](object_index "wikilink")
  - [solid](solid "wikilink")
  - [visible](visible "wikilink")
  - [depth](depth "wikilink")

<!-- end list -->

  - [Path index](Path_index "wikilink")
  - [Path position](Path_position "wikilink")
  - [Path scale](Path_scale "wikilink")
  - [Persistent](Persistent "wikilink")

<!-- end list -->

  - [xprevious](xprevious "wikilink")
  - [yprevious](yprevious "wikilink")
  - [xstart](xstart "wikilink")
  - [ystart](ystart "wikilink")

<references>

\[3\]

</references>

1.
2.
3.  Read-only variables. The value may change or vary, but objects and
    instances cannot directly alter their value.