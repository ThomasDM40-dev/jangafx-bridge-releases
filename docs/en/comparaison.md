*[Version française](../comparaison.md)*

# Comparison with EmberGen

The same effects, rendered by EmberGen (left) and by Blender with JangaFX Bridge 0.29.0 (right). The project is opened
with the add-on, with no manual tweaks.

![Aerial explosion (gap 0.11)](../images/comparaison/aerial-explosion-2.png)

![Battleship muzzle flash (gap 0.17)](../images/comparaison/battle-ship-muzzle-flash.png)

![Oil fire (gap 0.18)](../images/comparaison/oil-fire.png)

![Volcanic eruption (gap 0.15)](../images/comparaison/volcanic-eruption.png)

![Car burnout (gap 0.09)](../images/comparaison/car-burnout.png)

![Rocket nitrogen (gap 0.15)](../images/comparaison/rocket-nitrogen.png)

![Surface burnt by a laser (gap 0.14)](../images/comparaison/surface-burning-laser.png)

![Candle flame (gap 0.20)](../images/comparaison/candle-flame.png)

![Smoke lit by a lamp (gap 0.28)](../images/comparaison/tech-shape-scattering.png)

## How it is measured

EmberGen's sample projects (versions 1.0 and 1.1) were exported, opened in Blender 5.2, then compared with EmberGen's
image at the same moment. The **gap** measures the difference in light between the two images: 0 means identical.

- 116 effects compared, one image each, at 256 pixels and without bloom.
- Average gap: 0.25; median gap: 0.20.
- 99 effects out of 116 are below 0.35.
- 17 other effects could not be compared: black image at that moment, or effect not exported.

The images on this page were picked: they mostly show good results. The misses are right below.

## What is still different

![Rainstorm (gap 0.54)](../images/comparaison/rainstorm.png)

![Magic and sparks (gap 0.63)](../images/comparaison/magic-and-sparks.png)

![Underwater detonation (gap 0.91)](../images/comparaison/underwater-detonation.png)

- **Very thin smoke** (rain, steam jets): the VDB export removes it. Set **Threshold** to 0 in EmberGen's export node
  before exporting; for the rainstorm, the gap goes from 0.54 to 0.10.
- **Magic, sparks and large storm clouds**: the color or the scattered light is still too weak.
- **Underwater detonation**: the tint of the water around the effect is not carried over.
- **Particle shadows on smoke**: they are not in the VDB file.
- **Visible EmberGen objects** (rocket, volcano, spheres…): they are rebuilt in Blender, with their place, color and
  animation. Their brightness is approximate, and your own 3D files are not imported again.
