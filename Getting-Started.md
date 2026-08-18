# Getting started

Bring up continue-comstar against a running AO engine, then chat from VS Code.

## Prerequisites

| Component | Requirement |
|-----------|-------------|
| VS Code | 1.85+ recommended (`engines.vscode` in the VSIX is `^1.70.0`) |
| Node.js | Pinned in `.nvmrc` (`v20.20.1`) |
| AO Reach | **v0.12.0** or newer |
| Engine | `agentic-orchestration` serving `/ws` on **8765** |
| Engine flags | `AGENTIC_SERVE_SESSION_OVERLAY=1` |
| Filesystem tools | `AGENTIC_SERVE_MCP_TUNNEL=1` (default client tunnel) |
| Token | `AO_REACH_TOKEN` (or `apiKey` in YAML) |

No Continue / OpenAI / Anthropic account is required.

Optional:

- `AGENTIC_SERVE_STREAM_STDOUT=1` and/or `AGENTIC_SERVE_STREAM_THOUGHTS=1` for live chunks
- mTLS material if the engine requires client certs — [[mTLS]]
- Ollama on the engine host with the overlay model (`qwen3.6:27b` in shipped packs). First connect may **pull** the model; progress appears in the thinking pane ([[Streaming-and-progress]]).

## 1. Clone and install

```bash
git clone https://github.com/zlatko-lakisic/continue-comstar.git
cd continue-comstar
nvm use          # if you use nvm
npm install
```

First-time in VS Code: task `install-all-dependencies` if the workspace asks.

## 2. Point Continue at AO Reach

Copy [`config.example.yaml`](https://github.com/zlatko-lakisic/continue-comstar/blob/main/config.example.yaml) to `~/.continue/config.yaml` (Windows: `%USERPROFILE%\.continue\config.yaml`).

Set:

- `baseUrl` — `wss://ao.lan:8765` or your Jetson IP (`wss://172.16.90.20:8765`)
- `apiKey: $AO_REACH_TOKEN` and export the token in the environment
- `sessionOverlay: comstar-code` (and optionally a second profile for `comstar-code-review`)

`provider` **must** be `ao_reach`. Not `comstar`, not `ollama`.

Full field list: [[Configuration]].

## 3. Run the extension

### Development (F5)

Open this repo in VS Code and press **F5** (**Launch extension**).

- Pre-launch builds packages, prepackages overlays, esbuild-watch, GUI Vite
- Host workspace: `manual-testing-sandbox`
- Isolated config: `CONTINUE_GLOBAL_DIR=extensions/.continue-debug`
- After `core/` or extension TS changes, reload the Extension Development Host

### Installable VSIX

Root `npm run build` compiles TypeScript / esbuild. It does **not** produce a `.vsix`.

```bash
cd extensions/vscode
npm run package
```

Output: `extensions/vscode/build/continue-comstar-<version>.vsix` (currently **1.3.42**).

```bash
code --install-extension extensions/vscode/build/continue-comstar-*.vsix
```

Details: [[Building-and-packaging]].

## 4. First chat

1. Open a real workspace folder (filesystem tunnel needs at least one folder).
2. Select model **COMSTAR Code** (or whatever `name` you used).
3. `Ctrl/Cmd+L` for chat. You should see **Preparing AO session…** then optional download percentages, then the answer.
4. Command palette: **Comstar (Continue): View Logs** if nothing happens.

Default `sessionId` is `continue-comstar-{folderName}`. Pin it if you want the same daemon memory across machines or folder renames — [[Sessions-and-memory]].

## Commands and keybindings

Command ids remain `continue.*`. The palette category is **Comstar (Continue)**.

| Action | Typical binding |
|--------|-----------------|
| Chat | `Ctrl/Cmd+L` |
| Edit | `Ctrl/Cmd+I` |
| View logs | Command palette → View Logs |
| Autocomplete toggle | `Ctrl+K Ctrl+A` (Windows/Linux) |

Activity bar view: `continue.continueGUIView`.

## Checklist if the first turn fails

1. Engine `/health` or logs — is it listening on 8765?
2. `hello` must include `sessionOverlay: true`
3. Token matches what the engine minted
4. `baseUrl` is `wss://` / `ws://` to the **engine**, not the web UI (30487)
5. Workspace folder is open if tunnel is enabled

Walkthrough of error strings: [[Troubleshooting]].
