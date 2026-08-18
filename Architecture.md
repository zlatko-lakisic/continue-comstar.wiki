# Architecture

continue-comstar is the **editor face** of COMSTAR. The VS Code extension captures context; **agentic-orchestration** is the brain. Inference never goes to a Continue-managed LLM provider.

## High-level flow

```mermaid
sequenceDiagram
  participant UI as Continue GUI
  participant AO as AOReach
  participant WS as Engine /ws
  participant D as Orchestration daemon

  UI->>AO: chat / edit / complete
  AO->>WS: connect engine-ws/1
  WS-->>AO: hello (sessionOverlay, mcpTunnel)
  AO->>WS: session_overlay_register (appId continue-comstar)
  WS-->>AO: status (preparing / Ollama pull %)
  WS-->>AO: session_overlay_ack
  AO->>WS: chat (text, questionId, runMode dynamic)
  loop until run_end
    WS-->>AO: status / chunk thought / chunk stdout
    AO-->>UI: thinking + assistant
  end
  opt filesystem tool
    WS->>AO: mcp_tunnel_request
    AO-->>WS: mcp_tunnel_response
  end
```

1. Continue gathers editor context (selection, open files, `@codebase`, diagnostics) as usual.
2. `AOReach` opens a **persistent WebSocket** to `baseUrl` with pathname forced to `/ws`.
3. After `hello`, it registers a **session overlay** (`appId: continue-comstar`, TTL 3600s) packed from YAML.
4. If `filesystemTunnel` is on (default), it advertises `client.filesystem_local` and answers reverse-tunnel MCP calls.
5. Each user turn is a `chat` frame with `runMode: "dynamic"`. The daemon plans and runs agents.
6. `status` and `chunk` frames become Continue **thinking** and **assistant** messages. The GUI does not learn the model id.

See [[Protocol]], [[Overlays]], [[Filesystem-tunnel]], [[Streaming-and-progress]].

## What the extension owns vs the daemon

| Extension (this repo) | Daemon (agentic-orchestration) |
|------------------------|--------------------------------|
| Continue UI, keybindings, diffs, indexing | Planner, CrewAI / execution backends |
| `AOReach` WebSocket client | `engine-ws/1` server (`orchestration/serve/ws.py`) |
| Overlay **packing** and register | Overlay **apply**, Ollama ensure/pull |
| In-process filesystem MCP | MCP catalog + tunnel dispatcher |
| Continue local embeddings (`all-MiniLM-L6-v2`) | SQLite knowledge base, learning loop |
| `sessionId` header | Session JSON + KB keyed by that id |

`listModels()` on the client returns the **overlay pack name**, not `qwen3.6:27b`. The model field lives in overlay YAML.

## Repository layout (COMSTAR-relevant)

```
continue-comstar/
├── overlays/                          # canonical packs
│   ├── comstar-code/agent_providers/code_assistant.yaml
│   └── comstar-code-review/agent_providers/code_reviewer.yaml
├── config.example.yaml
├── core/llm/llms/
│   ├── AOReach.ts
│   ├── aoReachOverlay.ts
│   ├── aoReachFilesystemMcp.ts
│   ├── aoReachMtls.ts
│   └── index.ts                       # AOReach first in LLMClasses
├── packages/config-yaml/              # ao_reach schema
├── packages/config-types/
├── extensions/vscode/                 # VSIX: Comstar (Continue)
│   ├── overlays/                      # copy from repo overlays/ at prepackage
│   ├── media/comstar-icon.png
│   └── scripts/prepackage.js
├── gui/                               # Continue GUI + AO progress toolbar
├── docs/index.html                    # GitHub Pages landing (not Mintlify)
└── README.md
```

The rest of the monorepo is **upstream Continue** (CLI, IntelliJ, docs-site, cloud providers). Those trees are not the COMSTAR inference path. See [[Differences-from-Continue]].

## Connection identity

Every socket carries:

| Header | Source |
|--------|--------|
| `Authorization: Bearer …` | `apiKey` / `AO_REACH_TOKEN` |
| `x-agentic-session-id` | `sessionId` or `continue-comstar-{workspaceName}` |
| `x-agentic-user-name` | `userName` / `AO_REACH_USER` / OS user / `"continue-comstar"` |

Engine identity parsing (daemon): `x-agentic-user-name`, `x-agentic-session-id`. Policy-violation close code **1008**.

## Time and liveness

`timeoutSeconds` is an **idle silence** budget, not a wall-clock run deadline. The engine heartbeats about every `AGENTIC_SERVE_HEARTBEAT_SECONDS` (default **10**). Each `status` / `chunk` re-arms the watchdog.

| Value | Meaning |
|-------|---------|
| `0` (code default) | Wait forever |
| `300` (some README examples) | Abort after 300s of **no frames** |
| Positive N | Abort after N seconds of silence |

A trip means AO stopped talking — check engine logs, not “the job was too long”.

## Overlay register vs chat

Two phases share the same socket:

1. **Overlay prepare** — frames have no `questionId`. Status lines like `Downloading qwen3.6:27b — 84%` (AO Reach v0.12.0) stream into the thinking pane. Cancel uses `{ type: "cancel", target: "overlay" }`.
2. **Turn** — `chat` with a `questionId`. Cancel uses that id. `run_end` finishes the Continue stream.

TTL refresh re-reads YAML from disk at **80% of 3600s** (~48 minutes) and re-registers with `force: true`.

## Data directories (Continue, not AO)

| Path | Content |
|------|---------|
| `~/.continue/config.yaml` | Profiles (`ao_reach`) |
| `~/.continue/logs/` | `core.log`, `prompt.log` |
| `$CONTINUE_GLOBAL_DIR` | Override (F5 uses `extensions/.continue-debug`) |
| `~/.continue-comstar/ao-mtls/` | Typical mTLS PEMs (not created by the extension) |

AO session files and the SQLite KB live **on the daemon**, not in these folders. [[Sessions-and-memory]].

## LAN / Jetson topology

Nothing in this repo deploys k3s. The extension is a **client**:

| Service | Typical address |
|---------|-----------------|
| Engine (Reach) | `wss://ao.lan:8765` or `wss://172.16.90.20:8765` |
| Web UI | Jetson NodePort **30487** — not `baseUrl` |
| Optional mTLS | `wss://` + `cert.pem` / `key.pem` / `ca.pem` |

Daemon rollout stays in agentic-orchestration (`jetson-deploy.sh`). [[COMSTAR-family]].
