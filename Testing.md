# Testing

COMSTAR-specific tests sit next to the client. Upstream Continue suites still exist and are large; they are not a substitute for AO Reach contract tests.

## Unit (`AOReach.test.ts`)

Covers:

- Overlay packer (`packSessionOverlay` / `packAgentDefinition`)
- Construction without `sessionOverlay` when `agentDefinition` is set
- mTLS loader (`cert.pem` / `key.pem` / `ca.pem`)
- In-process filesystem MCP allowlist / tools
- `sessionId` derivation

## Protocol (`AOReach.protocol.vitest.ts`)

Uses `core/test/aoReachMockEngine.ts` to fake `engine-ws/1`.

Important case **overlay-pull**: thinking must include `Preparing AO session`, `Downloading qwen3.6:27b — 40%`, then `84%`, and the idle timeout must **not** fire while `status` frames continue.

Also: hello capabilities, overlay deny, chat demux, cancel.

## Live (`AOReach.live.test.ts`)

Skipped unless `AO_REACH_LIVE` is set. Hits a real engine.

```bash
npx jest llm/llms/AOReach.live.test.ts --testTimeout=300000
```

Typical env:

- `AO_REACH_LIVE=1`
- `AO_REACH_BASE_URL=wss://172.16.90.20:8765`
- `AO_REACH_TOKEN=…`
- optional `AO_REACH_MTLS_DIR=~/.continue-comstar/ao-mtls`

Uses `sessionOverlay: comstar-code`. Needs overlay + MCP flags on the engine and a pullable model.

## Mock engine

`aoReachMockEngine.ts` emits `hello`, overlay ack, optional pull `status`, `chunk`, `run_end`, and can send `mcp_tunnel_request`. Keep it aligned with `ws.py` when the protocol moves (e.g. v0.12.0 prepare stream).

## CI note

This fork still contains Continue’s GitHub Actions (PR checks, VSIX upload, docs-site). COMSTAR Pages deploy is `.github/workflows/docs-gh-pages.yml` — [[GitHub-Pages]]. Dependabot PR storms can starve runners; Pages deploys need an `ubuntu-latest` slot.
