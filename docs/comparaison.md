*[English version](en/comparaison.md)*

# Comparaison avec EmberGen

Les mêmes effets, rendus par EmberGen (à gauche) et par Blender avec JangaFX Bridge 0.29.0 (à droite). Le projet est
ouvert avec l'add-on, sans retouche à la main.

![Explosion aérienne (écart 0,11)](images/comparaison/aerial-explosion-2.png)

![Tir de cuirassé (écart 0,17)](images/comparaison/battle-ship-muzzle-flash.png)

![Feu de pétrole (écart 0,18)](images/comparaison/oil-fire.png)

![Éruption volcanique (écart 0,15)](images/comparaison/volcanic-eruption.png)

![Fumée de pneus (écart 0,09)](images/comparaison/car-burnout.png)

![Azote d'une fusée (écart 0,15)](images/comparaison/rocket-nitrogen.png)

![Laser qui brûle une surface (écart 0,14)](images/comparaison/surface-burning-laser.png)

![Flamme de bougie (écart 0,20)](images/comparaison/candle-flame.png)

![Fumée éclairée par une lampe (écart 0,28)](images/comparaison/tech-shape-scattering.png)

## Comment c'est mesuré

Les projets d'exemple d'EmberGen (versions 1.0 et 1.1) ont été exportés, ouverts dans Blender 5.2, puis comparés à
l'image d'EmberGen au même instant. L'**écart** mesure la différence de lumière entre les deux images : 0 veut dire
identique.

- 116 effets comparés, une image chacun, en 256 pixels et sans bloom.
- Écart moyen : 0,25 ; écart médian : 0,20.
- 99 effets sur 116 sont sous 0,35.
- 17 autres effets n'ont pas pu être comparés : image noire à cet instant, ou effet non exporté.

Les images de cette page ont été choisies : ce sont surtout de bons résultats. Les ratés sont juste en dessous.

## Ce qui reste différent

![Orage de pluie (écart 0,54)](images/comparaison/rainstorm.png)

![Magie et étincelles (écart 0,63)](images/comparaison/magic-and-sparks.png)

![Détonation sous-marine (écart 0,91)](images/comparaison/underwater-detonation.png)

- **Fumée très fine** (pluie, jets de vapeur) : l'export VDB la supprime. Mettez **Threshold** à 0 dans le nœud
  d'export d'EmberGen avant d'exporter ; pour l'orage de pluie, l'écart passe de 0,54 à 0,10.
- **Magie, étincelles et gros nuages d'orage** : la couleur ou la lumière diffusée est encore trop faible.
- **Détonation sous-marine** : la teinte de l'eau autour de l'effet n'est pas reprise.
- **Ombre des particules sur la fumée** : elle n'est pas dans le fichier VDB.
- **Objets visibles d'EmberGen** (fusée, volcan, sphères…) : ils sont recréés dans Blender, avec leur place, leur
  couleur et leur animation. Leur luminosité est approchée, et vos propres fichiers 3D ne sont pas réimportés.
