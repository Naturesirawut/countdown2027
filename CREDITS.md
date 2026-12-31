# Credits

## Character models
- **Nature, Bell** (`blender/nature.blend`, `blender/bell.blend`): base body, face shapes, skeleton, skin weights and skin-region mask images from the MakeHuman base mesh and MPFB data (CC0 1.0), loaded through the Blender add-on MPFB 2.0.18 (code GPL-3.0; only used as a tool, not shipped). Skin, eye and hair textures are painted by our own scripts; no photographs are used in them. https://static.makehumancommunity.org/mpfb.html
- The cartoon heads, faces and hair used in the game (`blender/nature-toon.blend`, `blender/bell-toon.blend`) are our own, made with `blender/scripts/toon.py`; bodies and skeleton still come from the base above.
- Clothes, hair, textures, animations, and the whole of **ก๋วย** (`blender/cat.blend`) were made for this project with the scripts in `blender/scripts/`. No photos are used as textures.

## Fuji and wish scenes
- Mountain, terrain, pagoda, inns, pier, torii, lanterns, boats, tree shapes and the painted Fuji texture were made for this project with `blender/scripts/` (lake.py, shore.py, trees.py).
- Surface textures from Poly Haven (CC0 1.0), https://polyhaven.com, resized and recompressed with `scripts/env-textures.mjs`: **snow_02, gravel_floor_02, weathered_brown_planks, grey_roof_tiles, rock_boulder_dry, pine_bark**, and the twig images of the models **pine_tree_01** and **fir_tree_01** (images only).

## Lobby
- The room, furniture, plants, door, cat things and its textures (oak floor, plaster, fabric, rugs, the view outside) were made and painted for this project with `blender/scripts/room.py`. No downloaded assets or photos.

## Tromsø
- Harbour, houses, cathedral, bridge, cable car, spruces, summit and mountains were made for this project with `blender/scripts/tromso.py`; the aurora is our own shader. No new downloads: the snow, wood, stone and gravel surfaces are the Poly Haven (CC0) textures listed above.

## Phu Thap Boek
- Terraced ridge, mountain layers, tents, mookata, huts, fences, cabbages, flowers, grass and cherry trees were made for this project with `blender/scripts/phutub.py`; the sky and sea of mist are our own shaders. No new downloads: the gravel, wood and stone surfaces are the Poly Haven (CC0) textures listed above.

## Theme park (scene 2)
- Castle, main street shops, headband stall, popcorn cart, carousel and horses, big wheel, coaster, trees and balloons are our own designs, made for this project with `blender/scripts/disney.py`. No logos, mascots, characters or buildings from any real park. No new downloads: the roof, stone and wood surfaces are the Poly Haven (CC0) textures listed above; sky, wet street and fireworks are our own shaders.

## Movie park (scene 1)
- Globe fountain with its film-strip ring, studio-town buildings, entrance and exit arches, soundstages, water tower, coaster and train, swing ride, drop tower, snack carts, palms and street props are our own designs, made for this project with `blender/scripts/usj.py`. No logo, lettering, mascot, character or building from any real park; the signs are our own Thai wording. No new downloads: the roof, stone and wood surfaces are the Poly Haven (CC0) textures listed above; sky, paving, glass and water are our own shaders.

## Tools and libraries used for the models
- glTF Transform (`@gltf-transform/cli` 4.5.1, MIT): compresses the models.
- three.js (MIT), including its bundled meshoptimizer decoder (MIT).
