Cross Platform means that a piece of software works across multiple
[Computing platforms](http://en.wikipedia.org/wiki/Computing_platform).
In other words, a software which is cross-platform would be able to
function on [Windows](Windows "wikilink") and [Mac](Mac "wikilink"), and
possibly even [Linux](Linux "wikilink"). In the
[ENIGMA](ENIGMA "wikilink") world, we strive to support every possible
platform that we can, not just limiting ourselves to Computer platforms,
but also to mobile devices and game consoles, as well as other embedded
devices. Here is a general list of the components of ENIGMA and their
supported platforms:

## [LateralGM](LateralGM "wikilink") and the [Plugin](Plugin "wikilink")

Written in the interpreted language [Java](Java "wikilink"), functions
on any Java Virtual Machine. This means that, out of the box, LateralGM
can function on anything with a working JVM. This includes, but is not
limited to:

  - Windows
  - Mac
  - Linux
  - Solaris (untested)

There are some limitations, however. Obviously LateralGM, being an IDE,
requires access to a display unit (a monitor/screen) and an interactive
pointer device (a mouse). LateralGM currently requires access to a
keyboard, and Java 5 or 6. We make several window and filesystem calls
which makes it unable to function as, say, a web application. Currently
LateralGM also does not function from a Windows Network Drive due to
certain filesystem calls, but we're looking into possible ways around
that.

## ENIGMA

Written in [C++](C++ "wikilink"), distributed in source code form,
requiring compilation before use. This means that, in theory, the
compiler could work on anything with a basic filesystem. Currently,
however, we limit ourselves to:

  - Windows
  - Mac
  - Linux

It should not be difficult to port it to other platforms, provided that
the platform has a C++ compiler, and it would be helpful if it also
supported the other [toolchain
executables](toolchain_executables "wikilink").

## Applications

The end product - usually a game. Converted to [C++](C++ "wikilink")
through ENIGMA, compiled for each desired platform via any of: ENIGMA, a
c++ compiler, and/or toolchain executables. The list of supported
application platforms is always growing, limited primarily only by the
target platforms that your selected c++ compiler supports, and the
libraries that your game depends on (such as graphics and audio
libraries). Since they are precompiled for a platform, and then copied
into the platform, they don't need a compiler \*in\* the platform that
you wish to run them on. This means that they can run on a wider range
of platforms than ENIGMA, including, but not limited to:

  - Computers (Windows, Mac, Linux)
  - Mobile devices ([iPhone](iPhone "wikilink"),
    [Android](Android "wikilink"))
  - Game consoles ([Wii](Wii "wikilink"), [PSP](PSP "wikilink"),
    [Nintendo DS](Nintendo_DS "wikilink"), and most jailbroken and
    OS-capable consoles)
  - Embedded devices (provided there's a C++ compiler for it, you could
    probably use ENIGMA to program a programmable toaster oven)