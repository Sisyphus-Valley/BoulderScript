# BoulderScript

**Write the draft. Fix it tomorrow.**

A lightweight, offline screenwriting and story-development app. Built with the Python standard library only (Tkinter + SQLite). No account, no network, no pip installs to run it.

![Screenplay editor in dark theme](screenshots/editor-dark.png)

## Features

- **Screenplay editor** stored as Fountain: live element styling, Tab to change element type, scene timeline, page and runtime estimates.
- **Fast codes:** type `/m` to insert a character's name.
- **Corkboard** of your real scenes. Drag to reorder, then apply to the script.
- **Story encyclopedia** for characters, locations and world entries.
- **Mind board and locations map** for planning.
- **More formats:** novels, comics, stage plays, audio plays, presentations and TV series.
- **Safe by default:** autosave, version history, timed backups and integrity checks.
- **Import** Fountain, FDX, TXT, MD, DOCX, ODT. **Export** PDF, DOCX, TXT, MD, Fountain, FDX.

## Screenshots

| Home | Light theme |
|---|---|
| ![Home](screenshots/home.png) | ![Light theme](screenshots/editor-light.png) |
| **Mind board** | **Character profile** |
| ![Mind board](screenshots/mind-board.png) | <img src="screenshots/character.png" alt="Character profile" width="360"> |
| **Corkboard** | **Locations map** |
| ![Corkboard](screenshots/corkboard.png) | ![Locations map](screenshots/locations-map.png) |

## Install

**Windows:** download `BoulderScript.exe` from the [Releases](../../releases) page and double-click it. If Windows shows “Windows protected your PC”, choose *More info → Run anyway*, only if you downloaded it from this repository.

**Build it yourself:** install Python 3.9+ with Tkinter, then double-click `Setup.pyw`. It downloads PyInstaller once if needed.

**Run from source:**

    python -m boulderscript

On Linux you may need `sudo apt install python3-tk`.

## Documentation

See the [User Guide](BoulderScript_User_Guide.pdf). It does not yet cover comics, stage and audio plays, presentations, TV series or page templates.

## Tests

    python -m unittest discover -s tests

## Not built yet

Relationship graph, timeline view, PDF import, ODT export, AI assistant, collaboration and sync. Page counts are estimates (55 lines per page).

## Licence

Freeware, all rights reserved. See [LICENSE](LICENSE). The English word list is from pyspellchecker (MIT); see [its licence](boulderscript/words_LICENSE.txt).
