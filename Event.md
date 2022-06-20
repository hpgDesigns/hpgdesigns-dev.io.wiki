![EventSelector.png](EventSelector.png "EventSelector.png")

In event-oriented scripting languages, and in ENIGMA,
[events](event "wikilink") are functions that are invoked when certain
circumstances are met. For instance, in ENIGMA, an event can be invoked
when a certain key is pressed. Events are shared with each
[instance](instance "wikilink") of a given [object](object "wikilink").
In [LateralGM](LateralGM "wikilink"), they are presented visually in a
tree view in the object editor dialog. Each event has an icon
representing its [type](#event_types "wikilink"). From there, events can
be added or removed, and users can add separate code to each of them.

## Event types

For extensibility reasons, events in ENIGMA are stored and loaded from
the file [events.res](events.res "wikilink"). It is there that you can
find a detailed listing of each offered event.

The events, however, do fall into a small set of generic categories:

  - Instance create and destroy event
  - [Input](Input_mechanism "wikilink")-related events: Keyboard, mouse,
    controller, etc.
  - Interaction events; [Collision](Collision_Systems "wikilink")
    events, boundary events, etc.
  - Control events: [Step](Step "wikilink") events, timer events, \&c.