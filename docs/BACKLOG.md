# Split Level (N18): backlog

Updated 2026-12-30. BC decides the order.

## 0.4.2 Every door fits: released 2026-12-30

BC, 2026-12-30: "Camera is much better, found that I can't get through the skinny doors."

- Rooms where every door has its own size could squeeze a door near a corner to 1.9 or 2.0 feet. The player is 2 feet wide. Now no door is under 2.4 feet, and a door without room for that keeps its normal 2.67 feet.
- An old save with a door that is too narrow opens it to 2.4 feet.
- The door test now walks through every doorway. It used to stop in front of the closed door.
- Skinny doors of 2.4 and 2.5 feet stay. Coming in at a slant can still catch on the frame.

## 0.4.1 Calmer camera and better movement: released 2026-12-30

BC, 2026-12-30: "take some time to optimize the camera and movement. touch controls and right stick trying to move the camera around, moves the camera around way too fast and it makes it hard to play".

- Touch look: a drag across half of a 16:9 screen turns about 90 degrees. It was 202. A steady tap does not move the view.
- Right stick: slower, gentle on small pushes, and a turn eases in. It answers from a 12 percent push. It was 30.
- Walking: 5 feet a second. It was 4. A small push walks slowly, and it starts and stops quickly.
- The touch stick follows the thumb past its rim, so turning back answers at once.
- Look speed keeps its five steps. The mouse is as before.
- A new game starts in line with the stairs. Straight ahead goes up to the den. Before, the post between the two flights was in the way.

## 0.4.0 The real look: released 2026-12-30

Version 0.4.0, Android code 4, kit 1.35.1. BC, 2026-12-30: "dont add anything else to this relesae, its been long enough, want to relase it and play".

### In the build

- Early evening light and soft contact shadows, with a small dark contact under every foot. No real-time shadows.
- New oak floors, wall, fireplace tile, rug and two paintings.
- Real trim, doors, stair posts, iron bars, cabinets with nickel handles, appliances, bath pieces, fireplace and ceiling fan.
- Furniture in the true house and the door rooms. Full near the front door, fewer and stranger pieces deeper.
- Furniture that changes out of view, with 11 wrong versions. The first rooms and the cat's calm rooms never change. Gentle rooms leaves the scary ones out.
- A new black cat and a new view on the start screen.
- Landscape only with the turn card (BC, 2026-12-17, "Yes, as listed", `STANDARDS_OVERRIDES.md` row 2, G6.18).
- Browser saves of the game's own (BC, 2026-12-29, "put it in staging for the other games and release on their next release"). With the game in two tabs the newer one plays, and old saves move over by themselves.
- The Android memory leak fix. The live 0.3.0 leaks about 11 MB of memory a second at Picture Low or Medium (3D MSAA with a render scale under 1). Found 2026-12-30.

### Still open after the release

- Glass (BC, 2026-12-30: "add the glass and lamp fixes to the backlog"). Up close, window and door glass is a flat blue sheet that can fill the whole view. Give it some depth: a soft dusk gradient, a faint reflection or a closed shutter. Still no view outside.
- Door glass edges. The glass in one open door showed jagged edges on the Odin 3.
- Lamp glow. The lamp gives the den wall and the painting a slightly green glow on the Odin 3. It should be warm.
- A mid-range phone and an unfolded phone in the hand.
- Meshy pieces that are not in the game yet: the 20 odd pieces of 2026-12-29, desk, bar stool, office chair, snake plant, fruit bowl and laundry basket.

### BC's picks and how it was made

- BC's picks (2026-12-29, 10:11 PM, https://bclark10121-cloud.github.io/bc-decisions/2026-12-29-split-level-real-look/): Light Early evening. Furniture Cozy traditional. Entry and stairs Clean.
- Pieces for Meshy (Claude's list): sectional, ottoman, armchair, side table, table lamp, leafy plant, blanket basket, glass front cabinet, dining table and dining chair. The dining room shows through the railing, so three of its pieces come now. Rug, pictures, fan and all trim are built in code.
- BC, 2026-12-29, 10:31 PM: "Let's make all the images before adding any to the game". 10:32 PM: "Use the highest quality in meshy".
- BC, 2026-12-29, 10:46 PM: "let's not do hight quality again, phone and android tablet or basic laptop is the goal". This replaces the 10:32 PM line. From now on (Claude's settings): Meshy Standard resolution and a 2K texture. The ten 4K models stay as sources for light copies.
- Done 2026-12-29: all ten furniture pieces are colored 3D models in BC's Meshy workspace. Meshy 7.5 Flagship, High Detail, Ultra 4K, Pose None, Image Enhancement on, licence Private, then an 8K texture with PBR maps from the same picture. 25 plus 15 credits each. A first batch at 2K cost 250 more and is not used.
- Made 2026-12-29: rug, two paintings, two oak floors, fireplace tile and wall, all 1,024 pixels or less, in `art_src/nb/v040/ready/` (`tools/make_surfaces_v040.py`).
- BC said yes to the rug, paintings and surfaces (2026-12-29, 10:51 PM).
- BC, 10:52 PM: "Do we need more meshy for this game? If so, do that first before I go back to my laptop", "Add more for weird rooms", "Add 20". Made that night: 34 more pieces, 14 for the rest of the house and 20 weird ones. Pictures: https://bclark10121-cloud.github.io/bc-decisions/2026-12-29-split-level-more-furniture/ (sources in `art_src/nb/v040/pieces2/`).
- How they were made: Meshy 7.5, Standard, Add Low-Poly with Fewer faces, Texture on at 2K, Image Enhancement on, licence Private, 40 credits each. Each piece has a colored full model (the bar stool is 977,350 triangles) and a gray low-poly copy with a normal map (2,722 triangles). They line up, so bake the color onto the low-poly copy in Blender. The first ten pieces have no low-poly copy: reduce those in Blender.
- Furniture must keep every door reachable (DOORS check) and pass the privacy gate.
- BC, 2026-12-30: "the cabinets and cat need to go through meshy as well. they look bad right now". Four cabinet pieces (door base, drawer base, tall wall, short wall) and one sitting cat from three views. Pictures in `art_src/nb/v040/pieces3/`. Meshy 7.5 Standard, 2K texture, private, 30 credits each.
- BC, 2026-12-30: "also review other areas that could go through meshy for this game, seems like other areas need improvment as well". Review given in chat the same day. BC picks.
- BC, 2026-12-30: "yes, make all four groups and download everything". Made: fridge, range, microwave, sink, dryer, bathtub, vanity, fireplace, ceiling fan, pendant, inside door, front door, door knob, newel post, iron bar. Meshy 7.5 Standard, 2K, private, 30 credits each, 450 in all. Pictures in `art_src/nb/v040/pieces4/`. Those 15 plus the toilet, washer and chandelier are downloaded to `games/split-level-out/meshy_house/` (not in git).
- BC, 2026-12-30: "make more weird changing furniture as well, it can get scary, forget that rule". Pillar 1 "Eerie but safe" is off. Changing furniture (Claude's design): each piece has a plain version and a wrong version of the same size in the same spot. It swaps while you look away. Pictures in `art_src/nb/v040/changing/`.
- Changing furniture made 2026-12-30: 11 wrong versions (armchair with hands, bowed lamp, spider side table, crouching chair, cabinet with hands, covered shape in the bed, grinning dresser, bookcase mouth, finger plant, spider chandelier, root table). 30 credits each, 330 in all. In `games/split-level-out/meshy_changing/`. The sofa has no wrong version: it turns to face the wall. Their plain partners and the dining table and guest bed are in `games/split-level-out/meshy_rooms/`. Still only in Meshy: the 20 odd pieces of 2026-12-29, desk, bar stool, office chair, snake plant, fruit bowl, laundry basket.
- Tested on an Odin 3 (2026-12-30, debug build, evening light, no furniture yet): 120 frames a second in the den, stairs, kitchen and doors 12 to 100, soft shadows on or off. It is a fast device, so this does not prove a mid-range phone.
- Tested again on the Odin 3 with the furniture, new cat and kit 1.35.1 (2026-12-30, debug build, evening light). This was before the wrong versions, the foot shadows and the new start screen: 120 frames a second in the den, stairs, kitchen, dining room, cat room and doors 12 to 100. A new room builds in 4 to 11 ms. Textures take 108 MB. Graphics memory stayed flat at 130 MB while standing still for 20 seconds, so the Android memory leak does not show in this build. Not yet tried on a mid-range phone.
- The seven den models are downloaded (2026-12-30). The big originals stay out of git in `games/split-level-out/meshy_den/` because GitHub refuses files over 100 MB. Light copies go in `models/furniture/`.

## Done

- 2026-12-30: 0.4.2 Every door fits shipped (see above).
- 2026-12-30: 0.4.1 Calmer camera shipped (see above).
- 2026-12-30: 0.4.0 The real look shipped (see above).
- 2026-11-25: 0.3.0 Weirder shipped. Bands 2 to 4 with 44 changes, four made rooms plus dining and closet, 20 keepsakes, the room book, daily goals, Gentle rooms, four achievements, the door-and-cat icon, the Space Mono title and tagline, the upright start screen framing.
- 2026-11-22: reference review, name check, MVP plan, brief and house reference written. 45 of BC's photos of the upper level saved to `photos/raw/` (private).
- 2026-11-22, 5:45 PM: 0.2.0 The look shipped. Photo textures on every room, warmer light, room sound and footsteps, the black cat with Here Kitty and Nine Lives, the new start screen of the landing, music.
- 2026-11-22, 3:10 PM: 0.1.0 The doors shipped. Gray box of the true upper level, first-person walk, doors onto new rooms, bands Home and Off with six changes, the door count, saves at every door.
- 2026-11-22, 1:45 PM: plan and brief v2 after BC's notes. Doors and weirder rooms replace the lap rule. Name Split Level. The cat is in. Endless.

## Now

1. BC's notes on 0.4 (what still looks fake, which scares work, what is too much).
2. The glass and lamp fixes (listed under 0.4.0, still open).
3. Melted and stacked furniture (idea 12).
4. The lower level (needs BC's lower level photos).
5. Kit fix to propose for `common/`: the toast note stays 0 x 0 and draws off screen. Split Level works around it in `main.gd`. The fix touches every game.

## Asked for by BC, not built yet

- B1. Mirror his home (2026-11-22). The first rooms are his house. Upper level in since 0.2.0.
- B2. New rooms behind every door, weirder and weirder (2026-11-22, 1:36 PM).
- B3. Endless. The record is the deepest door (2026-11-22, 1:39 PM).
- B4. A different room when you go back through a door (2026-11-22, 1:39 PM).
- B5. Keep the black cat (2026-11-22, 1:36 PM). In since 0.2.0.
- B6. Bare rooms first (2026-11-22). Ended 2026-12-29: furniture comes in with 0.4 (see B8).
- B7. Lower level rooms. Waiting on his photos ("lower level later").

- B8. A full visual redo (2026-12-29, 10:01 PM: "Everything needs work in that game visually"). Picks the same night: the look Real house, furniture Lived in (full near the front door, fewer and stranger pieces deeper), pieces Similar but not exact, first release Foyer, stairs and den. Built in 0.4.0.

## Ideas to choose from (BC picks by number)

1. Band 5 Elsewhere. Past door 60 the house thins out into halls with no end, still in its own oak and greige.
2. The lower level rooms in the pool: den, bedroom, bath, garage, screened porch.
3. The instant camera from N15. Photograph a room to keep it in the room book as your own picture.
4. A front door now and then. Walk out to end the run on a calm note, or keep going.
5. The house of the day. One seed a day, the same rooms for everyone who plays.
6. More 2018 rooms: the old kitchen floor, the old paint.
7. Furnished rooms. Plain stand-in furniture in the real spots, then in the wrong ones. Built in 0.4.0.
8. Night doors. The same rooms with the lamps on and the shutters dark.
9. The cat leads. Follow her through three doors for a rare room.
10. A change editor in the debug menu so BC writes his own weird rooms.
11. N15's office as a second set of shells, reached from deep in the house.
12. Melted and stacked furniture (BC said yes to adding it, 2026-12-30). Deeper rooms hold pieces made wrong on purpose: a chair half sunk into a wall, two pieces grown into one, chairs and tables stacked to the ceiling. Every door, the cat and the keepsakes stay reachable. Gentle rooms leaves the scary ones out.

## From the 0.3.0 review (notes, BC picks)

- A brightness check across many seeds, not only the sample rooms in the look checks.
- Doors on the ceiling are flat trim that never opens. Some players may try to reach them.
- Three changes almost never come up (bath fireplace, laundry dining, closet stairs, about 4 in 5,000 doors).
- Gentle rooms filters the band picks only. A forced pick from Tester tools can skip it.

## Later

- Phone 3D scans of one room as a test against the built rooms.
- Windows build (when the standard for it is in force).

## Not planned (they break the pillars)

- Creatures, chases or a way to lose. Scary furniture is in (BC, 2026-12-30: "it can get scary, forget that rule", then "Furniture scares only").
- Views of the street, the yard or the neighbors' homes.
- Any person's likeness, name or family picture.

## Decisions from BC

- 2026-12-30: "Its actually ok, if furniture gets weird and goes into the celing or walls and ok if it merges with others. I think we keep it for right now". Then "back rooms games have this". The clipping stays, and so does the shape under the sheet on the bed. Doors, the cat and keepsakes stay reachable.

- 2026-11-17: recreate his own real home. Public builds with personal items blurred first.
- 2026-11-22, 1:02 PM: eerie but safe. A new public name. Its own game.
- 2026-11-22, 1:07 PM: listing photos on the walls (see judgment call 1 in `PLAN.md`). Bare rooms first. Foyer, den and kitchen first.
- 2026-11-22, 1:08 to 1:17 PM: sent his own photos of the upper level, room by room.
- 2026-11-22, 1:18 PM: "lower level later, you can start now".
- 2026-11-22, 1:36 PM: "I want to find new rooms as I open doors and they keep getting weirder. the inital few rooms are my house, but they keep changing as new doors are opening." "Split Level is a good name". "Keep the black cat". "you can use any of the photos from zillow or what i uploaded".
- 2026-11-22, 1:41 PM: "yes move forward with your best judgement". Brief v2 approved.
- 2026-11-22, 3:45 PM: "move on to next release". 0.2 The look started.
- 2026-11-22, 5:26 PM: "the hum is fine". Room tone and fridge loops off the kit player (override 1).
- 2026-11-22, 5:55 PM: "move to the next release". 0.3 Weirder started.
- 2026-11-22, 7:48 PM: "Move forward using your best judgement". The Recommended look and sound picks are in.
- 2026-11-22, 9:05 PM: stopping point. 0.3 built, release next time.
- 2026-11-22, 1:39 PM: endless only. A different room when going back through a door.
