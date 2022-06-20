In [Game Maker](Game_Maker "wikilink") and [ENIGMA](ENIGMA "wikilink"),
a [step](step "wikilink") is an event execution cycle performed each
frame. The number of steps occurring every second is defined as the
[room_speed](room_speed "wikilink"). The default room speed is 30. This
means that by default, a step is executed every 1/30 of a second. The
screen is also redrawn each step.

Every step, certain [variables](variable "wikilink") are updated,
[objects](object "wikilink") are moved according to their speed and
direction, and then the relevant [events](events "wikilink") for objects
are performed. Around the Draw event (one of the last events), the game
screen is redrawn with all the newly calculated positions and animation
subimages and/or custom drawing. A few more events (such as the End
Step) are performed, and some final calculations are made. Then that
step finishes.

This whole cycle continues to repeat from game start to game end.