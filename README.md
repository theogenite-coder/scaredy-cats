# Scaredy Cats

A free classroom noise monitor. Keep the room calm and shy cats come out into a photoreal living room. Get too loud and they bolt.

Try it: https://theogenite-coder.github.io/scaredy-cats/

- Runs entirely in the browser. The microphone becomes one number on the device; nothing is recorded, saved or sent.
- Real A-weighted decibels (IEC 61672 A-curve), with an optional one-point calibration against a phone sound-meter app.
- Short noises don't count. Sustained noise over the goal fills a bucket (faster the louder it is) and quiet drains it, so a dropped book is ignored but a racket trips it in about a second. The room clears after 3 calm seconds.
- Eight cat breeds on three spots, and a lion.
- Any microphone the device sees, Bluetooth included, can be picked in the settings. The space bar pauses while the teacher is talking.

Tested in Chrome. Safari, iPhone and iPad are not tested yet.

## Licence

MIT (see LICENSE), except the cat meow and purr recordings, which keep their Wikimedia Commons licences. Their authors and licences are listed in `docs/sounds/CREDITS.md`.
