# Privacy

## Inference path (COMSTAR guarantee)

Chat, edit, and overlay YAML go **only** to `baseUrl` over `engine-ws/1`. If that URL is on your LAN (`wss://ao.lan:8765`, Jetson `172.16.90.20:8765`), code does not go to a cloud LLM **unless a server-side overlay or MCP calls an external API**. That call is under your engine YAML, not the marketplace extension.

Workspace file bytes for tools travel on the **same socket** via [[Filesystem-tunnel]]. The daemon does not open a connection back to the laptop.

The extension holds **no** persistent AO session store. Long-term memory is daemon SQLite. [[Sessions-and-memory]]

## What is sent on each turn

- Bearer token and identity headers
- Packed agents / skills / MCPs (`session_overlay_register`)
- Rendered chat text (whatever Continue already put in context: selection, `@` providers, etc.)
- MCP tunnel JSON-RPC for filesystem tools

## What stays local

- Continue codebase index / `all-MiniLM-L6-v2` embeddings in the VSIX
- GUI history on disk under `~/.continue` (Continue product state)
- Files never requested by the agent

## Upstream Continue leftovers (read this)

This is still a Continue fork. **AO Reach inference is private; the rest of Continue is not automatically air-gapped.**

| Feature | Default / note |
|---------|----------------|
| `continue.telemetryEnabled` / anonymous telemetry | Often **on** in upstream settings |
| `continue.remoteConfigServerUrl` / `userToken` | Optional team config sync — do not set |
| `DataLogger` / `data:` destinations in YAML | Can POST elsewhere if you add them |
| Extra models with `provider: openai` etc. | Those providers are called **directly** |

If you add a non-`ao_reach` model to `config.yaml`, you have left the COMSTAR path.

Disable Continue telemetry in VS Code settings if you need a strict LAN posture. Do not rely on the landing-page slogan alone.

## Licence

Apache-2.0, same as Continue and agentic-orchestration. Root `LICENSE` still carries Continue Dev, Inc. copyright for upstream code.
