# retro-games-cdn

Split game ROM parts for the Lemuroid app factory, delivered via jsDelivr.

Each game lives under `<system>/<game>/` as `manifest.json` + `<file>.partNNN`.
The Android app downloads all parts and merges them back into the original ROM.

Delivered via: `https://cdn.jsdelivr.net/gh/Th3CracKed/retro-games-cdn@<ref>/<system>/<game>/manifest.json`
