In computer science in general, the word "[Plugin](Plugin "wikilink")"
refers to a software extension which is removable. Between
[LateralGM](LateralGM "wikilink") and [ENIGMA](ENIGMA "wikilink"), there
are a number of places for plugins.

1.  [LateralGM's plugin interface](LateralGM:Plugins "wikilink")
    supports resource, functionality, and UI extensions.
2.  ENIGMA supports various [extensions](extensions "wikilink") akin to
    plugins.
3.  ENIGMA itself is a plugin in LateralGM. The rest of this article
    will explain this connection.

## ENIGMA Plugin

To keep the [LateralGM](LateralGM "wikilink") and
[ENIGMA](ENIGMA "wikilink") projects modular and separate (not to
mention, the fact that they are written in completely different
languages), ENIGMA acts as a kind of [plugin](plugin "wikilink") to
LateralGM, in [library](DLL "wikilink") form (so/dll/dylib). LGM doesn't
naturally search for and call dlls, so to facilitate this transaction, a
third program, the LGM ENIGMA Plugin, often just shortened to **The
Plugin**, was created to provide a java hook for LGM and to execute
routines in ENIGMA where desirable. The Plugin usually resides in
trunk/plugins/enigma.jar, and the source code resides in
trunk/pluginsource/.

## Primary Functions

The first and foremost function of The Plugin is, of course, to call the
[ENIGMA Compiler](ENIGMA_Compiler "wikilink") when the user wishes to
compile. However, *compiler* is a foreign concept to LateralGM, so The
Plugin provides a hook into LGM which causes a new menu to appear,
called ENIGMA, which would otherwise not be there. This provides a
number of menu options for interacting with the ENIGMA library, such as
[Run](Run "wikilink") and [Compile](Compile "wikilink").

An additional function of the Plugin is to handle building ENIGMA's
binaries for the current platform. In order to do this, it must first
locate and call the [toolchain
executables](toolchain_executables "wikilink") primarily accessed
through a call to [make](make "wikilink").

Other LGM interface functions include changing the [MDI](MDI "wikilink")
background, adding [Syntax Check](Syntax_Check "wikilink") buttons to
script frames, and adding an [Enigma
Settings](Enigma_Settings "wikilink") node to the tree.

Some less visible functions including providing a JNI-compatible
[backend](backend "wikilink") for ENIGMA, which it populates from the
LGM backend, as well as updating the set of available keywords that LGM
syntax-highlights and content-assists.

For a detailed specification of how the Plugin does this, see the
[EnigmaDriver](EnigmaDriver "wikilink") page, which is based on the more
broad [ENIGMA-IDE interface](ENIGMA-IDE_interface "wikilink")
specification.

## Building

As the functionality or aspects behind the functionality changes, The
Plugin often needs to change, and then will require rebuilding. Usually
different versions of The Plugin are interchangeable, so oftentimes you
may continue using an older build, or you may update with a newer build
while keeping an older version of LGM/ENIGMA. This is not highly
recommended, as incompatibilities tend to arise, *especially* between
The Plugin and ENIGMA, so usually it is best to keep the versions of
ENIGMA and The Plugin in sync. Since building is usually done by a
developer, and such a person usually has an arsenal of developer tools
at their disposal, the task hasn't been extended into easier venues,
such as **make**. As such, [instructions](Plugin:Building "wikilink")
are available for the purpose.