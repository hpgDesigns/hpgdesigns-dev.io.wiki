This article is an overview of developing the LateralGM and wxENIGMA
IDE's and the plugin that helps them communicate with the [main engine
and compiler](ENIGMA:Developing "wikilink"). It is also imperative that
one understand the [IDE plugin
interface](ENIGMA-IDE_interface "wikilink") before attempting
development of any of the IDE projects.

  - [wxENIGMA](wxENIGMA "wikilink")
      - [wxDavinci](wxDavinci "wikilink")
  - [LateralGM](LateralGM "wikilink")
      - [JE](JE "wikilink")
      - [JEIE](JEIE "wikilink")

## Supported Formats

![Apng_assembling.png](Apng_assembling.png "Apng_assembling.png")
ENIGMA has backwards compatibility with all of the [Game
Maker](Game_Maker "wikilink") file formats, as well has implements it's
own [YAML](YAML "wikilink") and [XML](XML "wikilink") versions. The
format's also make use of an image animation format known as
[APNG](APNG "wikilink") which is only used so far in Firefox but is
expected to become very popular.

  - [EGP](EGP "wikilink") ENIGMA Project (xml based)
  - [EGM](EGM "wikilink") ENIGMA Game (yaml based; also supports
    (de)compression)

### Game Maker Formats

All the game maker formats support (de)compression.

  - [GMK](GMK "wikilink")
  - [GM61](GM61 "wikilink")
  - [GM81](GM81 "wikilink")

## See Also

  - [Developing The Plugin](Plugin:Developing "wikilink")
  - [Developing LateralGM](LateralGM:Developing "wikilink")
  - [Developing wxENIGMA](wxENIGMA:Developing "wikilink")
  - [Developing the engine & compiler](ENIGMA:Developing "wikilink")