# ContextMenuForWindows11 MenuConfig

A collection of custom context menu configurations for [Custom Context Menu for Windows 11](https://github.com/ikas-mc/ContextMenuForWindows11).

## Included Menu Items

| Menu Item | Description |
|---|---|
| **Copy WSL Path** | Converts a file/folder's Windows path to WSL format (`/mnt/c/...`) and copies it to clipboard |
| **Open in Claude Code** | Opens the target folder in PowerShell 7 and launches the Claude Code CLI |

## Usage

1. Open the Custom Context Menu for Windows 11 app
2. Click "Open Folder" to open the `custom_commands` directory
3. Copy the `.json` files from this repo's `custom_commands/` into that folder
4. Click "Refresh" in the app

Alternatively, copy the JSON content and paste it via Clipboard in the app.

## Config Format

Each `.json` file defines one context menu item. See [CLAUDE.md](CLAUDE.md) or the [official schema](https://github.com/ikas-mc/ContextMenuForWindows11/blob/main/menu.schema.json) for field details.

## License

[MIT](LICENSE)
