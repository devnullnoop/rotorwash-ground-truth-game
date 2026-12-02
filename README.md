# Rotorwash: Ground Truth

[![Highlight reel](media/reel_poster.jpg)](media/rotorwash_ground_truth_reel.mp4)

*Click the image for the highlight reel (2 min 36 s, with sound).*

Helicopter combat over real cities. You defend four US cities, then strike
eight enemy capitals and ports. The terrain, the streets, the bridges, and
the buildings come from public survey data. Free for macOS and Windows.

This is the second Rotorwash. The first one flies a procedural island and
lives at [rotorwash-game](https://github.com/devnullnoop/rotorwash-game).
Both run the same blade-element flight model.

## Story demo: Follow the boxes home

[![Story demo](media/demo_poster.jpg)](media/rotorwash_follow_the_boxes_home.mp4)

*Click the image for the story demo (1 min 35 s, with sound).*

The game has a story in two parts. In part one, enemy forces arrive at
American ports inside shipping containers. You defend the capital, and
nothing there scores. In part two, you launch from a ship and strike the
ports the containers came from. Enemy defences and buildings score.

Every map in the demo is in the download. The story is a work of fiction.

Music in both videos: Heavy Dubstep Bass Drop EDM by Alex Morgan (Pixabay).

## Download and install

Grab the game and at least one city from the
[latest release](../../releases/latest).

1. Unzip the game anywhere.
2. Make a folder named `packs` next to the app (macOS) or next to
   `GroundTruth.exe` (Windows).
3. Unzip each city into it, so it looks like `packs/dc`, `packs/nyc`,
   `packs/moscow`, `packs/tianjin`.
4. Start the game, press Esc, pick the city, restart.

macOS: the app is signed ad hoc, not notarized. Right-click, Open, then Open
again on first run. Windows: SmartScreen warns on first run. Click More info,
then Run anyway.

## Hardware

| | Minimum | Comfortable |
|---|---|---|
| CPU | 4 cores | 6+ cores |
| RAM | 8 GB | 16 GB |
| GPU | Vulkan capable (GTX 1060 / RX 580 class), or any Apple Silicon | GTX 1660 / RX 5600 or better |
| Disk | 1 GB game + 0.5 to 0.7 GB per city | all twelve cities, about 8 GB total; optional DC detail imagery adds 2.5 GB |
| OS | macOS 11 / Windows 10 64-bit | |

Development and testing happen on Apple Silicon. The Windows build comes off
a build server and boots clean there, but it has had less human flight time.
If something is wrong on your machine, open an issue with your GPU model.

## What is in the box

- Four US cities built from USGS 1 m terrain, aerial imagery, and
  OpenStreetMap vectors: Washington DC, New York, Miami, San Francisco.
- Eight enemy maps built from open satellite data. The capitals are Moscow,
  Beijing, Pyongyang, and Tehran. The ports are Petropavlovsk-Kamchatsky,
  Tianjin, Wonsan, and Bandar Abbas.
- A story in two parts. On a US map you defend, and nothing scores. On an
  enemy map, enemy forces and buildings score.
- Ship launches. At the four ports you take off from the deck of an assault
  ship and can land there to rearm.
- Port yards with container stacks and ship-to-shore cranes, and models of
  capital landmarks such as the Ryugyong Hotel and the Azadi Tower.
- A validated blade-element flight model with four assist levels, from full
  realism to a forgiving mode anyone can fly.
- Weapons with a real fire-control HUD: gun with impact pip, rockets with a
  computed impact point, target boxes with range.
- Destruction that stays. Bullets chip buildings voxel by voxel. Rockets
  collapse them. Kills leave burning wrecks for the whole session.
- Fire that behaves like fire. Explosions mushroom, collapse, and feed
  columns of smoke that lean with the wind. Burning buildings carry wide
  fire fronts. The flame and blast shapes are baked from fluid simulations
  and checked against real footage.
- Living streets: traffic that drives, panics near explosions, and avoids
  fires.
- Sensors: night vision, white-hot and black-hot thermal, and an ironbow
  palette. TADS-style zoom in the cockpit.
- A first-person cockpit with live multifunction displays and IHADSS-style
  symbology.
- Synthesized audio, including the speed-of-sound delay on distant
  explosions.

![Potomac bridges](media/shot_potomac.jpg)
![Cockpit](media/shot_cockpit.jpg)
![Thermal over the Mall](media/shot_flir.png)
![A kill stays killed](media/shot_wreck.png)

## The data, and how deep it goes

Most city games draw a skyline that looks right from a distance. This one is
assembled from measurements.

- Terrain is USGS 3DEP lidar at 1 meter per post.
- Bridge decks are recovered from the lidar point cloud, so traffic crosses
  the Brooklyn Bridge at its real deck height.
- The ground texture in Washington is the city's own 2023 orthophoto
  flight. Parked cars and aircraft are washed out of the photographs and
  placed as 3D objects, so nothing on the ground is painted on. The other
  cities use USDA NAIP aerial imagery.
- Buildings are OpenStreetMap footprints with recorded heights.
- Trees are individuals. A per-tree canopy map places each one, so the rows
  on the National Mall match the real plantings.
- Traffic density per road comes from published AADT counts, the annual
  average daily traffic a road authority measures for each segment.
- Helipads are the real ones. Land on the pad at National Airport and the
  game rearms you there.
- The water level in each US city sits at the surveyed tide datum.

The enemy maps use what open data exists for those places. Terrain is the
Copernicus GLO-30 elevation model at 30 meters per post. Ground imagery is
Sentinel-2 at 10 meters, sharpened with 1 meter Satellogic EarthView scenes
where they cover the map. Pyongyang uses a mosaic of NASA astronaut
photographs. Close to the ground, the game draws generated detail over that
imagery. Buildings come from OpenStreetMap and Overture Maps, with heights
from 3D-GloBFP and GHSL. These maps are less exact than the US ones.

## Controls

W/S collective, arrow keys cyclic, Q/E pedals. SPACE gun, CTRL rockets.
V cycles chase, high, and cockpit views. N cycles the sensors. Tab cycles
assist levels. In the cockpit with thermal on, the mouse wheel zooms.
Esc opens settings. Land on a friendly helipad to rearm, repair, and refuel.
A gamepad works: left stick collective and pedals, right stick cyclic.

## License

The game and the city packs are free to download and play. City packs contain
compiled meshes and textures derived from USGS, the District of Columbia
OCTO Orthophoto 2023 (CC BY 4.0), Virginia VBMP (VGIN), USDA NAIP, and
OpenStreetMap (ODbL) sources. The enemy city packs are derived from
OpenStreetMap and Overture Maps (ODbL), the Copernicus GLO-30 elevation
model, Copernicus Sentinel-2 data, Satellogic EarthView (CC BY 4.0), NASA
astronaut photography, 3D-GloBFP (CC BY 4.0), and GHSL (CC BY 4.0). Each
pack lists its full credits in its `city.json` file. Third-party credits
ship inside the game.
