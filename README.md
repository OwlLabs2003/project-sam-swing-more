<h1 align="center">Project Sam Swing More - Swing Set Planner for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Project Sam Swing More - swing dance set planning, song tempo tracking, run-of-show sheets</i></p>

<p align="center"><img src="./assets/cover.png" alt="Project Sam Swing More on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Install Now</h2>

<p align="center">
  <a href="https://owllabs2003.github.io/project-sam-swing-more/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a tempo tap pad to the Set Builder so a song's BPM can be captured live from the room without leaving the set window.
* Fixed an issue where run-of-show sheets exported to PDF dropped the last row of a set longer than 40 songs.
* Improved library scan speed on music folders over 10,000 tracks by caching tempo analysis results to `tempo.cache` in the app data folder.
* Added drag-and-drop reordering of songs inside a set with automatic renumbering of the running order.
* Removed the legacy `.ssm` export format from the File menu; use `.ssmx` or `.pdf` instead.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-03-18 | Tempo tap pad, drag reorder, faster library scan |
| 2026.3 | 2026-02-02 | PDF row fix, CSV song import, BPM column sorting |
| 2026.2 | 2026-01-09 | Set duration warnings, undo history, dark theme pass |
| 2025.5 | 2025-11-21 | Run-of-show templates, stage notes field, print margins |
| 2025.4 | 2025-10-06 | Tempo detection retune, crash fix on empty sets |

## Core features

* Plans swing dance sets by dragging songs into ordered, timed running orders.
* Detects and stores tempo in BPM per track, with manual override for hand-tapped values.
* Generates run-of-show sheets as PDF or CSV for printing and sharing with stage crew.
* Warns when a set's total duration drifts past the slot length you entered.
* Imports existing track libraries from local folders and CSV song lists.
* Keeps stage notes and break markers alongside each set for announcing changes.
* Undoes and redoes set edits across the full editing history for a session.
* Saves sets in the `.ssmx` format, which bundles song order, tempo data, and notes.

## Migration from previous versions

Version 2026.x replaces the old `.ssm` set file format with `.ssmx` and moves app data into `%APPDATA%\ProjectSamSwingMore`, separate from the previous `Documents\SwingMore` location. The legacy `.ssm` exporter has been removed from the File menu, so any sets shared as `.ssm` need to be opened in 2025.5 or earlier and re-saved before upgrading.

To upgrade, back up the `Documents\SwingMore` folder first, then run the 2026.4 installer. On first launch the app offers an import prompt that copies set files, tempo data, and stage note templates from the old location; confirm it before opening any sets, since the import only runs once.

## FAQ

### Can I reuse a set list from last season's event?
Duplicate any saved `.ssmx` set from the Set menu, then edit the copy; the original order, tempos, and notes carry over intact.
​
### How does tempo tracking handle live bands versus recorded tracks?
Recorded tracks use the built-in analyzer on import, while live playing is captured through the tempo tap pad during rehearsal or soundcheck.
​
### Where do run-of-show sheets get saved after export?
Exports land in the `Exports` subfolder of the app data directory by default, and the export dialog remembers your last chosen folder.

### Does the library scan re-analyze songs that already have a BPM value?
No, cached values in `tempo.cache` are reused unless you right-click a track and choose Re-analyze tempo.

## Notes

Project Sam Swing More, the application name, and the `.ssmx` format are marks of their respective owner. Windows is a trademark of Microsoft Corporation. Tempo analysis uses bundled open-source audio libraries acknowledged in the About dialog.

<!-- m:1e39f316ad -->
