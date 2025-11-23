# NPC Syntax Highlight

A VS Code extension that provides syntax highlighting for `.npc` files.

## Features

- Syntax highlighting for NPC behavior scripts
- Color coding for:
  - Keywords (`Behavior`, `ADDRESS`, `BUSY`, `VANISH`, `Topic`, `Type`, `Amount`, `Price`, etc.)
  - Strings (quoted text)
  - Numbers
  - Operators (`->`, `=`, `>=`, `>`, `<`, `*`)
  - Variables (`%N`, `%P`, `%1`, etc.)
  - Functions (`Count()`, `Delete()`, `CreateMoney()`)
  - Comments (lines starting with `#`)

## Installation

### From Source

1. Clone or download this repository
2. Open VS Code
3. Press `F1` or `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (Mac)
4. Type "Extensions: Install from VSIX..." or "Extensions: Install Extension from Location..."
5. Select the folder containing this extension

### Manual Installation

1. Copy the extension folder to your VS Code extensions directory:
   - Windows: `%USERPROFILE%\.vscode\extensions\`
   - macOS: `~/.vscode/extensions/`
   - Linux: `~/.vscode/extensions/`
2. Restart VS Code

## Usage

Open any `.npc` file in VS Code and the syntax highlighting will be automatically applied.

## File Structure

```
.
├── package.json              # Extension manifest
├── syntaxes/
│   └── npc.tmLanguage.json  # TextMate grammar for syntax highlighting
├── language-configuration.json # Language configuration
└── README.md                # This file
```

## License

MIT