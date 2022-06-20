[Code::Blocks](Code::Blocks "wikilink") is the C++
[IDE](Integrated_development_environment "wikilink") of choice for
[Josh](User:JoshDreamland "wikilink") and
[Robert](User:RobertBColton "wikilink") as well as a few other
developers. It offers a variety of features to make code authoring and
navigation simpler. The
[repository](Revision_control#Repository "wikilink") contains
Code::Blocks project files for both the engine and the compiler. Each
contains [\#Build targets](#Build_targets "wikilink") for various
circumstances.

## Build targets

Code::Blocks provides a system that allows users to specify different
compile options and sets of sources to be compiled, placing each list
under a different plain-English label. These labels are called **build
targets**. For example, the [ENIGMA
compiler](ENIGMA_compiler "wikilink") build targets include "Build",
which compiles the DLL, and "StandAlone", which, of course, compiles a
stand-alone executable that can be run from a console for debugging. The
[ENIGMA engine](ENIGMA_engine "wikilink") file, in contrast, contains a
target for each platform on which it can be compiled.

## Compiler issues

Code::Blocks, for some reason or another, offers an installer that will
place [MinGW](MinGW "wikilink") in the Program Files folder on Windows.
This is a rotten idea, as having a folder called "Program Files" was a
rotten idea in the first place considering the pathetic state of the
Windows shell. That said, [MinGW Make](MinGW#Make "wikilink") has issues
compiling ENIGMA from the Code::Blocks directory. It seems to be unable
to make calls to its own [toolchain
executables](toolchain_executables "wikilink") due to the space in the
URI.