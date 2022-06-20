In computer science, compilation is the process of transforming source
code written in a programming language into another. The target language
often has a binary form known as object code; translating to this object
code is usually what is implied by the word
[compile](compile "wikilink").

ENIGMA utilizes two layers of compilation. The first layer can only be
aptly referred to as the [ENIGMA compiler](ENIGMA_compiler "wikilink").
Its responsibility is to compile ENIGMA's language,
[EDL](EDL "wikilink"), into [C++](C++ "wikilink").

From there begins phase two, in which a well-developed compiler
translates the C++ to object code (Compilation in the traditional
sense). Our compiler of choice is the [GCC](GCC "wikilink").

Once you have [developed your
game](Tutorial:Making_your_first_game "wikilink"), ENIGMA can compile it
into a ready-to-run executable by simply clicking ENIGMA \> Compile and
selecting a filename and location to compile your game to. Compilation
options (such as the [target platform](target_platform "wikilink")) can
be changed in the [Enigma Settings](Enigma_Settings "wikilink"), found
by either double clicking Enigma Settings in the tree or by clicking
ENIGMA \> Settings.