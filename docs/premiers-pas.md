*[English version](en/premiers-pas.md)*

# Premiers pas

Avant de commencer : exportez votre effet depuis EmberGen (VDB pour la fumée et le feu, Alembic pour les
particules) ou depuis LiquiGen, et enregistrez le projet (`.ember` ou `.liquigen`).

## Ouvrir le panneau JangaFX

Dans la vue 3D, appuyez sur **N** : le panneau latéral s'ouvre. Cliquez sur l'onglet **JangaFX** (sur le bord
droit du panneau). Tant qu'aucun projet n'est ouvert, il ne montre que le bouton **Open Project**, le bouton
**+ VDB** (importer une séquence VDB sans projet), la section **Render** et la section **Settings** (repliée).

![L'onglet JangaFX avant d'ouvrir un projet](images/pp-01-ouvrir-projet.png)

## Ouvrir un projet EmberGen ou LiquiGen

1. Cliquez sur **Open Project**.
2. Choisissez le fichier `.ember` (EmberGen) ou `.liquigen` (LiquiGen).

Vous pouvez aussi **glisser le fichier du projet** depuis l'explorateur de fichiers directement dans la vue 3D.

L'add-on lit le projet, retrouve les exports grâce aux nœuds d'export du projet, les importe et règle tout le
reste automatiquement : matériaux, lumières, caméra, post-traitement, cadence (images par seconde) et plage
d'images de la scène. Un projet lourd peut prendre quelques secondes.

Si rien n'est trouvé, Blender affiche « No export of this project was found on disk (export it from EmberGen
first) » : faites d'abord l'export depuis EmberGen ou LiquiGen.

Pour mettre **plusieurs effets** dans la même scène, cliquez **+ Project** sous la carte du projet : le premier
projet reste ouvert, un clic sur son nom le rend de nouveau actif (voir [Projet et liste des
exports](panneau.md#projet-et-liste-des-exports)).

## Ce qui apparaît dans la scène

Après l'ouverture, la scène contient :

- une collection **JangaFX Bridge** avec l'effet : le volume (fumée, feu) et, s'il y en a, les étincelles ou le
  liquide ;
- la caméra du projet (si **Camera** est activé dans [Scène du projet](panneau.md#scène-du-projet)), le sol du
  projet et ses lumières (le soleil d'EmberGen, par exemple) ;
- la plage d'images de la scène calée sur celle de l'export.

![Un projet ouvert, vu par la caméra du projet](images/pp-02-scene.png)

Pour regarder le rendu dans la vue 3D, passez en mode d'affichage **Material Preview** ou **Rendered** (en haut à
droite de la vue 3D). Le rendu final se fait avec **Cycles**.

## Le dossier des exports

À l'ouverture, l'add-on prend comme **dossier des exports** le dossier où les nœuds d'export du projet écrivent
leurs fichiers (le dossier du projet s'il n'en trouve pas) ; il est affiché sous le nom du projet. Le bouton **Watching Exports** (œil) indique que ce dossier est surveillé : quand vous réexportez depuis
EmberGen, la liste se met à jour et les effets déjà importés sont rechargés (si **Auto Reload** est coché).

Pour surveiller un autre dossier, ouvrez la section **Settings** et changez **Export Folder** (voir
[Réglages](panneau.md#réglages)).

## Lire l'effet dans la vue 3D

Les gros VDB ne ralentissent plus Blender : la vue 3D montre une **version légère** de la fumée, et le rendu (F12)
utilise toujours les fichiers d'origine, en pleine qualité.

Les fichiers légers sont préparés en arrière-plan juste après l'import (l'image affichée d'abord). La barre
**Fast viewport** de la section **Export** montre où ça en est ; vous pouvez continuer à travailler. Ils prennent
moins de 1 % de la taille de l'export, dans `JangaFX Optimized/Preview` à côté des VDB.

Dans la scène, l'objet à sélectionner et à déplacer est celui de la vue 3D (« … Preview ») : la fumée du rendu le
suit. Pour voir les fichiers d'origine dans la vue 3D, choisissez **Full** dans **Viewport Display** (voir
[Export sélectionné](panneau.md#export-sélectionné)).

## Et ensuite

- Découvrez chaque section du panneau : [Le panneau JangaFX](panneau.md).
- Comparez votre rendu à celui d'EmberGen : [Vérifier et Auto Match](verifier-et-auto-match.md).
- Mettez l'effet dans une autre scène : [Exporter l'effet en .blend](export.md).
