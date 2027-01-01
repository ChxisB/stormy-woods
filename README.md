# Stormy Woods

A cabin in the trees, at night, in a storm.

![Stormy Woods](.github/picture.jpg)

A demo project for the Orblit engine. It needs Orblit 2.9.0 or later. Open this
folder in Orblit and press Play. It starts with a camera flight.

| Key | Does |
| --- | --- |
| Tab | Switches between the flight and walking |
| W A S D | Walk |
| Shift, Space, C | Run, jump, crouch |
| Esc | While walking, goes back to the flight. Otherwise quits |

## The editor and Play

The editor shows the cabin, the things round it, the pool, some rocks and a few
tall pines. It does not show the hills, the forest or the undergrowth. Graphs
make those as the scene starts. Press Play to see them. The storm starts on Play
too.

## Main nodes

| Node | What it does |
| --- | --- |
| Sky | The time of day, cloud, rain and lightning |
| Wind | Its speed and gusts move the trees, grass and rain |
| Ground | The hills, their paint, the grass and where the trees stand |
| Land | Builds the hills. Its `land` metadata holds the seed |
| Pond | The pool in front of the cabin |
| Cabin, CabinBody | The cabin and what you bump into |
| Hero0 to Hero8 | The tall pines near the cabin |
| Sow | Holds the rules for plants and rocks in its `sow` metadata |
| Forest | Draws the trees. Full ones near the camera, flat cards far off |
| Gale | Moves leaves, spray and rain with the wind |
| Storm | Runs the weather, lightning, sound and the figures |
| Player | The walker |
| Film | The camera flight. Each child of Shots is one view |
| Grain | Film grain and dark corners |

## The graphs

A graph is a `.ograph` file. Open it from the FileSystem dock. On Play, three of
them start in this order.

1. `land.ograph` on Land raises hills from the seed. It levels a clearing for
   the cabin, paints the ground and picks where the trees go.
2. `woods.ograph` on Storm sets the weather and removes the foam round the pool.
   It clears trees from the cabin, then calls on Sow and Forest. While the scene
   runs, it times the lightning, thunder and footsteps. It moves the chair and
   the figures, and watches for N.
3. `film.ograph` on Film lifts the walker and the shots onto the land. Then it
   flies from shot to shot. Tab and Esc move between flight and walking.

Three more graphs help Storm.

- `sower.ograph` on Sow places plants and rocks by slope and in patches.
- `forest.ograph` on Forest draws the forest. It keeps the full trees round the
  camera as it moves.
- `gale.ograph` on Gale carries leaves, spray and rain on the wind each frame.

## What to change first

- **Seed.** Select Land, open Metadata, then `land`, and change `seed`. You get
  new hills and a new forest. The cabin's clearing stays level. N does the same
  while playing.
- **Weather.** Select Storm. Its `weather` metadata is a SkyWeather, so try
  another preset. The `sky` entry in its `layout` metadata is applied on top.
  Change cloud, fog and lightning there. The time of day is on Sky.
- **Wind.** Select Wind and change `speed` or `gustiness`.
- **Camera shots.** Move a child of Film/Shots. Its height is metres above the
  ground. It turns to face the point in its `at` metadata. Its field of view is
  under `fov` in Storm's `layout`. The flight follows the order of the list.
- **Where walking starts.** Move Player.

## Use it as a base

- **Start walking.** Open `film.ograph`. The last step of `_start` calls `walk`
  with `false`. Set it to `true`. Tab and Esc still reach the flight.
- **Keep only the land.** Delete every top node except Sky, Wind, Ground, Land,
  Player, Film and Grain. The hills and paint stay. The cabin, forest, plants
  and storm sounds go.

## Known limits

- Orblit cannot swap scattered trees for simpler ones far off. The forest graph
  draws them instead.
- Orblit's rain drops are all one size. The scene swaps in its own rain shader.
- Orblit's lightning casts no shadow. The scene adds a light that does.
- Water whitens its own edge. The storm graph edits the water shader to stop it.
- Environment has no film grain or dark corners. A canvas shader draws them.
- SkyCycle overwrites the Environment's exposure, depth fog and ambient light.
- A ground slot does not notice a noise texture that arrives late. The land
  graph sets the slots again. Without that the ground can stay grey.
- The editor warns that DeviceSampler reads no input. Walking still works.

## What of Orblit it shows

| Feature | Here |
| --- | --- |
| `WorldGenerator` | Hills from a seed. N grows a new forest |
| `Ground3D` | The hills, the clearing, the banks of rock and the muddy path |
| `GroundPalette` | Forest floor, rock, mud and fallen leaves, with rain puddles |
| `GroundProp` | Places the forest, and draws the undergrowth |
| `GroundGrass` | Grass that bends in the wind |
| `TreeMesh3D` | Leafy and bare trees grown as the level loads. The tree cards are baked from it |
| `MultiMeshInstance3D` | The forest: full trees near the camera, cards beyond |
| `Water3D` | The pool before the cabin, with ripples and screen reflections |
| `GPUParticles3D` | Blown leaves and spray, water off the eaves and rain rings on the pool |
| `GPUParticlesCollisionBox3D` | Stops the blown things at the cabin |
| `SkyCycle` | A midnight storm: cloud, rain, wet ground, lightning and thunder |
| `SkyCycle.clouds_enabled` | Low, thick storm cloud, lit from inside by each strike |
| `SkyWeather` | The storm preset |
| `Wind3D` | Gusts that move trees, grass, rain and the hanging figures |
| `Shader` | Rain streaks of many sizes, tree cards, film grain and darkened corners |
| `DirectionalLight3D.shadow_enabled` | A cold moon, and a flash on each strike that casts shadows |
| `OmniLight3D.shadow_enabled` | The one weak lamp in the cabin |
| `Environment.fog_enabled` | Lit mist that the trees and the cabin stand against |
| `FogVolume` | Wisps lying low between the trunks |
| `Environment.volumetric_fog_enabled` | Air that catches the lamp and the lightning |
| `Environment.glow_enabled` | Glow round the lamp and the bolts |
| `Environment.adjustment_enabled` | A cold grade |
| `AudioStreamPlayer3D` | Creaks from the old timber |
| `CameraDirector3D` | The camera flight |
| `VirtualCamera3D` | Its shots |
| `FirstPersonController3D` | Walking, with footsteps |

Licence: see `LICENSE.md`.
