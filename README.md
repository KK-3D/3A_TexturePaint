# 3A_Texture Paint

**Native viewport texture painting for LightWave Modeler.**

3A_Texture Paint lets you paint image textures directly on a UV-mapped mesh, using Modeler's own viewports and Numeric panel. It combines layered painting, brush alpha presets, image stencils, live symmetry, directional mirroring, paint-through controls, and PNG output.

This manual describes the tool's controls and practical workflows. It is organised by function rather than plugin release.

## Contents

- [Requirements and installation](#requirements-and-installation)
- [Quick start](#quick-start)
- [How the painting workflow works](#how-the-painting-workflow-works)
- [Brush tab](#brush-tab)
- [Symmetry and Mirror](#symmetry-and-mirror)
- [Brush alpha presets](#brush-alpha-presets)
- [Ink / Stamp](#ink--stamp)
- [History and viewport display](#history-and-viewport-display)
- [Texture tab](#texture-tab)
- [Layers tab](#layers-tab)
- [Mouse gestures and shortcuts](#mouse-gestures-and-shortcuts)
- [Saving, reopening, and moving projects](#saving-reopening-and-moving-projects)
- [Practical workflows](#practical-workflows)
- [Performance and working limits](#performance-and-working-limits)
- [Troubleshooting](#troubleshooting)
- [Package contents and development](#package-contents-and-development)
- [Glossary](#glossary)

## Requirements and installation

### Requirements

- Windows, 64-bit.
- LightWave Modeler. The supplied plugin targets the LightWave 2026 Modeler workflow.
- A polygon mesh with a usable UV map.
- An OpenGL-capable graphics setup supporting the viewport preview. The isolated preview path requires framebuffer-object support.
- Enough memory and free disk space for the image resolution, eight working layers, and painting history.

This is a **Modeler tool**, not a Layout painting tool. Controls appear in **Numeric** while the tool is active; painting happens inside Modeler's viewports.

### Install

1. Extract the complete plugin folder to a permanent location.
2. Keep `3A_TexturePaint.p` and the `presets` folder together.
3. In Modeler, use **Utilities > Plugins > Add Plugins** and select `3A_TexturePaint.p`.
4. If necessary, use **Edit Menu Layout** to add **3A_Texture Paint** to a convenient menu.
5. Activate the tool and open **Numeric**, normally with **N**.

Close Modeler before replacing an installed plugin binary. Avoid registering multiple copies of the same tool from different directories.

### Prepare the object

Keep the intended painting layer in the foreground and select the UV map that belongs to the texture. In Modeler's UV-map selector, choose the required texture UV map before preparing the mesh.

For a first test, open `example/Cubo_UV.lwo` and select its **PaintUV** map. The package also includes `example/Base_Cubo.png` and `example/Head.lwo`.

## Quick start

1. Open a UV-mapped object in Modeler and select its UV map.
2. Activate **3A_Texture Paint** and open **Numeric**.
3. In **Brush**, click **Prepare / Update UV Mesh**.
4. In **Texture**, set **Destination PNG Image** to a complete filename, such as `D:\Project\Images\Paint.png`. The folder must already exist.
5. Set **New Image with Alpha** and choose **New Image Resolution**.
6. Click **Create Texture Image** and confirm creation of a blank texture.
7. In **Layers**, choose the layer you want to paint on.
8. In **Brush**, select **Paint**, choose **Colour**, and adjust **Radius in Pixels** and **Stroke Strength**.
9. Hold the left mouse button and drag over the mesh in a viewport.
10. Use **Save Texture Now** to write the linked PNG. Use **Save Project** to save the editable layered project.
11. Assign the PNG to the object's material using the same UV map if you want to display it outside the painting tool or use it in rendering.

> Creating a texture starts a new blank painting project. To continue an existing layered project, use **Open Selected Project** instead.

## How the painting workflow works

The tool works with three separate kinds of data:

| Data | Purpose | Saved by |
|---|---|---|
| Modeler object and UV map | Geometry onto which the image is painted | Modeler's normal object-saving commands |
| Layered painting project (`.tpaint`) | Eight editable layers and the texture's working state | Project safety saves and **Save Project** |
| Flattened texture (`.png`) | Image used by materials or other applications | Image auto-save, **Save Texture Now**, or **Export PNG** |

<img width="615" height="623" alt="Captura de ecrã 2026-11-03 205824" src="https://github.com/user-attachments/assets/19c7bb05-0e56-4c62-8622-32272c8d9404" />

Saving a painting project does not save the object. A PNG does not preserve the editable layers. Keep the object, layered project, and final PNG together in your production workflow.

### Numeric tabs

| Tab | Main purpose |
|---|---|
| **Brush** | Painting modes, brush shape, symmetry, alpha presets, Ink controls, history depth, and viewport display |
| **Texture** | Texture creation/import, PNG output, automatic saving, and layered project files |
| **Layers** | Active layer, names, visibility, opacity, stacking order, clearing, and layer image import |

<img width="512" height="342" alt="Captura de ecrã 2026-11-03 205153" src="https://github.com/user-attachments/assets/60a4312f-c3fb-4760-b4ad-e61649f9ab03" />

Status and error messages appear in Modeler's tool help/status line. There is no separate Status field in Numeric.

### Viewport painting and material display

The tool overlay gives immediate painting feedback. It does not automatically create a material, build texture nodes, or assign UV projection to a surface.

For permanent material display:

1. Save the PNG.
2. Load or select it in LightWave's image/material workflow.
3. Assign it to the intended surface using the same UV map as the prepared mesh.
4. Configure any material transparency connection separately.

Transparent areas in the painting overlay are displayed over white. The overlay is a painting preview, not a physically based material or lighting preview.

## Brush tab

### Prepare / Update UV Mesh

Captures the current mesh and selected UV map for painting. This establishes the relationship between viewport positions, polygons, and texture pixels.

Use it before creating or importing a texture. Use it again when the object, active painting layer, geometry, or UV mapping has changed.

Preparing a new mesh establishes a 1024 × 1024 working session. **Create Texture Image** then creates a blank document at your chosen output resolution.

Geometry and UV changes can invalidate the identity stored in a layered project. Save the original object and project before making topology or UV edits if you need to reopen the original painting later.

### Colour

Opens the native colour control for the paint colour.

- **Paint** applies this colour.
- **Fill** uses this colour over the mesh's UV coverage.
- **Eraser** removes coverage rather than applying the colour.
- **Ink / Stamp** uses the source image's colours instead.

The orange brush guide is a cursor colour; it does not indicate the selected paint colour.

### Mode

Modes appear in this order:

| Mode | Action | Typical use |
|---|---|---|
| **Paint** | Adds the selected colour to the active layer | Freehand painting and textured brushwork |
| **Eraser** | Reduces the active layer's alpha | Removing strokes while preserving lower layers |
| **Fill** | Applies the selected colour across all UV-mapped faces of the prepared mesh | Base coats and overall colour changes |
| **Ink / Stamp** | Transfers image pixels through a viewport stencil | Logos, patterns, decals, and image-based detail |

#### Paint

Hold **LMB** and drag over the mesh. The tool maps the brush footprint into the active layer's texture pixels.

Stroke Strength limits coverage within a stroke. Passing over the same location during one continuous stroke does not repeatedly accumulate unlimited opacity. Release and begin another stroke to build up the effect.

#### Eraser

Uses the current brush size, strength, hardness, and optional alpha mask to remove paint from the active layer.

Erasing reveals lower layers. If all layers underneath are empty, an RGBA output becomes transparent; an RGB output is flattened over white. Erasing on an empty layer does not remove pixels from another layer.

#### Fill

Click once in a painting viewport to fill every UV-mapped face of the prepared mesh on the active layer.

- Includes rear and hidden faces of the prepared mesh.
- Leaves unused texture space unchanged.
- Applies overlapping UV coverage once per click.
- Uses **Colour** and **Stroke Strength**.
- Ignores brush radius, hardness, and brush alpha.
- Uses a small orange dot cursor.
- Creates one painting history operation.

Fill is a whole-mesh operation, not a connected-colour flood fill or a selected-polygon fill. Holding or dragging does not repeat it; another click applies another fill.

At 50% strength, Fill blends half-opacity colour into the active layer. At 100%, covered pixels become opaque. Other layers keep their own opacity and visibility.

### Radius in Pixels

Sets the brush radius from **1 to 180 viewport pixels**. The brush diameter is twice the radius.

Because this is a screen-space size, zooming the viewport changes how much of the model falls under the brush. It is not a fixed world-space radius or a fixed count of texture texels.

Use the numeric field or **RMB + horizontal drag**. Drag right to increase the radius and left to decrease it. During adjustment, the brush guide stays anchored at the position where the drag began.

### Stroke Strength

Sets application strength from **0% to 100%**.

- **Paint:** controls colour coverage.
- **Eraser:** controls how much existing coverage is removed.
- **Fill:** controls the fill's blend strength.
- **Ink / Stamp:** multiplies source-image alpha and brush coverage.

Use the numeric field or **Shift + RMB + horizontal drag**. The adjustment remains anchored. Hold Shift before pressing RMB.

The outer cursor ring represents radius. Below 100% strength, an inner ring indicates strength: its radius is proportional to Stroke Strength, not hardness. Both rings use the same thin line weight. At 100%, only the outer ring is visible; at zero, the inner radius collapses to zero.

### Hard Brush

Toggles the circular brush falloff.

- **Off:** coverage fades towards the brush edge.
- **On:** coverage is uniform inside the circular footprint before alpha and strength are applied.

Hard Brush does not override black or transparent areas in a brush alpha. It has no effect on Fill.

## Symmetry and Mirror

The live symmetry switches are arranged in one horizontal row below **Hard Brush**. Directional Mirror actions follow them.

### Symmetry X, Symmetry Y, Symmetry Z

Each switch independently reflects new painting across an object-space plane:

| Switch | Reflection plane | Result |
|---|---|---|
| **Symmetry X** | X = 0 | Opposite X side receives matching paint |
| **Symmetry Y** | Y = 0 | Opposite Y side receives matching paint |
| **Symmetry Z** | Z = 0 | Opposite Z side receives matching paint |

Enable any combination. All three axes can produce the original stroke plus seven reflected copies. Active switches are highlighted in orange.

These planes use the object's coordinate origin. They do not follow the viewport, the bounding-box centre, or the UV image centre. Centre the symmetric geometry appropriately before preparing it.

Symmetry applies to Paint, Eraser, alpha brushwork, Ink / Stamp, and straight-line strokes. It can affect a matching counterpart hidden from the current view. Fill already covers all UV-mapped faces and does not need reflected duplicates.

#### Symmetry cursor

Matching reflected positions show an orange cursor at half the opacity of the original. Its size, strength ring, and alpha guide follow the original brush. It is not a smaller brush and does not reduce mirrored paint strength.

#### Geometry matching

The tool matches reflected triangle vertex positions. A corresponding triangle must exist on the opposite side. Different vertex order or winding is supported, and the UV islands do not need to be arranged symmetrically.

Symmetric-looking surfaces can still fail to match if their triangulation differs. For example, opposite sides of a quad pair can use different diagonals. Unmatched faces are skipped; inspect the tool status for feedback.

The original and reflected painting belong to one Undo operation. Axis choices are tool settings and are not stored in `.tpaint` files.

### Mirror X - and Mirror X +

These buttons copy **existing painted pixels** on the active layer to the other side. They are actions, not live painting switches.

| Button | Source side | Destination side |
|---|---|---|
| **Mirror X -** | Positive X | Negative X |
| **Mirror X +** | Negative X | Positive X |

The sign names the destination. Use object coordinates to choose the direction; screen-left and screen-right depend on the view.

Mirror uses matched geometry and each side's UVs. It does not simply flip the entire image horizontally.

- Only the active layer is copied.
- Nontransparent source pixels replace corresponding destination pixels.
- Fully transparent source pixels are skipped and do not clear destination painting.
- The operation can be undone.
- The same geometric and triangulation matching requirements as symmetry apply.

Example: to copy detail painted on the positive-X side onto the negative-X side, select its layer and click **Mirror X -**.

## Brush alpha presets

Brush alphas modulate the brush footprint with image detail. They shape the brush; they do not supply the paint colour.

### Mask interpretation

| Mask value | Painting influence |
|---|---|
| White | Full influence before strength and falloff |
| Grey | Partial influence |
| Black | No influence |
| Source transparency | Further reduces influence |

Alphas affect Paint, Eraser, and Ink / Stamp. They do not affect Fill.

### Preset Thumbnail Size

Choose **Small**, **Medium**, or **Large** to change gallery tile size. This changes only the display size, not the source image, brush radius, or texture resolution.

### Alpha Presets

The embedded Numeric gallery displays the available preset images.

- Click a thumbnail to select it.
- The active thumbnail has a thin orange border.
- Turn the mouse wheel over the gallery to move through rows.
- Drag the scrollbar on the right, or click its track, to reach other rows.
- Use the **Preset** dropdown as an alternative selection method.

Thumbnail decoding uses a 551 × 551 cache. The supplied images retain their 551 × 551 source dimensions. The bundle contains 11 supplied files with their original numbering; a missing number does not indicate a loading failure.

### Alpha Content Directory

Selects the folder used by the preset gallery. It appears below the thumbnail area.

The default is the `presets` folder beside the plugin. The selected directory is remembered between Modeler sessions.

The scan accepts PNG, JPEG, and BMP files, reads only the chosen folder rather than subfolders, and supports up to 4096 entries. Select the directory again to rescan after adding or changing files.

### Preset

Selects an alpha directly by name. This is useful with large folders or when a thumbnail is difficult to recognise.

### Import Brush Alpha...

Loads a PNG, JPEG, or BMP directly as the brush alpha. Importing does not automatically copy it into the content directory. To make it part of the gallery, place the image in that directory and rescan.

The working mask preserves aspect ratio within 512 × 512 pixels, with black margins for non-square sources. Original image files are unchanged.

### Remove Brush Alpha

Clears the current brush mask and restores ordinary circular painting. It also removes the textured cursor guide. It does not delete the source image or erase existing strokes.

### Invert Alpha

Reverses the mask's light/dark influence and updates the cursor guide. Use it when the useful detail occupies the opposite tonal region of an image.

### Alpha cursor and persistence

The brush cursor shows the selected mask in translucent orange, with a softly feathered edge. This guide does not recolour the brush output.

The selected alpha can survive tool reactivation during the same Modeler session. It is not embedded in `.tpaint` projects and must be selected again after restarting Modeler. The content-directory preference is stored separately.

## Ink / Stamp

Ink / Stamp projects an image through a screen-space stencil. Brush across the stencil to transfer its colours onto the mesh. Hovering alone does not paint, and one click does not automatically apply the entire image.

The Ink controls are at the bottom of the Brush controls, separated from the alpha controls. They become available when **Mode = Ink / Stamp**.

### Import Stamp Image...

Loads a PNG, JPEG, or BMP as the stencil image. It does not replace the texture project or its layers.

The image keeps its aspect ratio. If either dimension exceeds 2048 pixels, it is proportionally reduced to a maximum side of 2048. This is a limit on the stamp asset, not the working texture.

PNG transparency acts as a cutout. Opaque backgrounds in other images can be painted along with the subject.

### Image Editor Images

Lists images enumerated from LightWave's Image Editor, including entries without a source filename. Selecting an entry copies the pixels supplied by LightWave into the stamp.

This route is not limited to the file importer's three formats, but the host must expose readable pixels. The stamp is an 8-bit RGBA snapshot; values outside the 0–1 range are clamped. It is not a live or animated link. Select the image again after changing its contents.

### Refresh Image List

Refreshes the Image Editor dropdown immediately. The list also refreshes periodically while the tool is idle. Use the button after loading or removing an image if the list has not yet updated.

### Stamp Image

Read-only information about the loaded working image, including dimensions and whether it was reduced.

### Show Stamp Display

Shows or hides the stencil image, orange border, and transform handles. Hiding the guide does not disable Ink painting; its image mapping remains active.

### Display Opacity

Sets guide opacity from 0% to 100%; the default is 45%.

It affects only the guide. It does not reduce paint strength or modify the imported image. Use Stroke Strength to control the applied paint.

At 0% display opacity, the border and handles remain visible. Turn off Show Stamp Display to hide the entire guide.

### Stamp Center X and Stamp Center Y

Position the image centre as a percentage of viewport width and height, measured from the top-left corner. **50% / 50%** centres the stencil.

The centre cross also changes these values interactively.

### Stamp Scale

Sets proportional size from **5% to 400%**. At 100%, the image fits within half the viewport width and half its height while keeping its aspect ratio.

### Stamp Rotation (degrees)

Sets clockwise screen-space rotation. It rotates the image, border, handles, and painting projection together.

### Center / Fit Stamp

Resets the centre to 50% / 50%, scale to 100%, and rotation to zero. Use it to recover a guide whose handles are difficult to reach.

### Viewport handles

| Handle | Position | LMB drag action |
|---|---|---|
| Orange cross | Image centre | Move horizontally and vertically |
| Hollow orange square | Top-edge midpoint | Scale proportionally |
| Hollow orange circle | Right-edge midpoint | Rotate around the centre |
| Thin orange border | Image perimeter | Shows the stencil boundary |

The square and circle have unfilled interiors. Handles rotate with the image. The centre cross moves in screen X/Y even when the image is rotated.

Handle drags do not apply paint or create painting Undo entries. The brush rings are hidden during a handle drag. A drag stays attached to its starting viewport; moving outside it pauses the adjustment. A tool-reset event cancels the adjustment.

### Painting with Ink

1. Prepare the mesh and create, import, or open a texture project.
2. Choose the target layer; an empty layer above the base is useful.
3. Select **Ink / Stamp** and load an image.
4. Position the stencil with its handles or Numeric controls.
5. Position the model beneath it using normal Modeler navigation between strokes.
6. Hold LMB and brush through the image over the model.
7. Hide the guide to inspect the result, then save.

Radius, strength, hardness, brush alpha, and source transparency influence the result. The Colour setting is ignored. With No Depth off, painting targets visible mesh surfaces; with it on, the image can also reach projected surfaces behind them.

The stencil is screen-based, not permanently attached to a 3D surface. Changing the view changes the projection. Its guide follows the hovered viewport using the same normalised placement settings.

The source stamp stays in memory during the Modeler session, but its image and placement are not stored in `.tpaint`. Painted pixels are saved normally. After restarting Modeler, reload the stamp. On tool reactivation, mode and placement controls return to their defaults; select Ink / Stamp again to use the retained image.

## History and viewport display

### Undo Levels (match Modeler)

Sets the painting history limit, from **1 to 10000** operations, with a default of **32**.

Set it to match your Modeler preference manually. The plugin does not read and synchronise that preference automatically.

Use your configured Modeler **Undo** and **Redo** shortcuts while the tool is active. There are no dedicated Undo or Redo buttons in Numeric. The plugin does not assign Ctrl+C or Ctrl+V to these operations.

History includes painting and supported layer changes. A new edit after Undo discards the Redo branch. Creating/importing another texture or opening a project resets the previous painting history. History can survive tool reactivation in the same session, but it is not saved inside `.tpaint` files.

Changed pixel blocks are stored in temporary files. Large fills, imports, and long histories can consume substantial disk space. If recording history fails, inspect the status message before continuing.

### Viewport Texture Preview

Toggles the plugin's painted texture overlay. Turning it off does not erase painting or disable PNG saving.

The overlay exists while the painting tool is active. Display outside the tool depends on assigning the saved image to the material and choosing an appropriate viewport display mode.

### Show Wireframe

Shows polygon-edge information over the painting preview. It affects display only; wireframe lines are not baked into the texture.

Use **Wireframe Color** to choose between native sketch colours and the plugin's custom colour.

### Wireframe Color

There are two controls with this label:

| Control | Purpose |
|---|---|
| **Checkbox** | Enables or disables the custom wireframe colour |
| **Colour picker** | Selects the custom colour; changing it also enables custom colour |

With custom colour disabled, the preview reveals native viewport pixels along polygon edges. To see **Default Sketch Color** and **Change Sketch Color** results, use a Modeler viewport mode that already displays the native sketch lines. The tool does not generate those native colours independently of the viewport.

This native-line reveal depends on the isolated OpenGL preview path. If the required framebuffer support is unavailable, display behaviour can differ.

### No Depth

Enables painting through the prepared mesh. Surfaces behind the front surface can receive paint where they lie under the projected brush footprint.

- **Off:** normal depth/visibility checks apply.
- **On:** painting bypasses those occlusion checks for the prepared geometry.

Use this for through-object coverage when both front and rear surfaces should receive a stroke. Disable it for ordinary visible-surface work.

The preview uses **10% transparency, or 90% opacity, per surface** while No Depth is enabled. This is a display effect, not a change to painted alpha or a material transparency setting. Overlapping surfaces can accumulate opacity, and native geometry underneath can affect the apparent result.

No Depth does not turn unprepared Modeler layers into painting targets. Fill already includes all UV-mapped faces and does not need No Depth.

### Fast Preview (max 1K)

Limits the displayed texture preview to a maximum of 1024 pixels per side to reduce viewport work.

Working layers and exported PNGs retain their full resolution. Turn it off when inspecting fine detail, then re-enable it for lighter interaction. It does not reduce the allocated full-resolution painting or Undo buffers.

## Texture tab

### Import Texture Image...

Starts a new layered project from an existing PNG, JPEG, or BMP. Prepare the mesh first.

The imported image is placed on a layer named **Imported Image**. An empty **Paint** layer above it becomes active, allowing you to add paint or erase your additions without modifying the base.

Supported square source sizes of 512, 1024, 2048, 4096, or 8192 pixels retain their dimensions. Other dimensions use **New Image Resolution** as the target, with a resize confirmation. Non-square images are stretched to the square target; source files are not modified. The file importer accepts source dimensions up to 16384 pixels per side.

Import asks before replacing the current painting session and saves its layered project first. It clears the old history and creates a separate PNG working-copy destination, preserving the imported source.

With image auto-save enabled, the working PNG is written during import. With it disabled, use **Save Texture Now** to create the working PNG. The layered project is still saved.

For a plugin `.tpaint` project, use **Open Selected Project** instead to retain its layers.

### Destination PNG Image

Sets the complete destination filename used by **Create Texture Image** and **Export PNG**. Use an existing writable folder and a `.png` extension.

A created or imported project also retains a **linked PNG path** internally. **Save Texture Now** and automatic image saving use that linked path.

Changing Destination PNG Image does not relink the active project. Exporting a copy to another path does not redirect subsequent auto-saves.

### New Image with Alpha

Chooses the output format for the next created texture:

| Setting | Output | Empty area |
|---|---|---|
| Enabled | 8-bit RGBA PNG | Transparent |
| Disabled | 8-bit RGB PNG | Flattened over white |

Working layers remain RGBA in either case so that erasing and compositing work. This field does not convert an already active texture when toggled.

### New Image Resolution

Chooses the next texture's dimensions:

- **1024x1024**
- **2048x2048**
- **4096x4096**
- **8192x8192**

Changing the selection alone does not resize current painting. It is also the fallback target for image imports that require resizing.

### Create Texture Image

Creates a blank layered document and writes the initial PNG at Destination PNG Image. It requires a prepared mesh and a valid destination.

The command asks for confirmation before starting blank layers and clearing history, and before replacing an existing PNG. It saves the previous project before switching.

Creation explicitly writes the initial image even when automatic image saving is disabled. The plugin then requests that LightWave load or refresh the image. Assigning it to a surface remains a separate step.

### Current Texture

Read-only information about the active texture's resolution and output format. Use it to distinguish the current document from settings chosen for the next creation.

### Auto-save Texture Image

Controls automatic updates to the linked PNG.

- **Enabled:** normal save points also write the linked image, subject to Save Timing.
- **Disabled:** PNG updates are manual; use Save Texture Now.

This switch does **not** disable layered `.tpaint` safety saves. Painting can therefore still cause disk activity with image auto-save off.

Re-enabling the checkbox schedules pending image changes for the next save point. Use Save Texture Now if they must be written immediately.

### Save Texture Now

Writes the current composite to the linked PNG and requests an image refresh in LightWave. It works even when image auto-save is disabled.

If refreshing fails after writing, the file may already be saved correctly. Check the status message and reload it in the Image Editor when necessary.

### Export PNG

Writes a flattened copy to **Destination PNG Image**. The active document's alpha mode determines RGB or RGBA output.

Export is explicit and works regardless of the auto-save setting. It does not save the editable layer stack, assign a material, or change the linked PNG destination.

### Save Timing

Controls automatic stroke-end saves:

| Option | Behaviour |
|---|---|
| **Every stroke** | Saves at each completed stroke; this is the default |
| **At stroke end - 30s minimum** | Saves at a completed stroke only after at least 30 seconds have elapsed since the previous save |

The second option is not a background timer. If you stop painting before the interval expires, changes can remain in memory until a later stroke ends, you save manually, or the tool deactivates.

Layer changes still save immediately. When image auto-save is enabled, delayed saving also delays PNG refresh in materials; the tool overlay updates during painting.

### Project / Autosave

Sets the `.tpaint` destination used for layered project saving. Default projects are created under `Documents\LightWaveTexturePaint`.

Use a full path in a writable location. This path is independent of the PNG destination and the Project to Open field.

### Save Project

Saves all eight layers and project metadata to Project / Autosave. Use it before ending a session or switching work.

When image auto-save is enabled, the save operation can also update a pending linked PNG. With image auto-save disabled, Save Project leaves the PNG unchanged; use Save Texture Now separately.

### Project to Open

Selects a `.tpaint` file for loading. Selecting the filename does not load it immediately.

### Open Selected Project

Loads Project to Open after validating it against the prepared geometry and UV map. It restores the layer stack, names, visibility, opacity, resolution, alpha mode, and linked PNG destination.

Open the matching object and prepare the same UV map first. Changes to polygon order, geometry, positions, or UVs can cause a mismatch. The command does not import geometry or remap a project to a different object.

Opening replaces the current painting document and resets its history. A project may contain painting newer than its last saved PNG; use Save Texture Now to synchronise them.

## Layers tab

The document contains **eight fixed layers**. There are no add-layer or delete-layer commands; use the available slots, rename them, and clear them as needed.

### Active Layer

Selects the layer affected by painting, erasing, Fill, Mirror, Clear Layer, and layer image import. Selection alone does not change other layers.

If paint seems invisible, verify that the active layer is visible, has nonzero opacity, and is not covered by an opaque layer above it.

### Layer Name

Renames the active layer. Use descriptive names such as Base, Detail, Dirt, or Decal to make the stack easier to navigate.

### Visible

Includes or excludes the active layer from the composite. Hiding a layer preserves its pixels. Visibility is saved in the project and affects the flattened PNG.

### Opacity

Sets the active layer's overall contribution from 0% to 100%. It affects the whole layer after painting, independently of the strength used to create individual strokes.

Use Stroke Strength for new paint application and Layer Opacity for the appearance of the completed layer.

### Move Layer Up and Move Layer Down

Move the active layer one position in the compositing order. Its pixels, name, visibility, and opacity move together. The moved layer remains active.

Upper compositing layers can cover lower ones. These commands change stacking order, not image position or UV coordinates. A layer cannot move beyond either end of the stack.

### Clear Layer

Removes every pixel from the active layer, leaving it transparent. Other layers are unchanged. Use Undo to recover the change while it remains in history.

### Image to Import

Selects a PNG, JPEG, or BMP for the layer import command. Selecting a file alone does not replace pixels.

### Import into Active Layer

Replaces the active layer's pixels with the selected image, resized to the existing square document resolution. It preserves the rest of the project and supports Undo.

This differs from Import Texture Image, which creates a new layered project. Use layer import to add an image to an existing stack; use texture import to start painting from a flattened source.

## Mouse gestures and shortcuts

**LMB** means left mouse button; **RMB** means right mouse button.

| Gesture | Action |
|---|---|
| LMB drag over the mesh | Paint, erase, or apply Ink according to Mode |
| LMB click in Fill mode | Fill all UV-mapped faces once |
| Shift + LMB drag | Interactive straight-line stroke with 45-degree snapping |
| RMB horizontal drag | Change brush radius |
| Shift + RMB horizontal drag | Change Stroke Strength |
| LMB drag on Ink centre cross | Move the stencil |
| LMB drag on Ink top square | Scale the stencil |
| LMB drag on Ink right circle | Rotate the stencil |
| Mouse wheel over Alpha Presets | Scroll gallery rows |
| Configured Modeler Undo / Redo | Step through painting history while the tool is active |
| N, with the usual Modeler binding | Open Numeric |

### Anchored brush adjustments

Press RMB at the desired reference position. Drag right to increase and left to decrease. Radius changes at 0.5 brush pixels per mouse pixel; strength changes at 0.5 percentage points per mouse pixel.

The chosen adjustment remains fixed until release, even if Shift is released first. A tool-reset event restores the starting value. Normal cursor tracking resumes after release.

### Interactive straight lines

1. Hold Shift before pressing LMB.
2. Drag to place the line endpoint.
3. Keep Shift held to snap to 45-degree increments, including horizontal, vertical, and diagonal directions.
4. Release LMB to commit the line as one history operation.

The texture updates while dragging. Changing or shortening the line restores the previous temporary line from the stroke snapshot, preventing a fan of accumulated marks.

Releasing Shift during the drag allows a free-angle straight line. The operation stays in its starting viewport. Alt/Ctrl, tool Reset, Drop, or Deactivate cancel an unfinished line and restore its previous pixels. Fill and Ink handle drags retain their own behaviour.

### Navigation and multiple views

Use normal Modeler navigation between painting strokes. Orthographic, perspective, and native UV views are supported. The tool does not provide a separate camera or navigation window.

Move the pointer to the view you want to paint in. Crossing a viewport boundary during an ordinary held stroke begins a new segment without a connecting line. Straight-line and handle adjustments stay tied to their starting view.

Alt/Ctrl-modified presses remain available to the host. Tablet pressure is not supported; use Stroke Strength explicitly.

## Saving, reopening, and moving projects

### What the project stores

A `.tpaint` project stores:

- All eight layers and their pixels.
- Layer names, visibility, opacity, and active-layer selection.
- Texture resolution and output alpha mode.
- The linked PNG path.
- Geometry/UV identity information used for validation.

It does not contain the model, material assignments, Undo history, source stamp, or brush alpha asset. Symmetry settings and viewport display choices are not part of the texture document.

### Automatic save points

Layered safety saves occur at completed strokes according to Save Timing, after layer changes, and when the tool deactivates. Image auto-save determines whether the linked PNG is updated at these points.

Project and PNG writes are separate operations. A successful save of one does not prove the other succeeded. Read the tool status if an operation reports a problem.

### Reopen a painting session

1. Open the same saved object in Modeler.
2. Select the same foreground layer and UV map.
3. Activate the tool and prepare the mesh.
4. Set Project to Open to the saved `.tpaint` file.
5. Click Open Selected Project.
6. Inspect the layer stack and continue painting.
7. Use Save Texture Now if the material image needs updating.

### Moving files

The linked PNG path is stored as an absolute path. Moving the PNG or transferring a project to another computer can leave that destination invalid.

Restore the original destination when continuing linked-image saving, or use Export PNG to write a copy to a valid location. Remember that Export PNG does not relink the project. Do not assume changing the visible destination field changes the stored link.

Save the LWO separately, and retain the original UV-mapped object with the project. A flattened PNG is a useful fallback for starting a new project when the original project cannot be reopened, but its old layers cannot be recovered from that PNG.

### Settings that reset

Fast Preview and Save Timing return to their defaults when the tool is activated. The image auto-save choice persists during the Modeler session, until restart. The alpha directory persists separately; alpha selection and stamp assets are not durable project contents.

## Practical workflows

### Paint over an existing texture without changing the source

1. Prepare the object's matching UV map.
2. Use Import Texture Image.
3. Confirm the new layered project and any required resizing.
4. Paint on the empty Paint layer above Imported Image.
5. Erase on Paint to reveal the original base.
6. Save the working PNG and assign that working copy to the material.

### Create a base coat and textured detail

1. Choose a base layer and a colour.
2. Select Fill, set strength, and click once.
3. Select another layer above it.
4. Return to Paint and choose a brush alpha.
5. Paint detail, then adjust the detail layer's opacity.
6. Save both the layered project and PNG.

### Add an image decal

1. Choose an empty layer above the base.
2. Select Ink / Stamp and import a transparent PNG.
3. Position it using the centre cross, top square, and right circle.
4. Keep No Depth off if the decal should affect only the visible surface.
5. Brush through the stencil, hide its display, and inspect the result.
6. Use Eraser on that layer to refine the edges.

### Paint a symmetrical object

1. Centre the geometry on the required object-space symmetry plane.
2. Prepare the mesh and enable the relevant symmetry switches.
3. Make a small test stroke and verify the reflected result.
4. Continue painting once the correspondence is correct.
5. To copy already completed one-sided painting, use the appropriate Mirror X action on its layer instead.

### Paint through the object

1. Select the target layer and enable No Depth.
2. Make a short test stroke.
3. Rotate the view and inspect the rear surface.
4. Continue only if the projected coverage is appropriate.
5. Disable No Depth when returning to front-surface detail work.

## Performance and working limits

### Texture size and storage

All eight working layers are allocated at the document resolution. Large textures therefore cost more than a single flattened image.

| Resolution | Approximate layered project size | Approximate RGBA PNG size |
|---|---:|---:|
| 1024 × 1024 | 32 MiB | 4 MiB |
| 2048 × 2048 | 128 MiB | 16 MiB |
| 4096 × 4096 | 512 MiB | 64 MiB |
| 8192 × 8192 | 2 GiB | 256 MiB |

The writer uses effectively uncompressed data. RGB PNG output is roughly three quarters of the RGBA size. These figures exclude geometry, history files, and other application resources.

At 8192 × 8192, painting layers and working buffers can require approximately 4.7 GiB, with additional memory needed by Modeler, geometry, and the GPU. Creating or opening another large document can temporarily require more.

### Keeping interaction responsive

- Keep Fast Preview enabled while painting; disable it for detail inspection.
- Use the smallest texture resolution suitable for the asset.
- Use the 30-second minimum save option when stroke-end disk writes interrupt the workflow.
- If appropriate, disable image auto-save and save the PNG manually. Layered safety saves still occur.
- Keep enough free space for large projects and temporary history.
- Enable only the symmetry axes you need; reflected passes add work.
- Test dense geometry at a modest texture resolution before increasing both density and image size.

Image creation, imports, and saving are synchronous and can pause interaction. Fast Preview improves display cost but does not make full-resolution saves or history snapshots smaller.

### Geometry and display limits

| Area | Limit or behaviour |
|---|---|
| UV range | Complete mapping within 0–1; no UDIM workflow |
| Object layers | Prepared primary layer only; other layers do not participate in painting occlusion |
| Mesh capture | Up to 2,000,000 triangles, subject to available memory |
| Polygon shape | Convex polygons; triangulate concave polygons first |
| Subdivision surfaces | Painting uses the control cage, which may differ from the smoothed display |
| Viewport size | Maximum 4096 pixels per side, independent of texture resolution |
| Clipping | Triangles crossing clipping planes may not receive paint |
| Working layers | Eight fixed layers |
| Input | No pressure-sensitive brush response |
| Colour | 8-bit image painting without advanced colour management |

The triangle ceiling is not a guarantee of interactive speed or a guarantee against every host-specific failure. GPU support, memory, UV layout, and the host viewport all affect behaviour.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Create Texture Image is unavailable or fails | Prepare the current mesh and UV map; use an existing writable folder and a filename ending in `.png`; check free memory and disk space. |
| Painting is not visible | Check active layer, visibility, opacity, strength, preview toggle, UV preparation, and whether an opaque layer covers the result. |
| Eraser appears ineffective | Make sure the pixels belong to the active layer. Erasing an empty Paint layer does not remove Imported Image underneath. |
| Alpha makes almost no marks | White permits influence and black blocks it. Try Invert Alpha, increase strength, or remove the alpha to test an ordinary brush. |
| Thumbnail selection is difficult | Use the Preset dropdown, then verify the directory and available files. |
| Mouse wheel does not scroll presets | Place the pointer inside the gallery; try its right scrollbar. A short list may have no scroll range. Host/DPI behaviour can affect event delivery. |
| Added preset files do not appear | Select Alpha Content Directory again to rescan. Subfolders are not scanned. |
| Ink controls are disabled | Set Mode to Ink / Stamp. |
| Ink guide is visible but nothing paints | Hold LMB over both the stencil footprint and the prepared mesh. Check source alpha, brush alpha, strength, and active-layer visibility. |
| Ink handles are offscreen | Use Center / Fit Stamp or edit the centre and scale numerically. |
| Symmetry misses a region | Check object-space centring and reflected triangle correspondence, including triangulation. Read the tool status for unmatched faces. |
| Mirror copies in the wrong direction | The sign indicates the destination: X - receives from positive X; X + receives from negative X. |
| Back surfaces receive unwanted paint | Disable No Depth and check whether symmetry is intentionally painting a hidden counterpart. |
| No Depth does not look strongly transparent | It uses only 10% transparency per surface. Overlap and underlying native geometry affect the appearance. |
| Wireframe colour differs from the sketch colour | Disable the custom Wireframe Color checkbox and use a native viewport mode that shows sketch lines. |
| Material remains unchanged while the overlay updates | Save the linked PNG, verify the material uses that working image and UV map, and reload the image if automatic refresh failed. |
| Export succeeded but later auto-saves go elsewhere | Export PNG does not change the internal linked PNG path. |
| Project saves but PNG does not update | Check Auto-save Texture Image and Save Timing, or use Save Texture Now. |
| Project refuses to open | Prepare the original geometry and UV map. Geometry, polygon ordering, position, or UV changes can invalidate the stored signature. |
| Painting pauses on stroke release | Large project/PNG saves are synchronous. Try Fast Preview, less frequent saving, or a smaller texture. |
| Old polygon-edge gaps remain visible | Existing marks already stored in the image are not automatically repaired. Undo the affected stroke if available, or repaint the area. |
| Modeler closes on a dense mesh | Reproduce with a smaller mesh/texture, check memory and disk availability, and retain the object and diagnostics for investigation. |

### Diagnostics

For a reproducible problem, record the operation, texture resolution, approximate triangle count, viewport type, and whether symmetry, No Depth, Fast Preview, or image auto-save was enabled.

Optional diagnostic logging is enabled by setting the environment variable **`TPN_DIAGNOSTICS=1` before launching Modeler**. The log is appended to:

```text
%TEMP%\TexturePaintNative2026_diagnostic.log
```

Remove the variable and restart Modeler to disable logging. The diagnostic filename is an internal name and does not change the visible tool name.

## Package contents and development

| Path | Contents |
|---|---|
| `3A_TexturePaint.p` | Windows x64 plugin binary |
| `presets/` | Bundled brush alpha images |
| `example/` | Sample objects and texture |
| `src/` | Plugin and painting engine source |
| `tests/` | Engine and integration test harnesses |
| `build_windows.bat` | Windows build recipe |
| `LICENSE.txt` | Original code and documentation licence |

The source build requires a separate LightWave SDK and a suitable Windows C toolchain. The package provides a Visual Studio command-line recipe:

```bat
build_windows.bat "C:\path\LightWaveSDK"
```

The SDK is not included. Test harnesses have different requirements; some use Python and GCC, while native-interface and OpenGL harnesses need SDK headers or graphics libraries. Refer to the supplied test files when building them.

The implementation has been checked with compilation and automated harnesses outside LightWave. Such checks do not replace host testing of Numeric layout, mouse input, image refresh, codecs, or GPU behaviour. Test a small UV-mapped object before relying on the tool for a large production asset.

Original code and documentation are covered by the supplied MIT licence. Do not assume that this grants rights to the LightWave SDK or separately supplied artwork. The plugin is not affiliated with or certified by LightWave Digital.

## Glossary

| Term | Meaning in this tool |
|---|---|
| **Alpha channel** | Per-pixel transparency in an image or layer |
| **Brush alpha** | Image mask controlling where a brush applies paint |
| **Composite** | Flattened result of the visible layers and their opacities |
| **Ink stencil** | Image guide projected from viewport space during Ink painting |
| **Linked PNG** | Internally stored image destination used by Save Texture Now and image auto-save |
| **Prepared mesh** | Captured geometry and UV data used by the painting engine |
| **Texel** | A pixel in the texture image |
| **UV map** | Coordinates connecting mesh positions to image positions |
| **UV island** | A connected region of the unwrapped UV layout |
| **Viewport pixel** | Screen-space unit used by the brush radius |
