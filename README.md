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

These are the default hotkeys for each tool. Look at the bottom of the viewport for additional controls while you work.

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

---

## DCC Standard Control Scheme

A simple but powerful control scheme conversion for Unreal that brings DCC standard marquee select, add, and subtract controls. I highly recommend trying this. In the perspective viewport, it changes `LMB`/`Ctrl+LMB` drag default behavior to select/deselect via marquee, among various other changes.

| Hotkey / Modifier | Action |
| :--- | :--- |
| `LMB` drag | Replace the selection. |
| `Shift+LMB` drag | Add to it. |
| `Ctrl+LMB` drag | Subtract from it. Ctrl-click a selected actor to deselect just that one. |
| `Ctrl+Shift+LMB` drag | **Select Similar**. Add only actors matching the meshes or classes in your current selection. |
| `Shift+LMB` click | Make an already selected actor the active pivot. This also works with DCC controls off. |

---

## Interactive Decal Placement

Drag, stamp, and edit decals in the scene. Select a deferred decal material in the Content Browser or a decal in the level and press `J`. If you’ve set up collections, scroll to browse your decals.

**Set Up Decal Collections**

If you don’t have a decal selected or any collections set up, click the blue **W** in the Level Editor toolbar and choose **Set Up Decals**.

Click **Create** to make an example material in your project’s `Content/ProWorkflowTools` folder. This also adds the material to `PWF_ExampleDecals` and registers the collection under **Plugin Settings → Decal Placement → Decal Collections**.

<img src="Docs/Media/decal-collections.jpg" width="80%" alt="Decal Collections settings with PWF_ExampleDecals enabled">

To browse your own decals with the scroll wheel, add your Content Browser collections to this list. Enable **Include Subcategories** to browse nested collections too.

<img src="Docs/Media/interactive-decal-placement-hud.png" width="100%" alt="Interactive Decal Placement controls and hotkeys">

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

**Browsing decals**

Scroll to preview the next or previous decal on the surface under your cursor. Hold `Tab` and scroll to switch categories. The bottom bar shows the current category and decal.

<img src="Docs/Media/decal-browsing.jpg" width="100%" alt="A wall decal preview with the matching Category and Current Decal dropdowns highlighted in the bottom bar">

| Hotkey / Modifier | Action |
| :--- | :--- |
| `Scroll` / `Tab+Scroll` | Change decal / change category |
| `Shift+Scroll` / `Ctrl+Scroll` | Size / rotation |
| `W+Scroll` | Depth. Reduce it if a decal bleeds through a thin wall. |
| `T+Scroll` / `S+Scroll` | Alpha / sort order |

---

## Bounding Box Scale

While using the Scale gizmo, press `B` to toggle Box Scale mode. Use the bottom bar to show or hide **Faces**, **Edges**, and **Corners**. Dragging face handles respects the relative grid snap settings. Edge and corner handles respect **scale snapping**.

<img src="Docs/Media/bounding-box-scale-hud.png" width="44.32%" alt="Bounding Box Scale handles and modifiers">

| Hotkey / Modifier   | Action |
| :--- | :--- |
| `Alt` | Scale from the center. |
| `Ctrl` | Scale uniformly. |
| `Shift` | Slow down for a finer adjustment. |
| `V` | Snap to a vertex on another mesh. |
| `B` after releasing | Return to the regular Scale gizmo. |

You can also click the **Bounding Box Scale** button in the viewport toolbar.

<img src="Docs/Media/bounding-box-shortcut.jpg" alt="Bounding Box Scale button highlighted next to the Scale gizmo in the viewport toolbar">

> [!TIP]
> **Flat Axis Detection Ratio** looks at the asset’s original proportions, and will not show handles for axes that are thinner than a certain threshold. For example, flat ground or thin wall assets won't display handles on their thinnest axes. Adjust to match your content, or set the ratio to `0` to keep handles on thin assets.

---

## Material Clipboard

Hold `Tab` to pick, apply, or clear a material on all matching slots under the cursor on your selection. Easily control Material Overrides on hundreds of actors with a single hotkey.

<img src="Docs/Media/material-clipboard-hud.png" width="56.04%" alt="Material Clipboard controls and hotkeys">

| Hotkey / Modifier | Action |
| :--- | :--- |
| Hold `Tab` | Activate Material Clipboard |
| `MMB` | Pick the material or material instance under the cursor. |
| `LMB` / double-click `LMB` | Apply to matching slots / every slot. |
| `RMB` / double-click `RMB` | Clear overrides on matching slots / every slot. |

> [!IMPORTANT]
> Slots match across actors **by slot name**. If several selected meshes have a `Window` slot, they’ll all update together.

---

## Actor Grid Paint

Select a mesh in the level, press `T`, and drag to tile it along a local grid. The grid follows the last mesh you selected or placed and favors the axis you’re looking at.

Select multiple meshes in the level or Content Browser to build a palette. Scroll through it as you paint.

<img src="Docs/Media/actor-grid-paint-hud.png" width="61.14%" alt="Actor Grid Paint controls and hotkeys">

| Hotkey / Modifier | Action |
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

---

## Super Groups

Super Groups extends Unreal’s existing groups. You can enter, isolate, and edit nested groups much like you would a Level Instance. Think of them as lightweight Level Instances stored directly in your level.

<img src="Docs/Media/super-groups-editing-hud.png" width="50.95%" alt="Super Groups editing controls with Visualize Editing and Restrict Selection">

| Hotkey / Modifier | Action |
| :--- | :--- |
| `Ctrl+G` | Group the selection. By default, the last selected actor sets the pivot. |
| `Enter` / double-click a member | Enter the group. Double-click a nested member to step into its group. |
| `Shift+Enter` | Finish editing and exit the group. |

**Visualize Editing** dims everything outside the group. **Restrict Selection** keeps you from picking actors outside it. Switch either one independently in the bottom bar.

<img src="Docs/Media/super-groups-isolation.png" width="100%" alt="Grouped crates and props stay in color while Visualize Editing dims the rest of the level">

Under **Super Groups → Group Creation**, you can nest new groups in Outliner folders. Find pivot icons under **Show → Advanced → Group Pivot Icons**. Game View (`G`) hides them.

---

## Transforms

Pro Workflow Tools adds new transform hotkeys and modifiers, along with a few changes to Unreal’s default behavior. For example, **Duplicate in Place** removes the grid nudge when duplicating actors. Hold **Snap Toggle** to temporarily invert snapping while you drag.

| Feature | Hotkey | Description |
| :--- | :--- | :--- |
| Per-Actor Origin Transforms | Hold `Ctrl+Shift` | Rotate or scale around each actor’s pivot. In Local space, move along each actor’s own axes. |
| Precision Transforms | Hold `Shift` | Slow down Move, Rotate and Scale drags. **Precision Sensitivity** defaults to 10%. |
| Snap Toggle | `X` (UE 5.8+) | Tap to toggle snapping for the active transform. Hold to invert it temporarily. |
| Surface Snapping | `Z` (UE 5.8+) | Tap to toggle snapping to surfaces. Hold to invert it temporarily. |
| Global Snap Toggle | (Unbound by default) | Hold to invert snapping for the active handle, including Box Scale and Grid Paint bounds. |
| Duplicate with Last Transform | `Shift+D` | Duplicate the selection and repeat the last move, rotation or scale. |
| Duplicate in Place | `Ctrl+D` | Duplicate without the grid offset. |
| Show Last Hidden | `Ctrl+Alt+H` | Restore last batch of hidden actors |

---

## Settings

I've designed Pro Workflow Tools as a modular toolkit, so you can enable the features you want and change their hotkeys.

<img src="Docs/Media/plugin-toolbar.png" width="74" alt="Pro Workflow Tools toolbar button and three-dot menu">

Click the blue **W** to open the splash page and turn individual tools on or off. For more options, click the **⋮** menu beside the **W** and choose **Plugin Settings**, or go to **Editor Preferences → Plugins → Pro Workflow Tools**.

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

[Back to top](#hotkeys)

Copyright © 2026 Trey McNair. All rights reserved.
