# Streaming and progress

continue-comstar maps AO frames onto Continue’s **thinking** and **assistant** channels so long daemon runs stay visible.

## Two streams

| AO `chunk.stream` | Continue role | Engine flag |
|-------------------|---------------|-------------|
| `thought` | `thinking` | `AGENTIC_SERVE_STREAM_THOUGHTS=1` |
| `stdout` | `assistant` | `AGENTIC_SERVE_STREAM_STDOUT=1` |

If `streamingEnabled: false`, stdout is buffered until `run_end`, then yielded as one assistant message. Thinking can still stream.

`status` frames become extra thinking lines via `progressLine()` (`[step/N] message`). Duplicate lines and `phase: done` are skipped.

## Overlay prepare (AO Reach v0.12.0)

Before `session_overlay_ack`, the client:

1. Yields **Preparing AO session…**
2. Listens for `status` / `chunk` **without** `questionId`
3. Shows engine pull progress, e.g. `Downloading qwen3.6:27b — 40%` then `84%`

The idle watchdog is re-armed by those frames, so a long Ollama pull should not trip `timeoutSeconds` if the engine keeps talking.

Cancel during this phase: `{ type: "cancel", target: "overlay" }` (cancels in-flight pull when the engine supports it).

## GUI toolbar

Recent fork work (Generating toolbar / thinking peek):

| File | Behavior |
|------|----------|
| `gui/src/util/streamingStatusText.ts` | `latestStreamingStatusText`, `looksLikeAoProgress` |
| `LumpToolbar/StreamingToolbar.tsx` | Shows last thinking line instead of generic “Generating” |
| `belowMainInput/ThinkingBlockPeek.tsx` | Auto-expands when content looks like AO progress |

`looksLikeAoProgress` matches: `preparing ao`, `preparing session`, `download`, `pulling`, `handshake`, `connecting`, `warming`, or a percentage (`/\d+\s*%/`).

## Heartbeats

While a run is alive, the engine sends `status` with `heartbeat: true` about every 10 seconds (`AGENTIC_SERVE_HEARTBEAT_SECONDS`). They keep the connection and the idle timer honest. They may or may not show as distinct UI lines depending on `progressLine` dedup.

## What “stuck on Generating” usually means

1. Continue autodetected ChatML for `ao_reach` and `streamChat` dropped thinking (`_streamComplete` keeps assistant only). Fixed by clearing `templateMessages` on AOReach and listing `ao_reach` in `PROVIDER_HANDLES_TEMPLATING`. If **Preparing AO session…** never appears, it is this client path, not engine flags.
2. Engine not streaming thoughts/stdout — enable the `AGENTIC_SERVE_STREAM_*` flags
3. Overlay pull with no v0.12.0 status — upgrade Reach/engine; set `timeoutSeconds: 0`
4. Planner running with only heartbeats — wait; check engine logs
5. WebSocket dropped — reconnect; see [[Troubleshooting]]
