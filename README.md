# Xmas Space Delivery (demo, v23)

Play: https://jonas-bots.github.io/xmas-space-play/

Godot 4.7 single-threaded web build. Source is private.

v23: top-down (kingzonas's call). Still 3D, but everything plays on one flat plane seen from a fixed
three-quarter angle (50 deg down, 45 deg round). No view switching, no lifting. Get in the cannon
(F, click the ship, or CANNON), point at the plane to aim (A / D or W / S fine-aim), click or Space to
fire. Drag rocks and portals across the plane; Q / E rewind and fast-forward time; wheel zooms.

v22: the final level is now Rock-it science (kingzonas's sketch, corrected): the "meteor" is an
asteroid you drag. It starts in the way; drag it along the dotted line onto the ghost spot and its
pull bends the shot through the last ring onto the tree. The scripted meteor is gone.

v21: new final level, Meteor shower (from kingzonas's sketch): a giant black hole bends the shot up
through a flat ring, past a falling meteor (wait for the dots to go green) and round a heavy rock.
A full run now takes about 4 minutes: Ring-a-ding merged into Fire!, Hoop run cut, shorter tutorial
text and quicker transitions. 7 levels: 4 training + 3 deliveries. Old level progress resets once.

v20: you aim and fire only from cannon mode (F, click the ship, or the CANNON button); portals
work from both faces; objects can no longer be turned (move them instead); Portal pals redesigned.

v19: one fixed cannon power (aim is direction only), levels re-tuned for it, phone controls for
lifting / turning items, tutorial progress saved, general cleanup.

v18: the five training levels are hands-on: each tip waits until you actually do it (aim, move,
lift, turn a portal, switch view, rewind...), and the tip box disappears once training is done.

v17: Mission Control interface (default). Alternate themes stay reachable via Options > Interface or
`?ui=1` (Mission Control, default), `?ui=2` (Advent Calendar), `?ui=3` (Comic Route).
Esc / P = pause. Settings and progress are saved in your browser.
"Special Delivery" on the title screen is a placeholder working title.

F (or click the ship) climbs into the cannon: the mouse aims (the dotted line turns green when the shot will land),
click or Space fires; F / Esc gets you out. Through the golden rings, then onto the tree. Drag asteroids / portals
(hold RMB too to lift), 1/2/3 or Tab switch views, hold Q to slow and rewind time, E to speed up. F during a flight
skips the follow cam. Gravity only inside each glowing field.

Credits: planet textures for Saturn + rings, Uranus, Neptune, Earth and Venus clouds by
Solar System Scope (CC BY 4.0); other planet maps and the Moon: NASA (public domain).
Models: Modelr. Fonts: SIL OFL 1.1 / Apache 2.0 (see in-game credits). Design: kingzonas. Engine: Godot.
