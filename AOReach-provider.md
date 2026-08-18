# AOReach provider

Class: `AOReach extends BaseLLM`  
Provider name: **`ao_reach`**  
File: [`core/llm/llms/AOReach.ts`](https://github.com/zlatko-lakisic/continue-comstar/blob/main/core/llm/llms/AOReach.ts)

This is the only inference backend continue-comstar is meant to use. It is registered first in `core/llm/llms/index.ts` (`LLMClasses`).

## Constants

```ts
const APP_ID = "continue-comstar";
const OVERLAY_TTL_SECONDS = 3600;
const DEFAULT_IDLE_TIMEOUT_SECONDS = 0; // wait forever
```

Default model string on the Continue side: `"ao_reach"`. `listModels()` returns `[sessionOverlay]` (pack name).

## Modules

| File | Role |
|------|------|
| `AOReach.ts` | Socket, hello, overlay register, chat, cancel, idle watchdog |
| `aoReachOverlay.ts` | Load YAML, `client.*` ids, inject filesystem MCP |
| `aoReachFilesystemMcp.ts` | In-process MCP HTTP JSON-RPC |
| `aoReachMtls.ts` | Load `cert.pem` / `key.pem` / `ca.pem` |

## Lifecycle

```mermaid
flowchart TD
  C[constructor: validate baseUrl, apiKey, overlay] --> E[ensureConnection]
  E --> H[hello within 10s]
  H --> R[registerOverlayStreaming]
  R --> A[session_overlay_ack]
  A --> T[scheduleOverlayRefresh ~48 min]
  A --> CH[_streamChat: chat frame]
  CH --> F[demux status / chunk / run_end by questionId]
```

### Connection

- `getWsUrl()` normalizes scheme and forces `/ws`
- Up to **5** connect attempts, delay `250 * 2^(attempt-1)` ms
- Hello timeout **10s**
- Optional `ws` `ClientOptions` from mTLS material (`rejectUnauthorized: true`)

### After hello

Requires `hello.sessionOverlay === true`. If `filesystemTunnel`, also `hello.mcpTunnel === true`. Then pack overlay and send `session_overlay_register`.

### Chat

`_streamChat`:

1. Yield thinking `Preparing AO session…` if overlay not yet acked
2. Connect + register (streaming overlay `status` into thinking)
3. Send `{ type: "chat", text, questionId, runMode: "dynamic", appId, selectedAgentProviderIds, tokenId }`
4. `text` is Continue messages rendered as `<role>\n${body}` joined by newlines — **not** OpenAI JSON
5. Demux frames for that `questionId` until `run_end`

`_streamComplete` funnels through the same chat path.

### Cancel

| Situation | Frame |
|-----------|--------|
| User abort during overlay prepare | `{ type: "cancel", target: "overlay" }` |
| User abort during a turn | `{ type: "cancel", questionId }` |

`phase` / `code` `cancelled` is not treated as an orchestration error.

## Idle watchdog

Each inbound frame calls `onActivity`. If `timeoutSeconds > 0` and no frame arrives for that many seconds, the turn fails with a “stopped reporting progress” error. Overlay pull percentages count as activity (v0.12.0).

## Overlay refresh

Timer: `Math.max(60_000, OVERLAY_TTL_SECONDS * 1000 * 0.8)` → **2880s**. Reloads YAML from disk and re-registers with `{ force: true }`. Same 0.8×TTL pattern as the Python AO Reach `SessionBridge`.

## Tests

| File | Kind |
|------|------|
| `AOReach.test.ts` | Packer, mTLS loader, filesystem MCP, construction |
| `AOReach.protocol.vitest.ts` | Mock `engine-ws/1` including overlay-pull |
| `AOReach.live.test.ts` | Real engine when `AO_REACH_LIVE` is set |
| `core/test/aoReachMockEngine.ts` | Mock server |

[[Testing]]

## What it does not do

- No HTTP `/v1/chat/completions`
- No Ollama `/api/chat` from the extension
- No Continue function-calling loop for daemon tools — tools are AO MCP
- CLI (`extensions/cli`) has no AO Reach client; VS Code is the consumer
