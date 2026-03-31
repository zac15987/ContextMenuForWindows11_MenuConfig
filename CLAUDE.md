# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo contains custom context menu configuration files (JSON) for [Custom Context Menu for Windows 11](https://github.com/ikas-mc/ContextMenuForWindows11). Each `.json` file defines a right-click menu item that can be imported into the app.

## JSON Config Format

Config files are placed in the `custom_commands/` directory. Each file represents one context menu command.

### Required Fields

- `title` (string) — Display name in the context menu
- `exe` (string) — Executable path. Supports env vars (`%USERPROFILE%`), Store apps (`shell:AppsFolder\...`), URI protocols

### Common Fields

| Field | Type | Description |
|---|---|---|
| `param` | string | Command parameters, supports placeholders (see below) |
| `icon` | string | Icon path. Accepts `.ico`, EXE/DLL (e.g. `"SHELL32.dll,196"`) |
| `iconDark` | string | Icon for dark mode |
| `index` | integer | Sort order (lower = higher in menu) |

### Target Matching Fields

| Field | Type | Description |
|---|---|---|
| `acceptDirectoryFlag` | integer (0-15) | Bitwise flag: 1=Directory, 2=Background, 4=Desktop, 8=Drive. Combinable (e.g. 3=Directory+Background) |
| `acceptFileFlag` | integer (0-4) | 0=Off, 1=Extension fuzzy match, 2=Filename regex, 3=Extension exact match (pipe-delimited), 4=All files |
| `acceptExts` | string | Extension filter (mode 3: `.txt\|.doc`) |
| `acceptFileRegex` | string | Filename regex (mode 2) |
| `acceptMultipleFilesFlag` | integer (0-2) | 0=Disabled, 1=Each (run once per file), 2=Join (merge paths, run once) |
| `pathDelimiter` | string | Path delimiter for Join mode |
| `paramForMultipleFiles` | string | Parameter template for Join mode |
| `showWindowFlag` | integer (-1~2) | -1=Hidden, 0=Normal, 1=Minimized, 2=Maximized |
| `workingDirectory` | string | Working directory. Supports `{parent}`, `{path0}` |

> `acceptDirectory` (bool) and `acceptFile` (bool) are deprecated. Use the flag versions for new configs.

### Param Placeholders

| Placeholder | Description |
|---|---|
| `{path}` | Full absolute path of the right-clicked target |
| `{parent}` | Parent directory path |
| `{name}` | Filename (with extension) |
| `{nameNoExt}` | Filename (without extension) |
| `{extension}` | File extension |
| `{path0}` / `{name0}` / `{nameNoExt0}` / `{extension0}` | First file's info in multi-file mode |

## Importing Configs

1. Click "Open Folder" in the app to open the `custom_commands` directory, copy `.json` files in, then click "Refresh"
2. Copy JSON content and paste via Clipboard in the app
3. Create directly in the app UI

To disable a menu item, rename the file extension to `.json.disabled`.
