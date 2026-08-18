# continue-comstar — Wiki home

<p align="center">
  <img src="https://raw.githubusercontent.com/zlatko-lakisic/continue-comstar/main/comstar-banner.png" alt="continue-comstar" width="720" />
</p>

**continue-comstar** is a fork of [Continue](https://continue.dev) that is the **editor I/O** for [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration). It does not call OpenAI, Ollama, or any other LLM HTTP API. Every chat, edit, and completion request goes through **AO Reach** (`engine-ws/1`) to your orchestration daemon. The daemon picks the model, runs agents, uses MCP tools, and keeps session memory.

> The extension does not know which model answered, and it does not need to.

Current protocol target: **[AO Reach v0.12.0](https://github.com/zlatko-lakisic/agentic-orchestration-reach/releases/tag/v0.12.0)** (overlay prepare / pull status stream). Extension id: `zlatko-lakisic.continue-comstar`. Licence: **Apache-2.0**.

## Who this is for

- Developers who already run **agentic-orchestration** (LAN, Jetson, or k3s) and want that stack inside VS Code.
- Teams who need **code to stay on the network** — inference hits only the URL in `baseUrl`.
- Anyone who wants **YAML-editable agent personality** (`overlays/` or `agentDefinition`) without rebuilding the extension.

This is **not** a hosted Continue SaaS client. There is no Continue cloud account. You need a reachable AO engine and an `AO_REACH_TOKEN`.

## How the pieces fit

```mermaid
flowchart LR
  VS[VS Code<br/>Continue UI] -->|editor context| CC[continue-comstar<br/>AOReach]
  CC -->|engine-ws/1 /ws| AR[AO Reach]
  AR --> D[agentic-orchestration<br/>daemon]
  D --> M[Model selection<br/>Ollama / catalog]
  D --> A[Agent routing]
  D --> T[MCP tools]
  D --> KB[(SQLite session KB)]
```

| Piece | Role |
|--------|------|
| VS Code + Continue GUI | Capture context, show thinking + assistant, apply diffs |
| `AOReach` (`provider: ao_reach`) | Persistent WebSocket client, overlay register, MCP tunnel |
| AO engine `:8765` | Orchestration: planner, agents, tools, heartbeats |
| Overlay YAML | Personality, model, tools — not the extension config |

Details: [[Architecture]] · [[AOReach-provider]] · [[Protocol]].

## Wiki map

| Topic | Page |
|--------|------|
| High-level flow, repo layout, what the extension owns | [[Architecture]] |
| Clone, F5, VSIX, engine flags, first `config.yaml` | [[Getting-Started]] |
| Every `ao_reach` field, env vars, defaults | [[Configuration]] |
| TypeScript client, connection, cancel, timeouts | [[AOReach-provider]] |
| `engine-ws/1` frames, headers, hello capabilities | [[Protocol]] |
| Shipped packs, packing, TTL refresh, custom YAML | [[Overlays]] |
| Workspace filesystem MCP reverse tunnel | [[Filesystem-tunnel]] |
| `sessionId`, daemon KB, identity headers | [[Sessions-and-memory]] |
| Thinking vs assistant, overlay pull %, toolbar | [[Streaming-and-progress]] |
| Client certs, `mtlsMaterialDir`, enrollment | [[mTLS]] |
| What leaves the editor; leftover Continue telemetry | [[Privacy]] |
| Logs, error strings, idle timeouts, hello failures | [[Troubleshooting]] |
| `npm run build` vs `npm run package`, overlay copy | [[Building-and-packaging]] |
| Unit, protocol vitest, live engine Jest | [[Testing]] |
| Static landing page at GitHub Pages | [[GitHub-Pages]] |
| Daemon, Reach SDK, voice/terminal COMSTAR | [[COMSTAR-family]] |
| What changed vs upstream Continue | [[Differences-from-Continue]] |

## Shipped overlay packs

| Pack | Agent id | Default model | When to use |
|------|----------|---------------|-------------|
| `comstar-code` | `code_assistant` | `qwen3.6:27b` | Active coding, short answers, filesystem edits |
| `comstar-code-review` | `code_reviewer` | `qwen3.6:27b` | PR / diff review, file/line findings |

Packs live in repo `overlays/` and are copied into the VSIX at package time. Full YAML and packing rules: [[Overlays]].

## Minimal config

From [`config.example.yaml`](https://github.com/zlatko-lakisic/continue-comstar/blob/main/config.example.yaml):

```yaml
name: continue-comstar
version: 0.0.1
schema: v1

models:
  - name: COMSTAR Code
    provider: ao_reach
    baseUrl: wss://ao.lan:8765
    apiKey: $AO_REACH_TOKEN
    sessionOverlay: comstar-code
    timeoutSeconds: 0
    streamingEnabled: true
```

Place this at `~/.continue/config.yaml` (or `$CONTINUE_GLOBAL_DIR/config.yaml`). The landing page historically showed `provider: comstar` and port `8000` — those snippets are **wrong**. Real schema: [[Configuration]].

## Engine requirements

The daemon must advertise these on the `hello` frame:

| Flag | Hello field | Why |
|------|-------------|-----|
| `AGENTIC_SERVE_SESSION_OVERLAY=1` | `sessionOverlay: true` | Overlay register |
| `AGENTIC_SERVE_MCP_TUNNEL=1` | `mcpTunnel: true` | Workspace filesystem (unless `filesystemTunnel: false`) |
| Optional `AGENTIC_SERVE_STREAM_STDOUT=1` | — | Token streaming |
| Optional `AGENTIC_SERVE_STREAM_THOUGHTS=1` | — | Thinking chunks |

Engine listen port in this family is **8765** (Jetson hostPort / NodePort 30765). Web UI is **30487**. Do not point `baseUrl` at the web UI.

## Source of truth in Git

| Path | What |
|------|------|
| `core/llm/llms/AOReach.ts` | WebSocket client |
| `core/llm/llms/aoReachOverlay.ts` | Pack YAML → `session_overlay_register` |
| `core/llm/llms/aoReachFilesystemMcp.ts` | In-process MCP |
| `core/llm/llms/aoReachMtls.ts` | PEM loader |
| `overlays/` | Canonical packs |
| `config.example.yaml` | Example profiles |
| `extensions/vscode/package.json` | Extension metadata (`displayName`: Comstar (Continue)) |
| `docs/index.html` | GitHub Pages landing site |

## Quick links

- Repo: https://github.com/zlatko-lakisic/continue-comstar
- Site: https://zlatko-lakisic.github.io/continue-comstar/
- Engine: https://github.com/zlatko-lakisic/agentic-orchestration
- Reach protocol: https://github.com/zlatko-lakisic/agentic-orchestration-reach
