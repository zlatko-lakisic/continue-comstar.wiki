# Differences from Continue

continue-comstar is a **full Continue monorepo fork**, not a thin plugin. Most GUI, indexing, CLI, and JetBrains code is upstream. The COMSTAR delta is the inference path plus branding and a landing page.

## Inference

| | continue-comstar `ao_reach` | Upstream OpenAI / Ollama / … |
|--|----------------------------|------------------------------|
| Transport | Persistent WebSocket `/ws` | HTTP |
| Who runs the model | Daemon overlay YAML | `model:` in Continue config |
| Tools | AO MCP + filesystem tunnel | Continue tool loop / provider tools |
| Memory | Daemon session + SQLite KB | Mostly per-request |
| Streaming | `thought` / `stdout` + `status` | SSE / NDJSON tokens |

## Files that are the fork

| Area | Paths |
|------|--------|
| Client | `core/llm/llms/AOReach.ts`, `aoReachOverlay.ts`, `aoReachFilesystemMcp.ts`, `aoReachMtls.ts` |
| Registry | `AOReach` first in `core/llm/llms/index.ts` |
| Schema | `ao_reach` + overlay fields in `packages/config-yaml`, `packages/config-types`, `core/index.d.ts` |
| Packs | `overlays/`, copied to `extensions/vscode/overlays/` |
| Tests | `AOReach*.ts`, `aoReachMockEngine.ts` |
| Example config | `config.example.yaml` |
| Branding | `extensions/vscode/package.json`, `media/comstar-*.png`, root `comstar-banner.png` |
| GUI | AO progress helpers under `gui/src/util/streamingStatusText.ts` and toolbar/peek |
| Pages | `docs/index.html`, `docs/assets/`, `docs-gh-pages.yml` |
| README | Rewritten as COMSTAR editor face |

## What stayed Continue

- Command ids `continue.*`
- GUI architecture, apply/reject diffs, `@` context providers
- Local embeddings model in the VSIX
- IntelliJ, CLI, Mintlify `docs/*.mdx`, `docs-site/`
- Optional telemetry and remote config settings — [[Privacy]]
- Apache-2.0 / Continue Dev copyright on `LICENSE`

## Practical consequence

You can still add `provider: anthropic` in YAML; the fork did not delete those classes. Doing so **bypasses** COMSTAR. For the product story (no cloud, daemon brain), only ship `ao_reach` profiles.

## Versioning

Extension semver (`1.3.42` today) follows Continue’s VS Code numbering more than AO releases. Protocol compatibility is called out against **AO Reach tags** (v0.12.0), not Continue marketplace versions.
