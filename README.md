<p align="center">
  <a href="https://modsoft.tools/pro-workflow-tools/"><img src="https://modsoft.tools/assets/pro-workflow-tools/Ribbon.png" width="112" alt="Pro Workflow Tools ribbon"></a>
</p>
<h1 align="center">Pro Workflow Tools</h1>
<p align="center">
  <strong>A collection of hotkey-driven tools for environment artists and world builders working in Unreal Engine’s Level Editor.</strong><br>
  <a href="CHANGELOG.md"><strong>v1.0.0</strong></a>　·　UE 5.6 / 5.7 / 5.8 / 5.9　·　<a href="#compiling-for-custom-editors">NvRTX</a>
</p>
<p align="center">
  <a href="https://modsoft.tools/pro-workflow-tools/">Website &amp; videos</a> ·
  <a href="#from-fab">Install from Fab</a> ·
  <a href="https://discord.gg/jHBFpKqt8c">Discord</a> ·
  <a href="https://github.com/modsoft/pro-workflow-tools/issues/new">Report a bug</a>
</p>

## About

After years of working with various DCC applications and game engines at AAA studios, I wanted to bring some of my favorite workflows and features into Unreal Engine.

I originally built Pro Workflow Tools to speed up iteration and reduce friction in my own Level Editor workflow. I’m now sharing this collection of tools to help artists, designers, and developers spend less time clicking and more time creating.

**[Setup](#setup)　·　[Hotkeys](#hotkeys)　·　[Settings](#settings)　·　[Custom builds](#compiling-for-custom-editors)　·　[Localization](#localization)　·　[Support](#report-a-bug)**

## Setup

### From Fab

Once the plugin is in your Fab library, open **Epic Games Launcher → Unreal Engine → Library → Fab Library**. Find **Pro Workflow Tools**, click **Install to Engine**, choose your Unreal version and click **Install**. [Epic’s plugin installation guide](https://dev.epicgames.com/documentation/unreal-engine/install-unreal-engine)

### Enable the plugin

1. Open your project and go to **Edit → Plugins**.
2. Search for **Pro Workflow Tools**, enable it and restart the editor.
3. Look for the blue **W** icon in the Level Editor toolbar.

### Compiling for Custom Editors

For source-built editors, including **NvRTX**, you must recompile the plugin against your engine version.

1. [Install from Fab](#from-fab) into a Launcher build with the same Unreal major and minor version.
2. Close the editor. Copy the entire `ProWorkflowTools` folder from the Launcher build’s `Engine/Plugins/Marketplace/` into either `YourProject/Plugins/` (recommended) or `YourCustomEngine/Engine/Plugins/Marketplace/`.
3. Delete `Intermediate` and `Binaries` from the copied plugin folder.
4. Rebuild the editor manually, or launch your custom editor and accept the prompt to rebuild the plugin.

<details>
<summary><strong>Windows build instructions</strong></summary>

Default Fab plugin folder on Windows — `C:\Program Files\Epic Games\UE_<version>\Engine\Plugins\Marketplace\`

**Build for a C++ project**

1. In the copied plugin folder, remove only the copied `Binaries` and `Intermediate` folders. (Launcher binaries may be incompatible even when version numbers match.)
2. Set `"Installed": false` in the copied `ProWorkflowTools.uplugin` if needed. Generate project files with your custom engine.
3. Build **Development Editor** for **Win64** in Visual Studio, or run this command from the custom engine root. Substitute your project’s Editor target and full project path.

```bat
Engine\Build\BatchFiles\Build.bat YourProjectEditor Win64 Development -Project="D:\Projects\YourProject\YourProject.uproject" -WaitMutex
```

For a **Blueprint-only project**, use a plugin package compiled against that exact editor version. If your studio distributes its own engine, ask the build team to include the plugin in the engine build.

</details>

## Hotkeys

These are the default bindings to initiate each primary tool or action. For some tools, there is a UI overlay at the bottom of the viewport that shows additional controls for the active tool.

|  Tool | Hotkey |
| :--- | :--- |
| [Interactive Decal Placement](#interactive-decal-placement) | `J` |
| [Bounding Box Scale](#bounding-box-scale) | `R` then `B` |
| [Material Clipboard](#material-clipboard) | Hold `Tab` |
| [Actor Grid Paint](#actor-grid-paint) | `T` |
| [Enter/Exit Super Groups](#super-groups) | `Enter` / `Shift+Enter` |
| [Select Similar Marquee](#dcc-standard-control-scheme) | `Ctrl+Shift` + drag |
| [Per-Actor Origin Transform](#transforms) | Hold `Ctrl+Shift` |
| [Precision Transform](#transforms) | Hold `Shift` |
| [Duplicate with Last Transform](#transforms) | `Shift+D` |
| [Duplicate in Place](#transforms) | `Ctrl+D` |

## Interactive Decal Placement

Drag, stamp, and edit decals in the scene. Press `J` to use your Content Browser selection, edit a selected decal in the level, or browse your decal collections with the scroll wheel.

**Set Up Decal Collections**

If you haven’t set up any decal collections yet, click the blue **W** in the viewport toolbar and select **Set Up Decals**. Click **Create** to make an example material in your project’s `Content/ProWorkflowTools` folder. The tool adds it to the `PWF_ExampleDecals` collection and registers the collection in **Plugin Settings → Decal Placement → Collections → Decal Collections**.

Add Content Browser Collections to that list. Enable **Include Subcategories** to automatically include nested collections.


| Hotkey / Modifier   | Action |
| :--- | :--- |
| `LMB` / drag | Click to start creating a decal. Drag to control size. |
| `MMB` | Select/Edit a scene decal. Middle-click empty space to return to placement. |
| `Shift+MMB` | Pick a decal’s material and properties for the next placement. |
| Tap `Alt` | Toggle center / corner placement. Hold `Alt` to invert. |
| `Shift` / `Ctrl` during a drag | Lock aspect ratio / rotate |
| `Space` | Hold to move the decal while placing or editing.         |
| `X` / `Z` | Mirror horizontally / vertically. |
| `C` | Toggle **Fit Surface** mode.  |
| `R` / `Backspace` | Toggle random rotation / reset placement adjustments for the next stamp. |
| `Esc` / `J` | Back out of the current edit or preview / exit the tool. |

| Hotkey / Modifier | Action |
| :--- | :--- |
| `Scroll` / `Tab+Scroll` | Change decal / change category |
| `Shift+Scroll` / `Ctrl+Scroll` | Size / rotation |
| `W+Scroll` | Depth. Reduce it if a decal bleeds through a thin wall. |
| `T+Scroll` / `S+Scroll` | Alpha / sort order |



## Bounding Box Scale

While using the Scale gizmo, press `B` to toggle Box Scale mode. Use the bottom bar to show or hide **Faces**, **Edges**, and **Corners**. Dragging face handles respects the relative grid snap settings. Edge and corner handles respect **scale snapping**.

| While dragging a handle | Action |
| :--- | :--- |
| `Alt` | Scale from the center. |
| `Ctrl` | Scale uniformly. |
| `Shift` | Slow down for a finer adjustment. |
| `V` | Snap to a vertex on another mesh. |
| `B` after releasing | Return to the regular Scale gizmo. |

> [!TIP]
> **Flat Axis Detection Ratio** looks at the asset’s original proportions, and will not show handles for axes that are thinner than a certain threshold. For example, flat ground or thin wall assets won't display handles on their thinnest axes. Adjust to match your content, or set the ratio to `0` to keep handles on thin assets.

## Material Clipboard

Hold `Tab` to pick, apply, or clear a material on all matching slots under the cursor on your selection. Easily control Material Overrides on hundreds of actors with a single hotkey.

| Hold `Tab` | Action |
| :--- | :--- |
| `MMB` | Pick the material or material instance under the cursor. |
| `LMB` / double-click `LMB` | Apply to matching slots / every slot. |
| `RMB` / double-click `RMB` | Clear overrides on matching slots / every slot. |

> [!IMPORTANT]
> Slots match across actors **by slot name**. If several selected meshes have a `Window` slot, they’ll all update together.

## Actor Grid Paint

Select a mesh in the level, press `T`, and drag to tile it along a local grid. The grid follows the last mesh you selected or placed and favors the axis you’re looking at.

Select multiple meshes in the level or Content Browser to build a palette. Scroll through it as you paint.

| While painting | Action |
| :--- | :--- |
| `LMB` / drag | Place a new actor or replace the highlighted piece. |
| `Scroll` / `Tab+Scroll` | Cycle through the palette / switch between available collections. |
| `MMB` | Pick a mesh from the scene (including its scale and material overrides.) |
| `Shift+LMB` | Erase |
| `Ctrl+LMB` | Fill a straight line from the last painted cell |
| `B` | Edit the asset's tile bounds  |
| `Ctrl+Z` | Undo |
| `T` / `Esc` | Exit Grid Paint. |

> [!IMPORTANT]
> Custom tile bounds are stored on the **mesh asset** as Custom User Data. Other placements of that mesh will use the new spacing. This is useful when details like trim stick out past the edge you want to tile from.

> [!NOTE]
> **Prevent Intersect** checks for overlap using the threshold you set. It won’t detect geometry without collision.

## Super Groups

Super Groups extends Unreal’s existing groups. You can enter, isolate, and edit nested groups much like you would a Level Instance. Think of them as lightweight Level Instances stored directly in your level.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+G` | Group the selection. By default, the last selected actor sets the pivot. |
| `Enter` / double-click a member | Enter the group. Double-click a nested member to step into its group. |
| `Shift+Enter` | Finish editing and exit the group. |

**Visualize Editing** dims everything outside the group. **Restrict Selection** keeps you from picking actors outside it. Switch either one independently in the bottom bar.

Under **Super Groups → Group Creation**, you can nest new groups in Outliner folders. Find pivot icons under **Show → Advanced → Group Pivot Icons**. Game View (`G`) hides them.

## DCC Standard Control Scheme

A simple but powerful control scheme conversion for Unreal that brings DCC standard marquee select, add, and subtract controls. I highly recommend trying this. In the perspective viewport, it changes `LMB`/`Ctrl+LMB` drag default behavior to select/deselect via marquee, among various other changes.

| Selection | Action |
| :--- | :--- |
| `LMB` drag | Replace the selection. |
| `Shift+LMB` drag | Add to it. |
| `Ctrl+LMB` drag | Subtract from it. Ctrl-click a selected actor to deselect just that one. |
| `Ctrl+Shift+LMB` drag | **Select Similar**. Add only actors matching the meshes or classes in your current selection. |
| `Shift+LMB` click | Make an already selected actor the active pivot. This also works with DCC controls off. |


## Transforms

| Feature | Hotkey | Description |
| :--- | :--- | :--- |
| Per-Actor Origin Transforms | Hold `Ctrl+Shift` | Rotate or scale around each actor’s pivot. Move along each actor’s axes in Local space. |
| Precision Transforms | Hold `Shift` | Drag the gizmo at 10% speed with DCC controls enabled. |
| Snap Toggle | `X` (UE 5.8+) | Tap to toggle snapping for the active transform. Hold to invert. |
| Surface Snapping | `Z` (UE 5.8+) | Tap to toggle surface snapping. Hold to invert. |
| Global Snap Toggle | Unbound | Hold to invert snapping for the active handle, including Box Scale and Grid Paint bounds. |
| Duplicate with Last Transform | `Shift+D` | Duplicate the selection and repeat the last move, rotation or scale. |
| Duplicate in Place | `Ctrl+D` | Duplicate without the grid offset. |
| Show Last Hidden | `Ctrl+Alt+H` | Restore actors hidden with `H`, one batch at a time, newest first. |

## Settings

I've designed Pro Workflow Tools as a modular toolkit, so you can enable the features you want and change their hotkeys. Click the blue **W** to see the tool splash page, and turn individual tools on or off. For more options, click the arrow beside the blue **W** and choose **Plugin Settings**, or go to **Editor Preferences → Plugins → Pro Workflow Tools**.

- **Shortcuts** — Click a key on the welcome screen or open **Editor Preferences → Keyboard Shortcuts**. Search for the command name.
- **Appearance** — Change **Tools Accent Color** under **Viewport Overlays**. This affects all tools, the viewport HUD and the mouse pointer.

### Custom editor modes

The DCC Control Scheme and some other tools are designed to work in **Selection Mode** only. However, if your studio has a custom editor mode, you can add it under **Viewport Controls → DCC Standard Control Scheme → Custom Editor Modes**. This will enable the custom CTRL+LMB / selection functions in that editor mode as well.

## Localization

Pro Workflow Tools supports eight languages and follows **Editor Preferences → Region & Language → Editor Language**. (Restart required after changing languages.)

English · 日本語 · 한국어 · 简体中文 · Français · Deutsch · Polski · Русский

## Report a bug

> [!TIP]
> [Open a GitHub issue](https://github.com/modsoft/pro-workflow-tools/issues/new) or choose **Report Bug** from the toolbar dropdown.

Please include your **Unreal version and branch**, **plugin version** (toolbar → **About Pro Workflow Tools**), what you selected, the keys you pressed and what happened. A short clip helps a lot. For translation issues, include your editor language and a screenshot.

For questions, feedback, or workflow suggestions, [join the Discord!](https://discord.gg/jHBFpKqt8c).

---

[Back to shortcuts](#hotkeys)　·　[Pro Workflow Tools](https://modsoft.tools/pro-workflow-tools/)　·　[modsoft.tools](https://modsoft.tools/)

Copyright © 2026 Trey McNair. All rights reserved.
