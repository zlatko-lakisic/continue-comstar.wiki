# COMSTAR family

continue-comstar is one **face** of the same orchestration backend. Other faces share session overlay + Reach, not this VS Code codebase.

```mermaid
flowchart TB
  AO[agentic-orchestration daemon]
  R[AO Reach engine-ws/1 :8765]
  AO --- R
  R --> VS[continue-comstar<br/>VS Code]
  R --> OC[OpenClaw / other hosts]
  R --> Voice[COMSTAR voice / terminal]
  R --> Web[AO Web UI :30487]
```

| Repo | Role |
|------|------|
| [agentic-orchestration](https://github.com/zlatko-lakisic/agentic-orchestration) | Engine: planner, agents, MCP, KB, k3s/Jetson deploy |
| [agentic-orchestration-reach](https://github.com/zlatko-lakisic/agentic-orchestration-reach) | Protocol + SDKs (Python/Dart). continue-comstar implements a **TypeScript** client in-tree, it does not vendor this repo |
| [continue-comstar](https://github.com/zlatko-lakisic/continue-comstar) | This extension |
| [comstar](https://github.com/zlatko-lakisic/comstar) | Other UI surfaces (voice/terminal) as linked from the README |

## Ports (edge / Jetson)

| Port | Service |
|------|---------|
| **8765** | Engine Reach (hostPort / NodePort **30765**) — **`baseUrl`** |
| **30487** | Web UI NodePort — **not** the extension endpoint |

`appId` for this client is always **`continue-comstar`**. The daemon uses it on `session_overlay_register`.

## Protocol versions

| Reach | continue-comstar needs |
|-------|------------------------|
| v0.11.0 | Per-turn cancel |
| **v0.12.0** | Overlay prepare / pull **status** stream (percentages in thinking / toolbar) |

Pin the engine to a Reach revision that matches the client you ship.

## Wiki split

- **This wiki** — editor client, `ao_reach`, overlays, VSIX, Pages
- **[agentic-orchestration wiki](https://github.com/zlatko-lakisic/agentic-orchestration/wiki)** — daemon catalogs, dynamic planning, k3s, mTLS enrollment, MCP catalog

Do not duplicate engine env catalogs here; link out.
