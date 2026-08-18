# Sessions and memory

AO sessions persist **on the daemon**, not in the VS Code extension. Restarting the IDE with the same `sessionId` reattaches to the same orchestration session and SQLite knowledge base.

## `sessionId`

Default:

```ts
`continue-comstar-${workspaceName || "workspace"}`
```

`workspaceName` is the basename of the first workspace folder (`loadYaml.ts`). Example: folder `sample-workspace` → `continue-comstar-sample-workspace`.

Pin it when you want a stable brain across folder names or machines:

```yaml
sessionId: comstar-zlatko-global
```

The Review example uses `sessionId: continue-comstar-review` so code and review profiles do not share memory.

Sent as header `x-agentic-session-id`.

## What the daemon stores

| Store | Typical path on engine host | Role |
|-------|-----------------------------|------|
| Session JSON | `__orchestrator_sessions__/` | Transcript / run state |
| Knowledge base | `__orchestrator_kb__/` SQLite FTS | Accumulated codebase facts |
| Learning | `__orchestrator_learning__/` | Traces / ratings (engine feature) |

The extension does **not** replicate these files. Clearing memory is a **server** operation (engine / web UI / CLI), not a Continue “new session” that wipes the daemon.

Continue’s own history UI is separate local GUI state. Treat AO `sessionId` as the source of long-term context.

## Identity

| Header | Default chain |
|--------|----------------|
| `x-agentic-user-name` | `userName` → `AO_REACH_USER` → `USERNAME` → `USER` → `"continue-comstar"` |
| `x-agentic-session-id` | configured or derived id |

Engine policy can close with **1008** if identity is missing or rejected.

## Overlay TTL vs session

Overlay registration TTL is **3600s** and is refreshed while connected. The **session** outlives the socket: disconnecting VS Code does not delete daemon session/KB. Reconnect with the same headers to continue.

## New workspace = new default session

Opening a differently named folder derives a new id unless you set `sessionId`. That is usually what you want (one brain per repo). For a personal global assistant, set an explicit id.
