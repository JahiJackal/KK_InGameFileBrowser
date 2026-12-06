# KK_InGameFileBrowser (In-Game File Picker)

A BepInEx 5 plugin for **Koikatsu Sunshine** (and **CharaStudio**) that replaces the native Windows/Wine system file dialog with a full-featured in-game file browser — designed especially for running the game on **Linux via Wine/Proton**, where the native Wine file dialog is slow, buggy, or unusable.

## Features

- **In-Game File Browser UI**: Dark modal IMGUI window that works in every scene (Main Game, Maker, CharaStudio) and blocks background camera/UI input while open.
- **Intercepts KKAPI File Dialogs**:
  - `KKAPI.Utilities.OpenFileDialog.Show` (async callback API used by most plugins)
  - `KKAPI.Utilities.OpenFileDialog.ShowDialog` (when called from a background thread)
  - `KKAPI.Utilities.SystemFileDialog.ShowDialog` (open single/multiple files, save file with overwrite confirmation, and folder selection when called from a background thread)
- **Optional Drag & Drop Support**: If the `DragAndDrop` mod is installed, you can also drag and drop files or folders straight onto the Koikatsu window while the picker is open (auto-accepts dropped files or jumps straight into dropped folders).
- **Wine / Linux Friendly**:
  - Auto-detects Linux host directories exposed under Wine (`Z:\home\<user>`, `Downloads`, `Pictures`, `Desktop`, `Documents`, `Z:\`).
  - Automatically translates pasted/typed POSIX paths (e.g. `/home/user/Pictures` or `~/Downloads`) to Wine `Z:\` paths.
  - Quick-access sidebar for Koikatsu folders (`UserData`, `chara`, `coordinate`, `Overlays`, `studio\scene`, `cap`), pinned bookmarks, and drives.
- **Fast Browsing & Live Previews**:
  - Viewport-virtualized **List View** (sortable by Name, Modified, Size with natural alphanumeric sorting) and **Thumbnail Grid View**.
  - Async, frame-budgeted image thumbnails & right-hand preview pane (`.png`, `.jpg`, `.jpeg`, `.bmp`, plus text file previews and folder summaries).
  - Koikatsu-aware PNG `IEND` chunk reader: loads only the embedded PNG image from large character/coordinate/scene cards without reading trailing card payloads into RAM.
- **Navigation & Quality of Life**:
  - Back / Forward / Up history, clickable breadcrumbs, editable path bar, live folder search, `+Folder` creation, hidden-file toggle, filter dropdown, persistent bookmarks, and remembered last directories per dialog.
  - Keyboard shortcuts: `Up`/`Down`, `Enter`, `Backspace`, `Esc`, `Ctrl+L` (path bar), `Ctrl+F` (search), plus a configurable test hotkey (`Ctrl+Shift+O` by default).

## Requirements

- **Koikatsu Sunshine** (or **CharaStudio**)
- **BepInEx 5.x**
- **KKSAPI** (`IllusionModdingAPI.KKSAPI`)
- *(Optional)* **DragAndDrop** mod if you also want drag-and-drop into the open file picker

## Installation

1. Download or build `InGameFilePicker.dll`.
2. Copy `InGameFilePicker.dll` into your `BepInEx/plugins/` folder.
3. Launch the game and trigger any plugin's file dialog (or press `Ctrl+Shift+O` to open the test picker).
4. Configure options anytime in-game via BepInEx Configuration Manager.

## Building from Source

Requires the **.NET SDK** (tested with .NET 8 SDK targeting `net46` on Linux):

```bash
dotnet restore InGameFilePicker.csproj
dotnet build InGameFilePicker.csproj -c Release
```

The compiled plugin will be output to `bin/Release/InGameFilePicker.dll`.
