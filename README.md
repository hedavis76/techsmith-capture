<h1 align="center">Techsmith Capture - Screen Recording and Screenshot Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6366f1?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Techsmith Capture - screen recorder, region capture, annotated screenshots, MP4 and GIF export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Techsmith Capture on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://hedavis76.github.io/techsmith-capture/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a window picker that lets you choose a specific application window before recording starts, including untitled and background windows.
* Fixed a bug where region captures on mixed-DPI multi-monitor setups produced shifted or cropped output.
* Improved MP4 export speed by roughly 30 percent on recordings longer than five minutes by switching to hardware-accelerated encoding when available.
* Added annotation arrow and highlighter tools to the screenshot editor, both available from the Edit toolbar after capture.
* Removed the legacy AVI export option from the export dialog; existing AVI files still open in the editor.
​
## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Window picker, mixed-DPI fix, faster MP4 export, arrow and highlighter tools |
| 2026.1 | 2026-01-06 | GIF frame-rate control, hotkey editor redesign, crash fix on long recordings |
| 2025.4 | 2025-10-21 | Audio device selection, MP4 export presets, updated annotation fonts |
| 2025.3 | 2025-07-09 | Pause and resume during recording, clipboard paste for images, DPI fixes |
| 2025.2 | 2025-04-15 | Region capture snapping, retry on failed export, installer size reduction |
​
## Core features

* Record a freehand region or a full screen to MP4 or animated GIF.
* Capture a single window, including dialogs and windows that start off-screen.
* Take screenshots with a countdown timer or a one-key hotkey and save as PNG or JPEG.
* Annotate captures with arrows, boxes, text labels, and a highlighter before saving.
* Trim the start and end of a recording in the built-in editor without re-encoding the whole file.
* Record system audio and microphone input, with the source selected per capture.
* Copy a finished screenshot or recording directly to the clipboard for pasting into other apps.
* Store projects and recent captures in a folder you choose under Documents.

## Migration from previous versions

Version 2026.2 changes the default project folder layout: recordings and screenshots are now grouped by date subfolders instead of a flat directory, and the legacy AVI export path was removed. Existing captures remain in their original location and still open in the editor, but shortcut links pointing directly at old flat paths may need to be recreated. Hotkey assignments from 2025.x are preserved.

To upgrade, run the 2026.2 installer over the existing installation, then open Settings, General, and click Import Settings to pull forward hotkeys, output folder, and export presets from the previous version. Back up your captures folder and export your presets to a JSON file before installing if you want a rollback point.

## FAQ

### Can I record a window that sits behind another window?

Yes. Use the window picker in the recording toolbar and select the target from the list. Techsmith Capture brings the window forward only if it is minimized, otherwise it records the visible content of the window as it renders.

### What happens to GIF files when I change the frame rate?

The frame rate applies at export time, not during recording. You can re-export the same recording at a different rate from the editor without redoing the capture, and the source recording stays untouched.

### Why does my mixed-DPI capture look cropped?

This was a defect in releases before 2026.2. Update to 2026.2 or later, then redo the capture. Recordings made on the older version cannot be corrected after the fact because the crop happened during capture.

### Can I export a still frame from a recording?

Open the recording in the editor, scrub to the frame you want, and use File, Export Frame to save it as PNG. The frame is exported at the recording's native resolution.

## Notes

Techsmith Capture is a screen recording and capture product for Windows. TechSmith and related marks are trademarks of TechSmith Corporation. This page is an independent listing and is not published or endorsed by TechSmith Corporation.

<!-- m:3c989d63fd -->

