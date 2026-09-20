# Getting started

## Run from source

```bash
git clone https://github.com/luciomerlo/nami-win-linux.git
cd nami-win-linux
npm install
npm start
```

Then:

1. Point Nami at **one folder**. It never looks outside it.
2. Press **Ctrl+N** (⌘N on a Mac) and pick an agent you already have.
3. Ask for something in plain English.

## Shortcuts

On Windows and Linux the modifier is **Ctrl**. On macOS it stays **⌘**.

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| New session | Ctrl+N | ⌘N |
| Agent picker | Ctrl+K | ⌘K |
| Open folder | Ctrl+O | ⌘O |
| Save | Ctrl+S | ⌘S |
| Close pane | Ctrl+W | ⌘W |

Full list: [docs/shortcuts.md](https://github.com/luciomerlo/nami-win-linux/blob/main/docs/shortcuts.md) (Mac glyphs; the app itself shows Ctrl on this fork).

## Agents

Nami does not replace Claude, ChatGPT, or the others. It runs the CLIs you already pay for — Claude Code, Codex, Gemini, OpenCode, and more — if they are on your PATH.

## Official Mac builds

Signed Mac downloads remain on [upstream releases](https://github.com/mrdainami/nami/releases/latest).
