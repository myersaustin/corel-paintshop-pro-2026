<h1 align="center">Corel Paintshop Pro 2026 - Photo Editing and Retouching Suite for Windows 10/11</h1>

<p align="center"><i>PaintShop Pro 2026 is a layer-based image editor used by photographers, hobbyists, and small studios for retouching, compositing, and print or social media export. This page documents installation requirements, configuration paths, format handling, shortcuts, and command-line options for Windows 10/11 deployments.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2b8a3e?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Corel Paintshop Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://myersaustin.github.io/corel-paintshop-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

PaintShop Pro 2026 is a Windows desktop raster editor built around nondestructive layers, masks, and a scriptable batch pipeline. The sections below describe operating requirements, on-disk configuration, and command surfaces relevant to managed installs.

### What It Does

The editor handles photo correction, object removal, portrait retouching, and layered compositing, then writes output to print-ready TIFF/PSD or compressed formats for web delivery. AI-assisted tools operate locally on the GPU where available, with CPU fallback.

### Who It Is For

Photographers producing client galleries, marketing teams assembling social assets, and IT administrators packaging the application for multi-user workstations. Power users rely on scripting and the command-line entry point for batch conversion.

### What Ships in the Build

The installer includes the main editor, a RAW import module, the AI retouch and object removal brushes, a batch processor, and a scripting host for Python-based automation. Optional content packs add brushes, textures, and gradient libraries.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | 2.0 GHz dual-core, SSE2 | 3.0 GHz quad-core or higher |
| RAM | 4 GB | 16 GB or more |
| GPU or display | DirectX 11, 1280x720, 1 GB VRAM | DirectX 12, 1920x1080, 4 GB VRAM |
| Storage | 6 GB free on system drive | 20 GB free SSD, separate scratch disk |
| Scratch disk | Same volume as project | Dedicated NVMe volume for undo and temp |

## Key Features

* **Layer and Mask Stack** , composites unlimited raster layers with per-layer blend modes and editable vector masks.
* **AI Object Removal** , samples surrounding pixels to fill a selection without manual clone stamping.
* **Portrait Retouch Panel** , smooths skin, adjusts eye and teeth tone, and reshapes features on adjustment layers.
* **RAW Import Engine** , decodes camera RAW files with lens correction and white balance before editing.
* **Batch Processor** , applies scripts and presets across folders and writes output to a target format.
* **Scripting Host** , runs Python automation against open documents or queued jobs.
* **Print Layout Module** , places multiple images on a page with bleed and crop marks for print export.
* **Non-Destructive Adjustments** , stores exposure, color, and sharpening edits as revisable adjustment layers.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Corel\PaintShop Pro\2026\` | Per-user preferences, workspace layouts, and tool presets |
| `%LOCALAPPDATA%\Corel\PaintShop Pro\2026\Cache\` | Thumbnail, brush preview, and undo scratch cache |
| `%PROGRAMDATA%\Corel\PaintShop Pro\2026\Content\` | Shared brush, texture, and gradient libraries for all users |
| `%APPDATA%\Corel\PaintShop Pro\2026\Scripts\` | User Python scripts available to the scripting host |
| `%LOCALAPPDATA%\Corel\PaintShop Pro\2026\Logs\` | Application and crash logs for support diagnostics |
| `%PROGRAMDATA%\Corel\PaintShop Pro\2026\Presets\` | Machine-wide batch presets deployed by administrators |

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switch to Beta under Help > Update Settings |
| Scratch disk location | System drive | Point to a separate SSD to reduce write contention |
| Undo levels | 30 | Raise to 100 for compositing, lower to 10 on low-RAM machines |
| GPU acceleration | Enabled | Disable if brush lag or artifacts appear on older drivers |
| Telemetry | On | Toggle under Preferences > Privacy |
| Keybind mapping | PaintShop Pro classic | Load Adobe-compatible mapping from Preferences > Keyboard |
| Log verbosity | Info | Set to Debug only for support investigation |

## Format Comparison

| Format | Bit depth | Compression type | Layer support | When to pick |
|---|---|---|---|---|
| PSPIMAGE | 8/16/32-bit | Lossless native | Full, all layer types | Work in progress, preserves every edit |
| PSD | 8/16-bit | Lossless | Full raster and adjustment | Handoff to Adobe or third-party tools |
| TIFF | 8/16-bit | Lossless or LZW | Partial, flattened recommended | Print production with archival intent |
| PNG | 8/16-bit | Lossless deflate | Flattened only | Web graphics with transparency |
| JPEG | 8-bit | Lossy, quality slider | None | Social media delivery where quality 85+ is acceptable |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New image | `Ctrl+N` |
| Open image | `Ctrl+O` |
| Save | `Ctrl+S` |
| Save As | `Ctrl+Shift+S` |
| Duplicate layer | `Ctrl+J` |
| Merge down | `Ctrl+M` |
| New adjustment layer | `Ctrl+L` |
| Free rotate | `Ctrl+R` |
| Fit image to window | `Ctrl+Shift+A` |
| Export to target format | `Ctrl+E` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-open` | `<file path>` | Opens a file in a new application window |
| `-script` | `<script.py>` | Runs a Python script against open or queued documents |
| `-batch` | `<preset.pspbatch>` | Executes a saved batch preset over input folders |
| `-output` | `<folder>` | Sets destination directory for batch results |
| `-format` | `<psd\|tiff\|png\|jpg>` | Overrides default batch output format |
| `-quality` | `<1-100>` | Sets compression quality for lossy output formats |
| `-nologo` | none | Suppresses splash screen during script or batch runs |
| `-silent` | none | Suppresses dialog prompts during automation |

```
paintshop.exe -batch "C:\Presets\web-export.pspbatch" -output "D:\Exports" -format jpg -quality 88 -silent
```

| Exit Code | Meaning |
|---|---|
| 0 | Batch or script completed without errors |
| 1 | Invalid argument or missing preset file |
| 2 | Input file unsupported or unreadable |
| 3 | Output write failure (folder permissions or disk full) |
| 4 | Script raised an unhandled exception |

## Troubleshooting

### Brush strokes lag on large canvases

Painting lags or stutters on 6000 px documents even on capable hardware.

1. Open Preferences > Performance and confirm GPU acceleration is enabled.
2. Move the scratch disk to an SSD separate from the project drive.
3. Lower undo levels from 30 to 10 and close unused documents.
4. Update the graphics driver to the vendor's current release.
5. Test with GPU acceleration disabled to isolate driver regressions.

### Batch preset fails with exit code 3

The batch run completes but reports that output could not be written.

1. Verify the `-output` folder exists and is writable by the running account.
2. Check that the destination volume has free space above 5 GB.
3. Confirm no other process holds a file handle on the target files.
4. Rerun without `-silent` to surface the exact path in the dialog.

### AI object removal produces smearing

The fill result shows visible streaks instead of sampled texture.

1. Expand the selection by 5 to 10 pixels and rerun the fill.
2. Duplicate the layer and work on the copy so the original is preserved.
3. Switch the fill sampling mode from Full Layer to Surrounding Area.
4. Re-run with GPU acceleration enabled; CPU fallback uses a simpler model.

### Script host cannot import user modules

Python scripts raise `ModuleNotFoundError` for custom imports.

1. Place custom modules inside `%APPDATA%\Corel\PaintShop Pro\2026\Scripts\`.
2. Confirm file encoding is UTF-8 without a BOM.
3. Restart the application so the script host rescans the directory.
4. Check `Logs\script-host.log` for the resolved search path list.

## FAQ

### Does PaintShop Pro 2026 run natively on ARM64 Windows?

No. The installer ships x64 binaries only. On ARM64 devices it runs under the x64 emulation layer provided by Windows 11, with a performance penalty in GPU-accelerated tools.

### Can batch presets call external executables during a run?

Yes. Scripts invoked with `-script` can use the Python `subprocess` module, but `-silent` suppresses dialog error handling, so wrap external calls in try/except and log failures to the output folder.

### How do I reset the workspace to factory layout?

Delete the `Workspace` subfolder inside `%APPDATA%\Corel\PaintShop Pro\2026\` while the application is closed, then relaunch. Custom shortcuts and presets in adjacent folders are retained.

## Notes

PaintShop Pro is a registered trademark of Corel Corporation. This page documents configuration and command-line behavior for the 2026 Windows release; feature availability may differ by license edition and content pack installed.