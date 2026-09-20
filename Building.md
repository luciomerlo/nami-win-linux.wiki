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
