*[Version française](../depannage.md)*

# Troubleshooting

The most common problems and what to do.

## Blender lags with a large VDB

**In the 3D viewport**: check that **Viewport Display** (**Export** section) is set to **Fast**. Right after the
import, wait for the **Fast viewport** bar to finish: the light copies are prepared in the background. If the export
is in a protected folder or on a full disk, they cannot be written and the 3D viewport keeps the original files.

**At render time**: the VDBs written by EmberGen have no grid table, so Blender re-reads the whole file for each
grid, at every frame. Click **Optimize VDB Files** (**Export** section, under **File Details**): the add-on writes an
indexed, lossless copy in a `JangaFX Optimized` subfolder next to the export, then uses it. Allow for the disk space
(the size is shown under the button). Esc during the conversion cancels it (files already converted are kept).

![The Export section](../images/pan-02-export.png)

## The material comes from an older version

**What you see**: after an add-on update, an effect imported before does not have the new look.

**Why**: the add-on was updated since the import; your file's material dates from the old version.

**What to do**: click **Reload** in the **Export** section. The material is rebuilt from the project.

## Colours change after adding the effect

**What you see**: after adding an effect exported as `.blend` to another scene, it does not have the
same colours; the **Export to .blend** section shows "colour settings differ from the source file, the effect
may look different" or "render settings differ from the source file".

**Why**: colour grading, render settings, post-processing and the world stay those of the
scene that receives the effect (see [What stays with the receiving scene](export.md#what-stays-with-the-receiving-scene)).
The add-on never changes them for you.

**What to do**:

- in the receiving scene, compare **Render Properties > Color Management** with the working file's;
  choose to keep the scene's (and tweak the effect) or to change it for the whole scene;
- the render settings line says which ones differ (volume step, bounces, motion blur,
  post-processing, world): align the ones that matter to you.

## The speed is wrong

**What you see**: the effect plays too fast or too slowly; the **Export to .blend** section shows
"made at 60 fps, this scene plays it at another speed".

**Why**: the effect was made at a different frame rate than the scene that receives it. A VDB sequence has one file
per project frame.

**What to do**: set the scene's frame rate (**Output Properties > Frame Rate**) to the effect's, or
accept the difference. In a project opened with the add-on, **Frame Rate** in
[Project scene](panneau.md#project-scene) sets the scene's frame rate to the project's.

## Files are missing

**What you see**: in the list, the export has a red triangle ("Files missing"), or the **Export** section
shows "… missing frame(s)"; or an effect added from a `.blend` does not appear.

**Why**: export files were moved, deleted, or the export is not finished. An effect
exported as `.blend` reads its VDBs and caches at their original path.

**What to do**:

- re-run the export from EmberGen or LiquiGen, then click **Rescan** or **Reload**;
- if you moved the exports folder, change **Export Folder** in **Settings**;
- do not move the exports folder of an effect you added as `.blend`;
- if Open Project says "No export of this project was found on disk", export from EmberGen first.

## The graphics card is not used

**What you see**: checks and Auto Match are very slow, or the AI assistant answers "No graphics card
is enabled for Cycles".

**Why**: the background Blender uses the graphics card chosen for Cycles in Blender's
preferences. If none is chosen, it renders with the processor.

**What to do**:

1. open **Edit > Preferences > System**;
2. in **Cycles Render Devices**, choose **CUDA** or **OptiX** (NVIDIA), **HIP** (AMD), **oneAPI** (Intel) or
   **Metal** (Mac), then tick your card;
3. in the add-on preferences, leave **GPU for Background Renders** ticked.

![Cycles Render Devices in Preferences > System](../images/dep-01-gpu.png)

The background render shares the card's memory with your session: on a small card, close other
demanding programs during a check.

## A check refuses to start

- "Fix the scene first: … problem(s), listed under the button": first fix what is written under the button (for
  example a missing project light: **Apply Project Scene**).
- "A background check or Auto Match is already running": wait for the current job to finish, or stop it
  with the cross.
- "Needs the EmberGen project (.ember) of this export": the export has no `.ember` project next to it; open it
  with **Open Project**.
- "EmberGen only saved a thumbnail in the project": add a screenshot in **Screenshot** (see
  [The reference](verifier-et-auto-match.md#the-reference-what-embergen-rendered)).


## Reporting a bug

In the **Settings** panel, click **Report a Bug**. A screenshot of the Blender window is taken when you click, then a
window opens: give a title, describe what happened and how to reproduce it, and add up to two images if needed. The
versions (add-on, Blender, system, graphics card) and the last Python errors printed by Blender are attached automatically; you can
untick them. **Send Report** sends everything: no GitHub account needed.

- The report becomes a **public** GitHub issue: check that the screenshot shows nothing private (the eye next to the
  checkbox opens it). Your home folder is replaced by `~` in the text.
- Sending needs **Allow Online Access** (Preferences > System).
- The link to the issue appears under the button once the report is sent.
