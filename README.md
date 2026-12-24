<p align="center">
  <a href="https://modsoft.tools/pro-workflow-tools/"><img src="https://modsoft.tools/assets/pro-workflow-tools/Ribbon.png" width="112" alt="Pro Workflow Tools ribbon"></a>
</p>
<h1 align="center">Pro Workflow Tools</h1>
<p align="center">
  <strong>An Unreal Engine plugin featuring various powerful hotkey-focused level editor extensions for environment artists and world builders.</strong><br>
  <strong>v1.0.0</strong>　·　UE 5.6 / 5.7 / 5.8 / 5.9　·　<a href="#custom-engine-builds-and-nvrtx">NvRTX 5.8 / 5.9</a>
</p>
<p align="center">
  <a href="https://modsoft.tools/pro-workflow-tools/">Website &amp; videos</a> ·
  Fab (coming soon) ·
  <a href="https://discord.gg/jHBFpKqt8c">Discord</a> ·
  <a href="https://github.com/modsoft/pro-workflow-tools/issues/new">Report a bug</a>
</p>

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_Sizzle_01.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_Sizzle_01.jpg" width="800" alt="Pro Workflow Tools in Unreal Editor"><br>▶ Watch the showcase (1:15)</a>
</p>

## About

After years of working with various DCC applications and game engines at AAA studios, I wanted to bring some of my favorite workflows and features into Unreal Engine.

I originally built Pro Workflow Tools to speed up iteration and reduce friction in my own Level Editor workflow. I’m now sharing this collection of tools to help artists, designers, and developers spend less time clicking and more time creating.

**[Installation](#installation)　·　[Shortcuts](#shortcuts)　·　[Settings](#settings)　·　[Custom builds](#custom-engine-builds-and-nvrtx)　·　[Localization](#localization)　·　[Support](#report-a-bug)**

## Installation

Pro Workflow Tools runs in the editor only. A matching prebuilt plugin works with Blueprint-only projects too. Close the editor and choose one installation method.

### From Fab

Once the plugin is in your Fab library, open **Epic Games Launcher → Unreal Engine → Library → Fab Library**. Find **Pro Workflow Tools**, click **Install to Engine**, choose your Unreal version and click **Install**. [Epic’s plugin installation guide](https://dev.epicgames.com/documentation/unreal-engine/install-unreal-engine)

### From a ZIP

Unzip the package for your engine version. Copy the entire `ProWorkflowTools` folder into your project’s `Plugins` folder. Create it if needed. Check that the descriptor sits here, without an extra folder in between.

```text
YourProject/
├── YourProject.uproject
└── Plugins/
    └── ProWorkflowTools/
        ├── ProWorkflowTools.uplugin
        ├── Binaries/
        ├── Config/
        ├── Content/
        ├── Resources/
        └── Source/
```

**Updating a ZIP install?** Close the editor and replace the previous plugin folder. Keep just one copy installed, either in the project or in the engine.

### Enable the plugin

1. Open your project and go to **Edit → Plugins**.
2. Search for **Pro Workflow Tools**, enable it and restart the editor.
3. Look for the blue **W** in the Level Editor toolbar. Click it to reopen the welcome window. Turn on the tools you want and click a hotkey to change it.

Using a studio build or NvRTX? [Build the plugin against your editor](#custom-engine-builds-and-nvrtx).

## Shortcuts

Use **Selection Mode** and keep your cursor over the level viewport. These are the default bindings. The bar at the bottom of the viewport shows the controls for the active tool.

| I want to… | Start here |
| :--- | :--- |
| [Draw or edit a decal](#interactive-decal-placement) | `J` |
| [Stretch a mesh from one end](#bounding-box-scale) | `R` then `B` |
| [Pick and apply material overrides](#material-clipboard) | Hold `Tab` |
| [Tile a mesh or paint a modular kit](#actor-grid-paint) | `T` |
| [Edit inside a group](#super-groups) | `Enter` / `Shift+Enter` |
| [Select similar actors in an area](#dcc-standard-control-scheme) | `Ctrl+Shift` + drag |
| [Transform around individual origins](#transforms-and-snapping) | Hold `Ctrl+Shift` |
| [Make fine adjustments](#transforms-and-snapping) | Hold `Shift` |
| [Repeat a transform, duplicate in place or unhide a batch](#duplicate-and-hide) | `Shift+D` · `Ctrl+D` · `Ctrl+Alt+H` |

**LMB** left mouse button　·　**MMB** middle mouse button　·　**RMB** right mouse button　·　**Scroll** mouse wheel

## Interactive Decal Placement

Select a decal material in the Content Browser, point at a wall and press `J`. Click to stamp it or drag it out to size. For something like a long water stain, I’ll usually start at the top of the wall, drag down to the ground, then scroll through a few variations.

**No decals handy?** With no decal collections enabled, click **Set Up Decals** in the welcome window. This creates or reuses an example decal material, adds it to the `PWF_ExampleDecals` collection and registers that collection in **Plugin Settings → Decal Placement → Collections → Decal Collections**.

For your own library, add Content Browser Collections to that list. Enable **Include Subcategories** to browse each child collection separately.

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_Decal_01.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_Decal_01.jpg" width="540" alt="Interactive Decal Placement in Unreal Editor"><br>▶ Watch Interactive Decal Placement (0:23)</a>
</p>

| Place and edit | Action |
| :--- | :--- |
| `LMB` / drag | Stamp a decal or draw it to size. Drag the outline of a placed decal to resize it. |
| `MMB` | Edit a scene decal. Middle-click empty space to return to placement. |
| `Shift+MMB` | Pick up a decal’s material, size, flips, opacity and sort order for the next stamp. |
| Tap `Alt` | Switch between corner and center placement. Hold it during a drag to reverse that choice temporarily. |
| `Shift` / `Ctrl` during a drag | Keep proportions / rotate. When editing, drag a corner for these controls. |
| `Space` | Move the preview while drawing. To move a placed decal, hold Space and drag inside it with LMB or MMB. |
| `X` / `Z` | Flip horizontally / vertically. |
| `C` | Toggle **Fit Surface**. Tilts the decal to follow the surface across its footprint. Off by default. |
| `R` / `Backspace` | Toggle random rotation / reset placement adjustments for the next stamp. |
| `Esc` / `J` | Step back through the current edit or preview / exit the tool directly. |

| Scroll | Adjust |
| :--- | :--- |
| `Scroll` / `Tab+Scroll` | Decal / collection category |
| `Shift+Scroll` / `Ctrl+Scroll` | Size / rotation |
| `W+Scroll` | Projection depth. Reduce it if a decal bleeds through a thin wall. |
| `T+Scroll` / `S+Scroll` | Opacity / sort order |

Hold `RMB` to fly around without adjusting the decal.

Click a value in the bottom bar to type an exact size, angle, depth, opacity or sort order. Try `256 x 128` for size or `75%` for opacity. Press `Enter` to apply or `Esc` to cancel the field.

With one decal selected, `J` opens it for editing. By default, the next stamp inherits its properties and the decal stays selected when you exit. Both options are under **Decal Placement → Selection**.

## Bounding Box Scale

Select a mesh, press `R` for Scale, then `B`. Grab the end of a wall and stretch it to meet the next piece. The opposite end stays put. Use **Faces**, **Edges** and **Corners** in the bottom bar to choose which handles you see.

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_BoxScale_01_br.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_BoxScale_01_br.jpg" width="540" alt="Bounding Box Scale in Unreal Editor"><br>▶ Watch Bounding Box Scale (0:22)</a>
</p>

| While dragging a handle | Action |
| :--- | :--- |
| `Alt` | Scale from the center. |
| `Ctrl` | Scale uniformly. |
| `Shift` | Slow down for a finer adjustment. |
| `V` | Snap to a vertex on another mesh. |
| `B` after releasing | Return to the regular Scale gizmo. |

Face handles use the **translation grid**. Edges and corners use **scale snapping**, including percentage mode.

A flat plane doesn’t need handles through its thickness. **Flat Axis Detection Ratio** looks at the asset’s original proportions, so scaling a box down in the level keeps its handles available. Set the ratio to `0` to keep handles on thin assets.

Work with one actor or component at a time. For a Blueprint or Level Instance, select the mesh component you want to scale.

## Material Clipboard

Hold `Tab` and pick a material right off a mesh. To change the brick across a whole building, select the walls and click a brick slot on any one of them. Slots match **by name**, so the glass and trim can stay as they are.

| Hold `Tab` | Action |
| :--- | :--- |
| `MMB` | Pick the material or material instance under the cursor. |
| `LMB` / double-click `LMB` | Apply to matching slots / every slot. |
| `RMB` / double-click `RMB` | Clear overrides on matching slots / every slot. |

Release `Tab` to finish. Instanced meshes and foliage aren’t supported by Material Clipboard.

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_MatClip_03.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_MatClip_03.jpg" width="540" alt="Material Clipboard in Unreal Editor"><br>▶ Watch Material Clipboard (0:05)</a>
</p>

## Actor Grid Paint

Select a mesh in the level and press `T`. Drag along a face to tile copies on its local grid. You can do the same with a decal to repeat it along a surface.

**Building a fence?** Select a post and a few fence sections in the level. Pick the piece you want to build from **last**, then press `T`. Scroll through your selection as you paint. The grid follows the last piece you placed, so you can switch from a post back to a long section without rebuilding the grid.

| Start with | What happens |
| :--- | :--- |
| Meshes in the Content Browser and nothing selected in the level | Point at a surface. The first piece you place establishes the grid. |
| One Static Mesh Actor and two or more meshes in the Content Browser | Build from the actor and scroll through the selected variations. For a reusable kit, put the source mesh and its variations in a Collection. |
| Several Static Mesh Actors in the level | The selection becomes your palette, including each piece’s scale and material overrides. The original palette actors are protected. |

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_GridPaint_01.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_GridPaint_01.jpg" width="540" alt="Actor Grid Paint in Unreal Editor"><br>▶ Watch Actor Grid Paint (0:06)</a>
</p>

| While painting | Action |
| :--- | :--- |
| `LMB` / drag | Place a piece, replace the highlighted piece or paint a run. |
| `Scroll` / `Tab+Scroll` | Cycle variations / switch between available collections. |
| `MMB` | Pick a mesh from the scene, including its scale and material overrides. Scroll once to return to your previous brush. |
| `Shift+LMB` | Erase matching tiles. |
| `Ctrl+LMB` | Fill a straight line from the last painted cell. Check the outlines and count before clicking. |
| `B` | Edit the grid’s tile bounds. |
| `Ctrl+Z` | Undo a placement, stroke or swap. |
| `T` / `Esc` | Exit Grid Paint. |

**Fit a smaller piece.** Move the cursor within a cell to choose which side a half-width wall sits on. Scrolling changes the preview. Placing a piece changes the grid.

**Replace a piece.** Hover over a matching actor until you see corner brackets. Scroll to a different mesh and click. A swap keeps the target actor’s material overrides where slot names match. A new placement uses the brush’s materials. Mesh variations and picking work with ordinary Static Mesh Actors. Decals, instances and Blueprint components have more limited support.

**Adjust the spacing.** If a wall has trim sticking out past the seam, press `B` and drag a face back to the edge you want to tile from. Hold `V` to snap to a vertex. Use `Backspace` to reset to the original bounds or `Ctrl+Z` to undo an adjustment. Redo with `Ctrl+Y` or `Ctrl+Shift+Z`. Press `B` again to apply or `Esc` to cancel.

> [!IMPORTANT]
> Applying tile bounds to a static mesh stores them on the **mesh asset**. Other placements of that mesh will use the new spacing. The geometry stays the same.

Hold `RMB` and scroll to change camera speed while painting.

**Prevent Intersect** checks collision before placing a piece. It can miss geometry without collision.

<details>
<summary>Why did my line or brush stroke stop?</summary>

When you see **Limit reached**, click to place the preview and continue from the last piece. A line stops at 256 placements, 1,024 cells or 500 m, whichever comes first. With **Prevent Intersect** on, a line checks up to 32 positions.

A drag stops after 1,024 changes. Release the mouse and drag again to continue.

</details>

## Super Groups

Edit a locked group much like a Level Instance. I like this for a dressed storefront. Step inside, dim the rest of the street and move the signs around. Anything you add while editing joins the group.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+G` | Group the selection. By default, the last selected actor sets the pivot. |
| `Enter` / double-click a member | Enter the group. Double-click a nested member to step into its group. |
| `Shift+Enter` | Finish editing and exit the group. |

**Visualize Editing** dims everything outside the group. **Restrict Selection** keeps you from picking actors outside it. Switch either one independently in the bottom bar.

Under **Super Groups → Group Creation**, you can nest new groups in Outliner folders. Find pivot icons under **Show → Advanced → Group Pivot Icons**. Game View (`G`) hides them.

<p align="center">
  <a href="https://modsoft.tools/media/pro-workflow-tools/player/Vid_SuperGroup_01.mp4"><img src="https://modsoft.tools/media/pro-workflow-tools/player/Vid_SuperGroup_01.jpg" width="540" alt="Super Groups in Unreal Editor"><br>▶ Watch Super Groups (0:17)</a>
</p>

## DCC Standard Control Scheme

If you’re used to dragging a selection box in a DCC app, I highly recommend trying this. In the perspective viewport, drag with the left mouse button to select. Alt navigation, RMB look and WASD flight still work as usual.

| Selection | Action |
| :--- | :--- |
| `LMB` drag | Replace the selection. |
| `Shift+LMB` drag | Add to it. |
| `Ctrl+LMB` drag | Subtract from it. Ctrl-click a selected actor to deselect just that one. |
| `Ctrl+Shift+LMB` drag | **Select Similar**. Add only actors matching the meshes or classes in your current selection. |
| `Shift+LMB` click | Make an already selected actor the active pivot. This also works with DCC controls off. |

Select one fence post, then `Ctrl+Shift` drag across the whole fence. You’ll pick up the matching posts and leave the rails alone. Shift-click the post you want as the pivot before grouping.

[▶ Watch Select Similar (0:05)](https://modsoft.tools/media/pro-workflow-tools/player/Vid_SelectSimilar_02.mp4)

## Transforms and snapping

**Per-Actor Origin Transforms**

Select a row of rotated chairs. Hold `Ctrl+Shift` while rotating (`E`) or scaling (`R`) to use each chair’s own pivot. With Move (`W`) in Local space, each chair slides along its own axes. In World space they all move in the same direction. In Parent space they follow their parents’ axes. A locked group moves as one piece.

[▶ Watch Per-Actor Origin Transforms (0:17)](https://modsoft.tools/media/pro-workflow-tools/player/Vid_PerActorTransform.mp4)

**Precision Transforms**

With DCC controls enabled, hold `Shift` before or during a gizmo drag to work at `10%` speed. Snapping keeps its usual increments. Add `Ctrl` to switch to individual origins at normal speed. If you use Shift to move the camera with an actor, rebind **Precision Modifier** or turn off **Precision Transforms**.

[▶ Watch Precision Transforms (0:07)](https://modsoft.tools/media/pro-workflow-tools/player/Vid_Precision01.mp4)

**Snap hotkeys**

Tap your Unreal grid, rotation, scale, surface or 2D layer snap shortcut to toggle it. Hold it to temporarily reverse the setting, then release to restore it. A key used during a drag is always temporary. In UE 5.8 and later, try `X` for **Toggle Current TRS Snap** or `Z` for **Surface Snapping**. You can assign the other shortcuts in Keyboard Shortcuts.

**Global Snap Toggle** starts unbound. Assign it in Keyboard Shortcuts for one hold key that follows the active handle. It also works on Box Scale and Grid Paint bounds. Surface snapping stays as you set it.

## Duplicate and hide

| Shortcut | Action |
| :--- | :--- |
| `Shift+D` | **Duplicate with Last Transform**. Move a column one bay over, then press repeatedly to continue the row. Rotation and scale repeat too. |
| `Ctrl+D` | **Duplicate in Place**. Removes the usual grid nudge from **Edit → Duplicate**. Alt-drag still duplicates as usual. |
| `H` then `Ctrl+Alt+H` | **Show Last Hidden**. Hide actors in batches with H. Bring back the most recent batch first, then press again to work backwards. |

[▶ Watch Duplicate with Last Transform (0:10)](https://modsoft.tools/media/pro-workflow-tools/player/Vid_DupeWLastTarns.mp4)

## Settings

**Enable only the features you want.** Click the blue **W** to turn individual tools on or off. For more options, click the arrow beside the blue **W** and choose **Plugin Settings**, or go to **Editor Preferences → Plugins → Pro Workflow Tools**.

- **Shortcuts** — Click a key on the welcome screen or open **Editor Preferences → Keyboard Shortcuts**. Search for the command name. Set **Material Clipboard Hold Key**, **Precision Modifier** and **Per-Actor Origin Modifier** in Plugin Settings. The **Ctrl +** checkbox beside the modifier lets you use the key on its own or as a chord.
- **Appearance** — Change **Tools Accent Color** under **Viewport Overlays**. Box Scale has its own cage color, handle color and size.
- **Shared projects** — Most tool defaults live in `Config/DefaultEditor.ini`. Your welcome window, viewport toggles and Decal Collections list are saved per user for this project.

<details>
<summary>View the welcome window and hotkeys</summary>

<p align="center">
  <a href="https://modsoft.tools/assets/pro-workflow-tools/feature-settings.png"><img src="https://modsoft.tools/assets/pro-workflow-tools/feature-settings.png" width="540" alt="Pro Workflow Tools welcome window with feature switches and editable shortcuts"></a>
</p>

The welcome window shows your current shortcuts. Yours may differ from the screenshot. See [Shortcuts](#shortcuts) for the defaults.

</details>

### Custom editor modes

Switching out of **Selection Mode** puts the tools away so other modes can use their own controls. If your studio has a custom editor mode that leaves left-drag free, add it under **Viewport Controls → DCC Standard Control Scheme → Custom Editor Modes**. This opts that mode into marquee selection only.

## Custom engine builds and NvRTX

For a source-built editor, including **NvRTX 5.8 and 5.9**, use the plugin source for the matching Unreal version. Build it with the same engine branch your team uses. A launcher DLL can be incompatible even when the version numbers match.

<details>
<summary><strong>Build from source on Windows</strong></summary>

1. Close Unreal Editor. Copy the plugin into `YourProject/Plugins/ProWorkflowTools/` in a C++ project. Keep `Source`, `Content`, `Resources`, `Config` and the `.uplugin` file together.
2. If you started with a prebuilt package, remove only that copy’s `Binaries` and `Intermediate` folders. Set `"Installed": false` in `ProWorkflowTools.uplugin` if needed.
3. Generate project files with the custom engine. Build **Development Editor** for **Win64** in Visual Studio, or run the following from the engine root. Substitute your project’s Editor target and full project path.

```bat
Engine\Build\BatchFiles\Build.bat YourProjectEditor Win64 Development -Project="D:\Projects\YourProject\YourProject.uproject" -WaitMutex
```

4. Open the project with that same editor. Enable **Pro Workflow Tools** under **Edit → Plugins**, then restart.

For a Blueprint-only project, use a plugin package compiled against that exact editor. If your studio distributes its own engine, the build team can include the plugin under `Engine/Plugins/Editor/ProWorkflowTools/` instead.

</details>

## Localization

Pro Workflow Tools follows **Editor Preferences → Region & Language → Editor Language**. Restart the editor after changing languages. **Use Localized Property Names** also affects how Unreal displays settings.

English · 日本語 · 한국어 · 简体中文 · Français · Deutsch · Polski · Русский

## Report a bug

[Open a GitHub issue](https://github.com/modsoft/pro-workflow-tools/issues/new) or choose **Report Bug** from the toolbar dropdown.

For a custom build, include the first compiler error if the plugin fails to build.

Please include your **Unreal version and branch**, **plugin version** (toolbar → **About Pro Workflow Tools**), what you selected, the keys you pressed and what happened. A short clip helps a lot. For translation issues, include your editor language and a screenshot.

For questions or workflow suggestions, [join us on Discord](https://discord.gg/jHBFpKqt8c).

---

[Back to shortcuts](#shortcuts)　·　[Pro Workflow Tools](https://modsoft.tools/pro-workflow-tools/)　·　[modsoft.tools](https://modsoft.tools/)

Copyright © 2026 Trey McNair. All rights reserved.
