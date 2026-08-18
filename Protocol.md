# Protocol (`engine-ws/1`)

continue-comstar speaks **AO Reach** over a single WebSocket. Engine source of truth: `agentic-orchestration-tool/orchestration/serve/ws.py` (`protocol: "engine-ws/1"`). Client: [[AOReach-provider]]. Spec repo: [agentic-orchestration-reach](https://github.com/zlatko-lakisic/agentic-orchestration-reach) **v0.12.0**.

## URL and headers

Path: **`/ws`** (always).

```
Authorization: Bearer <apiKey>
x-agentic-session-id: <sessionId>
x-agentic-user-name: <userName>
```

Engine also accepts `x-user-name` and `x-warpgate-session-id` as aliases. Failed auth / policy: close **1008**.

## Hello (server → client)

Capability advertisement. continue-comstar requires:

| Field | Required when |
|-------|----------------|
| `protocol` | `"engine-ws/1"` (informational) |
| `sessionOverlay` | `true` — always |
| `mcpTunnel` | `true` — if client `filesystemTunnel` is on |

Missing overlay capability → error telling you to set `AGENTIC_SERVE_SESSION_OVERLAY=1`. Missing tunnel → `AGENTIC_SERVE_MCP_TUNNEL=1`. No hello in 10s → “did not send a hello frame”.

## Client → server frames

| `type` | When | Notable fields |
|--------|------|----------------|
| `session_overlay_register` | After hello | `appId: "continue-comstar"`, `ttlSeconds: 3600`, `agents`, `skills`, `mcps`, empty allowlists |
| `chat` | Each turn | `text`, `questionId`, `runMode: "dynamic"`, `appId`, `selectedAgentProviderIds`, `tokenId` |
| `mcp_tunnel_response` | MCP reverse tunnel | `requestId`, `status`, `headers`, `bodyBase64` |
| `cancel` | Abort | `questionId?` or `target: "overlay"` |

Allowlists are sent empty; the packed overlay is the allow-list.

## Server → client frames the plugin handles

| `type` | Role |
|--------|------|
| `hello` | Capabilities |
| `session_overlay_ack` | Overlay live; start TTL refresh |
| `session_overlay_denied` | Registration failed (`app_id_required`, etc.) |
| `mcp_tunnel_request` | Engine → client filesystem MCP |
| `chunk` | Streaming body (`stream`: `thought` / `stdout` / `stderr`) |
| `status` | Progress, heartbeat, cancel, error |
| `run_end` | Terminal (`ok`, `code`) |
| `error` | Orchestration error |

Untagged / unused frames (`preflight`, `run_start`, `host_metrics`, `pong`) are ignored except during overlay wait, where `mcp_tunnel_request` is still served.

## Chunks

| `chunk.stream` | Overlay wait | During chat |
|----------------|--------------|-------------|
| `thought` | Continue `role: thinking` | thinking |
| `stdout` | — | `role: assistant` if `streamingEnabled`; else buffer until `run_end` |
| `stderr` / empty | thinking if new (engine prefix stripped) | debug log |

Engine: `AGENTIC_SERVE_STREAM_THOUGHTS=1`, `AGENTIC_SERVE_STREAM_STDOUT=1`.

## Status and heartbeat

Fields used: `phase`, `message`, `step`, `stepCount`, `code`, `heartbeat`, `elapsedMs`.

`progressLine()` formats `[step/stepCount] message`, skips duplicates and `phase === "done"`.

Keepalives: every `AGENTIC_SERVE_HEARTBEAT_SECONDS` (default **10**), `heartbeat: true`. Re-arms the client idle watchdog.

Phases: `preparing` (overlay / Ollama pull), `starting`, `planning`, `step`, `done`, `error`, `cancelled`.

v0.12.0: while waiting for `session_overlay_ack`, engine `status` frames carry pull progress (e.g. `Downloading qwen3.6:27b — 84%`), not only stderr. [[Streaming-and-progress]]

## Chat text format

Not OpenAI messages. Each Continue `ChatMessage` becomes:

```
<role>
<rendered content>
```

joined with `\n`. The daemon planner sees that blob plus overlay agents.

## Cancel semantics

- Overlay prepare: `target` in `overlay | background | pull | model_pull` on the engine; client sends `target: "overlay"`
- Turn: `questionId`
- `cancelled` is success-shaped for the GUI (stop), not a red orchestration error
