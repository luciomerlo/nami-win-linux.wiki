**Getting-Started.md**
```markdown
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
```

---

**Building.md**
```markdown
# Building

```bash
npm test        # node --test, no network
npm start       # Electron, this checkout
npm run dist    # installer for the OS you are on
```

| Host | `npm run dist` produces |
| --- | --- |
| Windows | `Nami-x64.exe` / `Nami-arm64.exe` (NSIS) |
| Linux | AppImage and `.deb` |
| macOS | `.dmg` and `.zip` (unsigned unless you have Apple certs) |

The first packaging run downloads `whisper-tiny.en` (~44 MB) so dictation works offline.

## Layout

- `src/main/` — Electron main process, PTYs, settings
- `src/renderer/` — paper UI (plain JS, no bundler)
- `electron-builder.yml` — installers for macOS, Windows, and Linux

Contributor notes: [CONTRIBUTING.md](https://github.com/luciomerlo/nami-win-linux/blob/main/CONTRIBUTING.md).
```

---

**Changelog.md**
```markdown
# Changelog

Versioning is **SemVer** (`MAJOR.MINOR.PATCH`). The file of record is in the repo:

**[CHANGELOG.md](https://github.com/luciomerlo/nami-win-linux/blob/main/CHANGELOG.md)**

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Current

- **0.6.0** (2026-09-20) — Windows and Linux port, based on upstream Nami 0.5.3
- **0.5.3** — upstream macOS release this fork started from
```

Nombres de página sugeridos al crear en la UI: `Building`, `Changelog`, `Getting-Started`.