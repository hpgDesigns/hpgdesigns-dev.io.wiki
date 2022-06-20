Constants refer to "[variables](variable "wikilink")" that are
accessible everywhere, but whose value cannot change. That is, all
constants are read-only. Because of this, a constant isn't technically a
variable, but it is included with them for completeness and
categorization.

Below is a complete list of constants or pages with lists of constants.

  - [pi](pi "wikilink") and **M_PI** = 3.14...; The mathematical pi
    constant represents the ratio of the circumference of a circle to
    its diameter, and is used in many trigonometric calculations. The
    M_PI constant is specific to ENIGMA.

<!-- end list -->

  - [Boolean](Boolean "wikilink") constants **true** (1) and **false**
    (0) which indicate that a [condition](condition "wikilink") is met
    or not, respectively.

<!-- end list -->

  - [Color](Color "wikilink") constants can be used wherever a color is
    needed, such as arguments to drawing and blending functions. All
    color constants are prefixed with c_, for example c_blue.

<!-- end list -->

  - DLL constants **dll_stdcall** and **dll_cdecl** define the type of
    dll cleanup method, while **ty_real** and **ty_string** define the
    [data types](data_type "wikilink").

<!-- end list -->

  - [File](File "wikilink") constants and [Font](Font "wikilink")
    Alignment constants start with fa_, for example fa_hidden,
    fa_center.

<!-- end list -->

  - [Event](Event "wikilink") constants start with ev_, for example
    ev_alarm.

<!-- end list -->

  - [Particle](Particle "wikilink") constants start with ef_, pt_, and
    ps_.
      - [Effect](Effect "wikilink") constants start with ef_, for
        example ef_cloud.
      - [Particle type](Particle_type "wikilink") constants start with
        pt_, and in fact they also all start with pt_shape_, for
        example pt_shape_circle.
      - [Particle system](Particle_system "wikilink") constants cover a
        variety of constants used in various functions. They all start
        with ps_, for example ps_distr_linear.

<!-- end list -->

  - [Render state](Render_state "wikilink") constants used with d3d
    render mode/state functions

<!-- end list -->

  - [Keyboard](Keyboard_constants "wikilink")

<!-- end list -->

  - [Textures](Texture_constants "wikilink")

<!-- end list -->

  - [Audio](Audio_constants "wikilink") for the audio system

<!-- end list -->

  - [Device](Device_constants "wikilink")

<!-- end list -->

  - [Physics](Physics_variables#Joint_Constants "wikilink") for the
    world of Box2D

<!-- end list -->

  - [Networking](Network_constants "wikilink")

<!-- end list -->

  - [Shader](Shader_constants "wikilink")

Special **[object](object "wikilink")-placeholder** constants:

  - [self](self "wikilink") = -1; Represents this object. Useful for
    referring to the original object while inside a
    [with](with "wikilink") construct.
  - [other](other "wikilink") = -2; Represents the other object in a
    [collision](collision "wikilink") event.
  - [all](all "wikilink") = -3; Represents all objects. Can be used in a
    [with](with "wikilink") construct to execute code on all active
    [instances](instances "wikilink") in the room. Can also be used in
    many functions in place of an object argument.
  - [noone](noone "wikilink") = -4; Represents a [null](null "wikilink")
    object, or that no object or instance is stored.
  - [global](global "wikilink") = -5; Used with [dot
    access](dot_access "wikilink") to globally access a variable. Also
    used as a keyword to define such variables so that dot access is not
    needed.
  - [local](local "wikilink") = -7; Used to allow otherwise
    [scoped](scope "wikilink") variables to continue to exist throughout
    other [events](event "wikilink") of an instance. Otherwise, it is
    used in Game Maker with dot access to refer to variables local to
    the current scope (declared with **var**).

**[Deprecated](Deprecated "wikilink")** constants (see individual pages
for deprecation information and replacements):

  - [Sound effect](Sound_effect "wikilink") constants used with
    [sounds](sound "wikilink") start with se_, for example se_reverb.