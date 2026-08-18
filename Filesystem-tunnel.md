# Filesystem tunnel

When `filesystemTunnel` is true (default), continue-comstar exposes the **open VS Code workspace** to the daemon as an MCP server. The engine never dials the client LAN. It sends `mcp_tunnel_request` over the same Reach socket; the extension answers `mcp_tunnel_response`.

Requires engine `AGENTIC_SERVE_MCP_TUNNEL=1` (`hello.mcpTunnel === true`).

## How it is advertised

Packed MCP id: `client.filesystem_local`

```
streamable_http.url = tunnel://session-mcp/filesystem
```

The daemon rewrites `tunnel://session-mcp/<alias>` to loopback and reverse-proxies JSON-RPC through the WebSocket. See agentic-orchestration `mcp_tunnel.py`.

## In-process server

Class: `AoReachFilesystemMcp` in `core/llm/llms/aoReachFilesystemMcp.ts`.

| Property | Value |
|----------|--------|
| MCP name | `continue-comstar-filesystem` |
| Version | `1.0.0` |
| Protocol | `2024-11-05` |
| HTTP | POST `/mcp` JSON-RPC |

### Tools

`list_allowed_directories`, `list_directory`, `read_file`, `read_text_file`, `write_file`, `create_directory`, `edit_file`, `get_file_info`, `search_files`, `directory_tree`.

Paths are **allowlisted** to `workspaceDirs` (file URIs converted with `fileURLToPath`). Requests outside the workspace fail.

At least one workspace folder must be open. Empty window → `AO Reach filesystem tunnel requires at least one open workspace folder`.

## Tunnel frame fields

Request: `requestId`, `mcpId`, `method`, `path`, `headers`, `bodyBase64`  
Response: `requestId`, `status`, `headers`, `bodyBase64`

## Overlay YAML

Shipped agents list:

```yaml
mcp_providers:
  - filesystem_local
```

Packing rewrites that to `client.filesystem_local` and injects the tunnel MCP even if you forget — the injected block is what the engine calls.

## Disable

```yaml
filesystemTunnel: false
```

Then hello does not need `mcpTunnel`. Agents that still list `filesystem_local` will not see the workspace.

## Privacy

File bytes travel **only** on the Reach socket to `baseUrl`. They are not uploaded to Continue cloud. If the daemon overlay calls an external MCP or HTTP API, that is a **server-side** choice. [[Privacy]]
