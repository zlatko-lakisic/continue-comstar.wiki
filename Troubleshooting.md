# Troubleshooting

## Logs

| Place | How |
|-------|-----|
| Extension host | Command **Comstar (Continue): View Logs** (`continue.viewLogs`) |
| Core | `~/.continue/logs/core.log` |
| Prompts | `~/.continue/logs/prompt.log` |
| F5 | `extensions/.continue-debug/` instead of `~/.continue` |
| Console panel | Setting `continue.enableConsole` |
| Engine | daemon / k3s logs on the AO host |

Winston prefix: `[@continuedev]`. AOReach uses `Logger.debug` / `warn` / `error`.

## Error strings → cause

| Message (substring) | Likely cause |
|---------------------|--------------|
| `AO Reach requires baseUrl` | Missing `baseUrl` / `apiBase` |
| `requires apiKey` / `AO_REACH_TOKEN` | Token not in YAML or env |
| `requires agentDefinition` / `sessionOverlay` | No pack and no YAML path |
| `Invalid AO Reach baseUrl` | Not `ws(s)://` or `http(s)://` |
| `overlay root not found` | Set `AO_REACH_OVERLAY_ROOT` or reinstall VSIX |
| `session overlay "…" not found` | Pack name typo (`comstar-code` vs path) |
| `agentDefinition not found` | Bad path |
| `has no agent YAML` | Empty overlay folder |
| `session overlays are disabled` | Engine: `AGENTIC_SERVE_SESSION_OVERLAY=1` |
| `MCP tunnel is disabled` | Engine: `AGENTIC_SERVE_MCP_TUNNEL=1` or set `filesystemTunnel: false` |
| `did not send a hello frame` | Not the engine `/ws` (wrong port — web UI 30487 vs engine 8765) |
| `missing client certificate` / mTLS | [[mTLS]] enrollment |
| `auth failed` | Bad `AO_REACH_TOKEN` |
| `endpoint unreachable` | Network, DNS `ao.lan`, firewall, engine down |
| `Timed out waiting for session_overlay_ack` | Pull hanging **and** no status frames; raise/zero idle timeout; check Ollama |
| `stopped reporting progress for Ns` | Engine silent; logs; `timeoutSeconds: 0` |
| `session overlay registration failed` | `session_overlay_denied` — `appId`, YAML, engine overlay module |
| `filesystem tunnel requires at least one open workspace folder` | Open a folder, not a single loose file |
| `Error activating the Comstar (Continue) extension` | View Logs / Retry; native module or corrupt VSIX |

Connect retries **5** times with exponential backoff from 250ms.

## Idle timeout vs hung pull

`timeoutSeconds` measures **silence**. If you still use `300` and the engine does not emit v0.12.0 pull `status`, a large `qwen3.6:27b` download can fail. Prefer `timeoutSeconds: 0` on first connect, or upgrade the engine to advertise overlay prepare progress. [[Streaming-and-progress]]

## Hello succeeded, chat empty

- Overlay registered but planner/agent failed — engine logs
- `streamingEnabled: true` but no stdout flag — wait for `run_end` or enable `AGENTIC_SERVE_STREAM_STDOUT=1`
- Wrong model profile selected (a leftover OpenAI profile)

## mTLS / 1008

Close code 1008 with certificate language → client cert not presented or not enrolled. IP SAN: use the IP in `baseUrl` that is on the server cert. [[mTLS]]

## Telemetry / unexpected egress

Not an AO Reach bug — [[Privacy]].

## Getting a clean reproduction

1. Note `sessionId` and `baseUrl`
2. Engine log around the `questionId` / overlay register
3. Core log from the same timestamp
4. Whether thinking showed **Preparing AO session…** and any `%` pull lines
