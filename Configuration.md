# Configuration

Authoritative examples: [`config.example.yaml`](https://github.com/zlatko-lakisic/continue-comstar/blob/main/config.example.yaml). Schema: `packages/config-yaml/src/schemas/models.ts`, `packages/config-types`, `core/index.d.ts` (`LLMOptions`).

Runtime file: `~/.continue/config.yaml` or `$CONTINUE_GLOBAL_DIR/config.yaml`. F5 uses `extensions/.continue-debug`.

## Example profiles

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
    # mtlsMaterialDir: ~/.continue-comstar/ao-mtls
    # filesystemTunnel: true
    # agentDefinition: C:/Users/you/.continue-comstar/agents/code_assistant.yaml

  - name: COMSTAR Review
    provider: ao_reach
    baseUrl: wss://ao.lan:8765
    apiKey: $AO_REACH_TOKEN
    sessionOverlay: comstar-code-review
    sessionId: continue-comstar-review
    timeoutSeconds: 0
    streamingEnabled: true

context:
  - provider: code
  - provider: docs
  - provider: diff
  - provider: terminal
  - provider: problems
  - provider: folder
  - provider: codebase
```

## `ao_reach` model fields

| Field | Required | Default | Meaning |
|-------|----------|---------|---------|
| `provider` | yes | — | Must be `ao_reach` |
| `name` | yes | — | Profile title in the model picker (`name`, not `title`) |
| `baseUrl` | yes | — | Engine URL. `apiBase` is accepted as fallback. Path is forced to `/ws`. |
| `apiKey` | yes* | env | Bearer token. `*` omitted / `$AO_REACH_TOKEN` / `${AO_REACH_TOKEN}` → `AO_REACH_TOKEN` |
| `sessionOverlay` | yes** | — | Pack directory name under `overlays/` |
| `agentDefinition` | yes** | — | Path to one agent YAML **or** an overlay folder. **Overrides** `sessionOverlay`. |
| `sessionId` | no | `continue-comstar-{workspaceName}` | AO session key |
| `timeoutSeconds` | no | **`0`** (wait forever) | Seconds of **silence** before abort |
| `streamingEnabled` | no | `true` | Stream stdout chunks; `false` buffers until `run_end` |
| `filesystemTunnel` | no | `true` | Workspace MCP reverse tunnel |
| `mtlsMaterialDir` | no | `AO_REACH_MTLS_DIR` | Folder with `cert.pem`, `key.pem`, `ca.pem` |
| `userName` | no | env / OS / `continue-comstar` | `x-agentic-user-name` |

`**` At least one of `agentDefinition` or `sessionOverlay` is required.

Injected by the YAML loader (not typically written by hand): `workspaceName`, `workspaceDirs`, `overlayRoot`.

### `baseUrl`

Accepted: `wss://`, `ws://`, `https://`, `http://`.  
`http` → `ws`, `https` → `wss`. Query and hash stripped. Pathname always `/ws`.

Examples:

- `wss://ao.lan:8765`
- `wss://172.16.90.20:8765` (Jetson live-test default)
- `https://ao.lan:8765` (same, upgraded to `wss`)

Wrong: `http://your-jetson:8000`, web UI `:30487`, a raw Ollama URL.

mTLS requires `https://` or `wss://`. [[mTLS]]

### `timeoutSeconds`

Idle watchdog, not a job deadline. Heartbeats (~10s) and overlay-pull `status` frames reset it. Use `0` for long first-time model pulls. README sometimes shows `300`; **code default is `0`**.

### `agentDefinition` vs `sessionOverlay`

| Setup | What happens |
|-------|----------------|
| `sessionOverlay: comstar-code` | Pack from VSIX / repo `overlays/comstar-code/` |
| `agentDefinition: /path/to/code_assistant.yaml` | That file only; `sessionOverlay` display name becomes the basename |
| `agentDefinition: /path/to/overlay-folder` | Folder with `agent_providers/*.yaml` (same layout as shipped packs) |

Edit YAML on disk, then **reconnect** (or wait ~48 min for TTL refresh). [[Overlays]]

## Environment variables (client)

| Variable | Use |
|----------|-----|
| `AO_REACH_TOKEN` | API key |
| `AO_REACH_USER` | Identity header |
| `AO_REACH_MTLS_DIR` | PEM directory |
| `AO_REACH_OVERLAY_ROOT` | Override pack root |
| `CONTINUE_GLOBAL_DIR` | Continue home (config, logs) |
| `AO_REACH_LIVE` | Enable live Jest against a real engine |
| `AO_REACH_BASE_URL` | Live-test engine URL |

Optional dotenv: `~/.continue/.env`.

## Engine environment (daemon)

Not set in Continue YAML. Required on the host that serves `/ws`:

| Variable | Role |
|----------|------|
| `AGENTIC_SERVE_SESSION_OVERLAY=1` | Overlay register |
| `AGENTIC_SERVE_MCP_TUNNEL=1` | Filesystem tunnel |
| `AGENTIC_SERVE_STREAM_STDOUT=1` | Assistant token stream |
| `AGENTIC_SERVE_STREAM_THOUGHTS=1` | Thinking stream |
| `AGENTIC_SERVE_HEARTBEAT_SECONDS` | Default 10 |

See the [agentic-orchestration Configuration wiki](https://github.com/zlatko-lakisic/agentic-orchestration/wiki/Configuration) for the full engine catalog.

## Continue context providers

The example enables `code`, `docs`, `diff`, `terminal`, `problems`, `folder`, `codebase`. Those still run **in the editor** (local index / embeddings). The packed prompt is then sent to AO as `chat.text`. They do not select the daemon model.

## Top-level YAML

Standard Continue `schema: v1` document: `name`, `version`, `models`, `context`, plus optional `mcpServers`, `rules`, `prompts`, `docs`. Extra Continue MCP servers in this file are **not** the AO overlay MCP path. Workspace tools for COMSTAR go through [[Filesystem-tunnel]] and overlay `mcp_providers`.
