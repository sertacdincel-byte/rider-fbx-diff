<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="src/main/resources/META-INF/pluginIcon_dark.svg">
  <img src="src/main/resources/META-INF/pluginIcon.svg" width="96" height="96" alt="FBX Diff Viewer icon">
</picture>

# FBX Diff Viewer

**See your `.fbx` models in 3D inside Rider, and compare two revisions side by side.**

[![Latest release](https://img.shields.io/github/v/release/sertacdincel-byte/rider-fbx-diff?label=release&color=3574F0)](https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest) ![Rider 2026.2+](https://img.shields.io/badge/Rider-2026.2%2B-6C707E)

<b>English</b> · <a href="README.tr.md">Türkçe</a>

[Install](#install) · [Usage](#usage) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

</div>

<div align="center">
  <img src="docs/images/diff.png" width="860" alt="Two revisions of a sample model side by side, with statistics below">
  <br>
  <sub>Two revisions of a sample model side by side, with statistics below</sub>
</div>

## What it does

A Git diff of an FBX file normally ends with *"Cannot show diff for an unknown file type"*. This plugin opens two synchronized 3D views instead, with a table that tells you what changed: triangles, vertices, bones, LODs, materials and animations.

Everything runs locally in the IDE's embedded browser. No data leaves your machine.

## Features

| Feature | What you get |
|---|---|
| **Side-by-side 3D diff** | Two views with synchronized cameras, for any two-sided diff of an `.fbx` |
| **Single-file viewer** | Opening an `.fbx` in the editor shows the same viewer for one file |
| **Shading and overlays** | Clay, Original and Normals shading, wireframe, skeleton, grid, rotation fix |
| **Mesh table with deltas** | Triangles, vertices (≈ Unity), unique positions, bones, blend shapes, UV sets and materials as old → new with difference and %; sorting, filtering, "Only changed" |
| **LOD summary** | `_LOD<n>` suffixes are detected, with totals per level and a LOD filter |
| **Animations and materials** | Clip playback, clip durations and track counts, material usage |

## Requirements

| What | Version or detail |
|---|---|
| **Rider** | 2026.2 (build 262) or later |
| **FBX files** | 7.x, binary or ASCII, up to 256 MB each |
| **OS** | Developed on Windows 11. It has no OS-specific code; macOS and Linux are untested. |

## Install

### Recommended: from the plugin repository

Set it up once, and updates arrive through Rider by themselves.

1. In Rider, open **Settings → Plugins**, click the **⚙** icon at the top and choose **Manage Plugin Repositories…**
2. Press **+**, paste this address and press **OK**:

   ```
   https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest/download/updatePlugins.xml
   ```

3. In the **Marketplace** tab, search for **FBX Diff Viewer** and press **Install**.
4. Restart Rider.

**Have a version older than 1.1.0?** Rider does not update it by itself, because 1.1.0 has a new plugin id. Follow the steps above once; the new version takes the place of the old one.

**Does it work?** Select a commit that changed an FBX file in the Git log, right-click the file and choose **Show Diff**. Two models should open side by side.

<details>
<summary><b>Install from a zip file</b></summary>

<br>

1. Download `FbxDiff-<version>.zip` from the [latest release](https://github.com/sertacdincel-byte/rider-fbx-diff/releases/latest). Do not unzip it.
2. Choose **Settings → Plugins → ⚙ → Install Plugin from Disk…** and pick the zip.
3. Restart Rider.

Updates do not arrive by themselves this way.

</details>

<details>
<summary><b>Uninstall</b></summary>

<br>

**Settings → Plugins → Installed → FBX Diff Viewer → Uninstall**, then restart Rider.

</details>

## Usage

- **Compare two revisions:** Git log → **Show Diff**, the Commit view, **Compare with Branch…** or **Compare Files**.
- **Look at one file:** open an `.fbx` file in the editor.
- **Find a mesh:** click its row in the table and it is highlighted in both views.
- **Show one LOD:** click its row in the LOD table, or use the filter in the toolbar.
- **Reset the camera:** press `F` or **Frame**. If the model lies on its side, use **Rotate**.
- **Change the layout:** drag the divider, or switch between 3D + stats, 3D only and stats only.

## Good to know

- Textures are not loaded, so *Original* shading shows material colors only.
- "Vertices (≈Unity)" is close to Unity's imported count but not identical; import settings such as weld vertices can change Unity's number.
- Meshes without a LOD suffix count as LOD0.
- Three-way merges of an FBX still use the IDE's normal merge dialog.

## Troubleshooting

| Symptom | What to do |
|---|---|
| The diff still says "Cannot show diff for an unknown file type" | Check that the plugin is enabled under **Settings → Plugins → Installed** and restart. Under **Settings → Editor → File Types**, `*.fbx` must belong to **FBX**. |
| A plain binary diff opens instead of 3D | Pick **FBX model viewer** in the viewer selector of the diff toolbar. |
| "3D preview unavailable: …" | WebGL could not start; the statistics still work. Open **Help → Find Action → Registry…**, make sure `ide.browser.jcef.gpu.disable` is off and restart. Remote desktop sessions and old GPU drivers can also cause this. |
| "…needs the embedded browser (JCEF)…" | The IDE runs on a Java runtime without JCEF. Switch back to the bundled one: **Help → Find Action → Choose Boot Java Runtime for the IDE**. |
| "Could not read FBX: …" | The file is not supported, for example FBX 6.x or a broken export. |
| A view stays at "Receiving…" or "Parsing FBX…" | The file is very large or unusual. Check the log. |
| *FBX Diff Viewer* is not in the Marketplace tab | Check the address under **Manage Plugin Repositories…**, and that your computer can reach github.com. |

Still stuck? Open **Help → Show Log in Explorer**, search `idea.log` for `fbxdiff` and [open an issue](https://github.com/sertacdincel-byte/rider-fbx-diff/issues).

## Development

Building, releasing and how the code works: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). What changed in each version: [CHANGELOG.md](CHANGELOG.md).

Bundled third-party licenses: [THIRD_PARTY_NOTICES.txt](src/main/resources/META-INF/THIRD_PARTY_NOTICES.txt).
