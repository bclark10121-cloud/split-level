# Credits

Split Level is an original game. The house, the rooms, the doors and the room changes are built in code from data. The furniture and the cat are models (see below). No personal names here (G1.11).

## Pictures and models

- The oak floors, the wall paint, the fireplace tile, the rug and the two paintings (0.4): pictures made with Google Gemini for this game from words only, then tiled or cut to size with our own tool (`tools/make_surfaces_v040.py`).
- The furniture, the changing furniture (the wrong versions, `models/changing/`), the cabinets and the other house pieces and the black cat (0.4, `models/`): Gemini pictures of our own designs, turned into 3D models with Meshy for this game (private licence), then trimmed and lightened with our own tool (`tools/furniture_light.py`).
- Every other surface comes from the maker's own photos or is made in code. See `art_src/TEXTURES.md`.

## Music

- Start screen: "Comfortable Mystery" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100287), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Found through the Patch.gg library. Changed for this game: the first 2 minutes, with a fade in and out, made quieter to match the game.
- While you walk: "Clean Soul" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1300033), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Found through the Patch.gg library. Changed for this game: the first 3 minutes, with a fade in and out, made quieter to match the game.
- Both are the Recommended picks on the look and sound page and change if BC picks others.

## Sounds

- The door latch, the door close and the menu sounds are made in code for this game (`tools/make_door_sfx.py` and the starter's sound tool).
- The find chime, when you pick up a keepsake, is made in code for this game (`tools/make_find_sfx.py`).

## Fonts and code

- Title font: Space Mono Bold, Copyright 2016 The Space Mono Project Authors, licensed under the SIL Open Font License 1.1 (https://openfontlicense.org). The licence ships with the font as `fonts/OFL-SpaceMono.txt`.
- Godot Engine 4.7.2, MIT licence. https://godotengine.org/license
