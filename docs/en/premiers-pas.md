*[Version française](../premiers-pas.md)*

# Getting started

Before you begin: export your effect from EmberGen (VDB for smoke and fire, Alembic for
particles) or from LiquiGen, and save the project (`.ember` or `.liquigen`).

## Open the JangaFX panel

In the 3D viewport, press **N**: the sidebar opens. Click the **JangaFX** tab (on the right edge of the
panel). As long as no project is open, it only shows the **Open Project** button, the **+ VDB** button (import a
VDB sequence without a project), the **Render** section and the **Settings** section (collapsed).

![The JangaFX tab before opening a project](../images/pp-01-ouvrir-projet.png)

## Open an EmberGen or LiquiGen project

1. Click **Open Project**.
2. Choose the `.ember` (EmberGen) or `.liquigen` (LiquiGen) file.

You can also **drag the project file** from the file explorer straight into the 3D viewport.

The add-on reads the project, finds the exports through the project's export nodes, imports them and sets up everything
else automatically: materials, lights, camera, post-processing, frame rate (frames per second) and the scene's
frame range. A heavy project can take a few seconds.

If nothing is found, Blender shows "No export of this project was found on disk (export it from EmberGen
first)": export from EmberGen or LiquiGen first.

To put **several effects** in the same scene, click **+ Project** below the project card: the first project stays
open, a click on its name makes it active again (see [Project and exports list](panneau.md#project-and-exports-list)).

## What appears in the scene

After opening, the scene contains:

- a **JangaFX Bridge** collection with the effect: the volume (smoke, fire) and, if there are any, the sparks or the
  liquid;
- the project's camera (if **Camera** is enabled in [Project scene](panneau.md#project-scene)), the project's ground
  and its lights (EmberGen's sun, for example);
- the scene's frame range set to match the export's.

![An open project, seen through the project camera](../images/pp-02-scene.png)

To view the render in the 3D viewport, switch to the **Material Preview** or **Rendered** shading mode (top
right of the 3D viewport). The final render is done with **Cycles**.

## The exports folder

On opening, the add-on takes as the **exports folder** the folder where the project's export nodes write
their files (the project folder if it finds none); it is shown under the project name. The **Watching Exports** button (eye) shows that this folder is watched: when you re-export from
EmberGen, the list updates and the effects already imported are reloaded (if **Auto Reload** is ticked).

To watch another folder, open the **Settings** section and change **Export Folder** (see
[Settings](panneau.md#settings)).

## Play the effect in the 3D viewport

Large VDBs no longer slow Blender down: the 3D viewport shows a **light version** of the smoke, and the render (F12)
always uses the original files, at full quality.

The light files are prepared in the background right after the import (the displayed frame first). The
**Fast viewport** bar in the **Export** section shows the progress; you can keep working. They take less than 1% of
the size of the export, in `JangaFX Optimized/Preview` next to the VDBs.

In the scene, the object to select and move is the one of the 3D viewport ("… Preview"): the rendered smoke
follows it. To see the original files in the 3D viewport, choose **Full** in **Viewport Display** (see
[Selected export](panneau.md#selected-export)).

## What's next

- Discover each section of the panel: [The JangaFX panel](panneau.md).
- Compare your render with EmberGen's: [Check and Auto Match](verifier-et-auto-match.md).
- Put the effect in another scene: [Export the effect to .blend](export.md).
