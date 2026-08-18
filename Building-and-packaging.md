# Building and packaging

## Node

`.nvmrc`: **v20.20.1**. Use `nvm use` before `npm install`.

## Root `npm run build`

From repo `package.json`:

1. `node scripts/build-packages.js` — workspace packages
2. `npm --prefix core run tsc:check`
3. Ensure `extensions/vscode/build` exists
4. `npm --prefix extensions/vscode run esbuild`

This **does not** write a `.vsix`. It is enough for F5 after the launch task’s extra steps.

## VSIX

```bash
cd extensions/vscode
npm run package
```

`package` runs `prepackage.js` then `vsce package --out ./build --no-dependencies`.

**Output:** `extensions/vscode/build/continue-comstar-<version>.vsix`  
Current `package.json` version: **1.3.42**. Extension id: `zlatko-lakisic.continue-comstar`.

`prepackage.js` copies repo `overlays/` → `extensions/vscode/overlays/` and **fails** if the two shipped agent YAML files are missing.

## F5 debug

`.vscode/launch.json` → **Launch extension**

- Task: `vscode-extension:build-with-packages` (packages + prepackage + esbuild-watch + `gui:dev`)
- `--extensionDevelopmentPath=extensions/vscode`
- Workspace: `manual-testing-sandbox`
- `CONTINUE_GLOBAL_DIR=extensions/.continue-debug`
- `outFiles`: `extensions/vscode/out/extension.js`

GUI hot-reloads via Vite. After `core/` changes, reload the Extension Development Host.

First-time: task `install-all-dependencies`.

## Branding baked into the VSIX

| Key | Value |
|-----|--------|
| `name` | `continue-comstar` |
| `displayName` | `Comstar (Continue)` |
| `publisher` | `zlatko-lakisic` |
| `icon` | `media/comstar-icon.png` |
| Command category | Comstar (Continue) |
| Command ids | still `continue.*` |

## What not to copy by hand

Do not `scp` a built `out/` tree to a device as a substitute for git + package. The Jetson runs the **daemon**, not this extension. Developers install the VSIX (or F5) on the workstation that has VS Code.
