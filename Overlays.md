# Overlays

Overlays are **agent YAML packs** registered on the daemon at connect time. They are how continue-comstar chooses personality, model, and tools **without** putting a model id in `config.yaml`.

Canonical tree: repo [`overlays/`](https://github.com/zlatko-lakisic/continue-comstar/tree/main/overlays). Copied into the VSIX by `extensions/vscode/scripts/prepackage.js`.

## Shipped packs

### `comstar-code` → `code_assistant`

Path: `overlays/comstar-code/agent_providers/code_assistant.yaml`

| Field | Value |
|-------|--------|
| `id` | `code_assistant` (registered as `client.code_assistant`) |
| `type` | `ollama` |
| `model` | `qwen3.6:27b` |
| `mcp_providers` | `filesystem_local` |
| `selfcontained` | `false` |
| `allow_delegation` | `false` |

Prompt: precise working code; use filesystem tools; no markdown headers/bullets unless asked; do not narrate; keep under 200 words unless needed.

### `comstar-code-review` → `code_reviewer`

Path: `overlays/comstar-code-review/agent_providers/code_reviewer.yaml`

Same model and MCP. Prompt: bugs, security, missing tests, clarity; file/line refs and patches; no filler.

There are **no** separate `models/`, `mcp_providers/`, or `prompts/` directories. Those live on the agent YAML. A `documentation_lookup` agent is mentioned in the README as a possible extra file; it is **not shipped**.

## Pack layout the packer understands

| Pattern | Status |
|---------|--------|
| `agent_providers/*.yaml` | Shipped (one agent each) |
| `agent_skills/*.yaml` | Supported, currently empty |
| `*.yaml` at pack root | Fallback if `agent_providers/` is empty |
| Filesystem MCP | Injected at register time, not a file |

## Packing (`aoReachOverlay.ts`)

1. Resolve root: `overlayRoot` option → `AO_REACH_OVERLAY_ROOT` → `<extensionRoot>/overlays` → repo `overlays/`
2. Load agent YAML
3. Prefix bare ids with `client.` (`toClientId`)
4. For `type: ollama`: drop `ollama_host`, force `selfcontained: false` so the **engine** Ollama is used
5. Rewrite `mcp_providers` to `client.*`
6. Inject:

```json
{
  "id": "client.filesystem_local",
  "description": "VS Code workspace (session tunnel)",
  "streamable_http": {
    "url": "tunnel://session-mcp/filesystem",
    "headers": {}
  }
}
```

Register payload: `type: session_overlay_register`, `appId: continue-comstar`, `ttlSeconds: 3600`, packed `agents` / `skills` / `mcps`.

On the engine, missing Ollama models are **pulled** before `session_overlay_ack` (ensure + progress). First connect on a cold Jetson can take minutes — keep `timeoutSeconds: 0` or rely on v0.12.0 status frames. [[Streaming-and-progress]]

## Custom agents (`agentDefinition`)

Preferred for day-to-day edits so you do not rebuild the VSIX:

```yaml
- name: COMSTAR Code
  provider: ao_reach
  baseUrl: wss://ao.lan:8765
  apiKey: $AO_REACH_TOKEN
  agentDefinition: C:/Users/you/.continue-comstar/agents/code_assistant.yaml
```

The path may be:

- A **single** YAML file
- A **folder** with `agent_providers/*.yaml` (same as a shipped pack)

`agentDefinition` **overrides** `sessionOverlay`. The UI pack name becomes the file/folder basename.

After editing YAML: reconnect the model / reload the window. TTL refresh also re-reads the file at ~48 minutes.

## Changing the model

Edit `model:` on the agent YAML (engine catalog must be able to serve it). The extension will not list Ollama tags. `listModels()` is the overlay name.

## VSIX validation

`prepackage.js` fails packaging if these files are missing:

- `overlays/comstar-code/agent_providers/code_assistant.yaml`
- `overlays/comstar-code-review/agent_providers/code_reviewer.yaml`

`.vscodeignore` does not exclude `overlays/`.
