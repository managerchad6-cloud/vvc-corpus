# VVC LiveStream — Architecture

## Overview

Two Node.js servers. One pipeline. One HLS stream.

The system is split into a Chat API Server and an Animation Server. They communicate over HTTP. The Animation Server is the hub — it owns the stream, the compositor, the orchestrator, and the director console. The Chat API Server handles incoming viewer messages and routes them into the pipeline.

Production runs on a Linux VPS with Cloudflare tunnel for remote access and GitHub webhook auto-deploy.

---

## Two-Server Architecture

### Chat API Server — `server.js`, port 3002

Responsibilities:
- Receives incoming viewer messages from clients
- Routes messages to Chad or Virgin via LLM classification (GPT-4o determines which character should respond)
- Builds per-character system prompts with rolling memory (~600-char summary injected)
- Calls Animation Server pipeline endpoint to create segments and queue them
- Detects `/meme` commands before forwarding to ChatIntakeAgent — meme commands bypass normal chat intake entirely
- Exposes REST endpoints consumed by Director Console and external callers

### Animation Server — `animation-server/server.js`, port 3003

Responsibilities:
- Central hub: initializes all services on startup
- Renders video frames in real time via Sharp image compositing
- Manages HLS stream output via FFmpeg (H.264, 1280x720, 30fps, 1-second segments)
- Runs the Orchestrator and all its sub-systems
- Serves the Director Console (WebSocket real-time updates + REST control endpoints)
- Handles meme intake, approval queue, and generation
- Hosts all pipeline state (segments, render queue, buffer monitor)

---

## Frame Rendering Pipeline

### Source Assets

PSD layers exported at 3840x2160. Output scaled to 1280x720 (1/3 scale). All composition happens at output resolution using Sharp.

### Per-Frame Composition Stack (bottom to top)

1. **Background base** — static scene image
2. **Expression layers** — eyes and eyebrows per character, with pixel offsets for positioning
3. **Nose layers** — per character
4. **TV viewport** — active video frame or chart image (plays actual video during video reaction sessions)
5. **TV screen reflection overlay** — glass sheen composited over TV
6. **Mouth shape** — phoneme-driven PNG, updated per-frame from live lip sync analysis
7. **Blink overlay** — autonomous per-character blink controller, independent random timing
8. **Chat overlay** — Twitch-style message log, max 8 messages, 45-second expiry per message
9. **Ticker strip** — scrolling bottom bar, 120px/sec right-to-left, multi-slot playlist
10. **Meme queue overlay** — top-right corner, shows pending and active memes
11. **Fire animation** — 5 frame pairs, three modes: circular, pingpong, random

### Compositor Cache System

Three levels of caching to minimize Sharp re-composition cost per frame:

| Cache | Key | Capacity | What It Holds |
|---|---|---|---|
| L1 `exprBaseCache` | Expression state hash | 25 entries | Expression base composites (background + expression layers) |
| L2 `frameCache` | Frame state excluding mouth/blink | 50 entries | Full frames without mouth shape or blink overlay |
| Output cache | Final frame state | 10 entries | Final output frames ready to push to FFmpeg |
| Expression layer cache | Per-layer parameters | 300 entries | Individual expression layer renders |

Committed-base pattern: cache swaps during expression changes are atomic — no partial frame with mixed states.

---

## Audio Pipeline

### TTS Generation

1. ElevenLabs API called per dialogue line with character voice ID and settings
2. Response: MP3 audio file per line
3. MP3 decoded to raw PCM for lip sync analysis
4. Audio pushed to `SyncedPlayback`, queued for FFmpeg input at correct timing offset

### Lip Sync Analysis (Real-Time, Per-Frame)

From PCM data per character:
- **RMS energy** → detects open vs. closed mouth (silence detection)
- **Zero-crossing rate (ZCR)** → frequency content classification
- **Spectral centroid** → tone position in frequency spectrum
- Combined signal maps to the **Preston Blair phoneme set**: A, B, C, D, E, F, G, H, SMILE, SURPRISE
- Each phoneme maps to a corresponding mouth shape PNG
- Phoneme evaluated per frame; mouth PNG applied to compositor in real time

### Background Music

- Source: internet radio stream ingested via FFmpeg subprocess
- Ring buffer: 10-second capacity
- Pre-buffer gate: 2-second minimum fill before emit (prevents dropout from FFmpeg burst)
- Mix level: 20% volume, layered under character voices in the HLS stream

### HLS Stream Output

- Video: H.264 encoded by FFmpeg
- Resolution: 1280x720
- Frame rate: 30fps
- Segment duration: 1 second
- Output: `.m3u8` manifest + `.ts` segments
- Manifest paths always Unix-style (cross-platform path resolution in `platform.js`)

---

## Content Pipeline — Orchestrator

The Orchestrator coordinates all content generation, rendering, and playback. It is initialized inside the Animation Server on startup.

### Sub-Systems

**ScriptGenerator**
- GPT-4o generates scripts for all segment types
- Produces array of `{speaker, text}` lines per segment
- Handles all segment types: chat-response, auto-convo, tweet-response, meme-reaction, chart-analysis, hype, video-reaction, bridge, filler, custom-script

**BridgeGenerator**
- Generates 1-line transition segments between topic changes
- Always the opposite speaker from whoever opens the incoming segment
- Strips prohibited pivot phrases: "speaking of," "that reminds me," "on that note," and similar clichés
- Bridge inserted just before the target segment; target waits for bridge audio to complete (gating)

**FillerGenerator**
- Generates 3–5 exchange autonomous conversations when the pipeline is empty
- Disabled by default (`filler.enabled: false` in `orchestrator-config.json`)
- Activates only if explicitly enabled by the Director

**SegmentRenderer**
- Two-phase: TTS all lines in parallel, then push audio to pipeline in order
- Maximum 3 concurrent TTS calls
- Audio pushed to `/render` in pipeline order even if TTS completes out of order (preserves segment sequence)

**PlaybackController**
- Event-driven: detects when on-air segment audio finishes → calls `segmentDone()`
- Fires on-air hook when segment starts playing → triggers expand chain generation
- Manages expand chain probabilistic logic (see `shows.md`)
- Generates next content while current segment is on-air — no silence gap between segments

**BufferMonitor**
- Tracks seconds of audio in pipeline ahead of current playback position
- Warning threshold: 15 seconds remaining
- Critical threshold: 5 seconds remaining
- At critical: escalates to Director Console and may force filler generation if enabled

**ChatIntakeAgent**
- Filters incoming viewer messages before they reach the script generator
- Injection blocklist: 17 hardcoded patterns (prompt injection attempts, jailbreak attempts)
- Length filter: 2–300 characters
- Rate limit: 6 messages per 60 seconds per source
- Deduplication: last 10 messages tracked, duplicates discarded
- Hold mode: during video reaction sessions, chat intake is held and flushed after session ends
- Auto-approve toggle: if off (default), messages go to Director intake queue; if on, they go directly to pipeline

**PumpChatListener**
- Ingests pump.fun chat room via `pump-chat-client` npm package
- Requires `PUMP_FUN_TOKEN` environment variable
- Detects `/meme` commands before forwarding to ChatIntakeAgent
- Routes regular messages to ChatIntakeAgent

**XChatListener**
- Ingests X live broadcast chat via Puppeteer
- Requires valid X auth cookies and broadcast ID
- DOM selector discovery: tries 8 selectors sequentially, falls back to `<body>` if none match
- Uses MutationObserver to detect new chat messages
- Detects `/meme` commands before forwarding to ChatIntakeAgent

---

## External Service Dependencies

| Service | URL / Package | Purpose | Fragility |
|---|---|---|---|
| ElevenLabs API | `api.elevenlabs.io` | TTS voice synthesis for all dialogue | Critical — no audio without it. No fallback. |
| OpenAI GPT-4o | `api.openai.com` | Script generation, message routing, memory updates, chart vision, tweet vision | Critical — no content without it. No fallback. |
| Meme API | `http://93.127.214.75:8000` | Meme image generation for /meme commands | Critical for /meme feature. Single IP, Builder-controlled. No fallback. No SLA. |
| DexScreener API | `api.dexscreener.com` | $VVC token price, 24h stats | Non-critical. Stream runs without it; price display goes blank. 60s TTL cache. |
| GeckoTerminal API | `api.geckoterminal.com` | Post-migration OHLCV data for chart analysis | Non-critical. Chart analysis unavailable without it. |
| pump.fun trades API | `pump.fun` | Pre-migration OHLCV data | Non-critical. Chart analysis fallback only during bonding phase. |
| pump-chat-client | npm package | pump.fun chat room integration | Moderately fragile. Third-party npm; pump.fun API changes could break it at any release. |
| X.com (Puppeteer) | Puppeteer + auth cookies | X broadcast chat ingestion + tweet scraping | Fragile. No official API. DOM changes or auth changes break it silently. |
| YouTube (yt-dlp) | `yt-dlp` binary + YouTube Transcript API | Video download + transcript for video reaction | Moderately fragile. Depends on yt-dlp installed on VPS and YouTube not blocking. |
| Puppeteer (headless Chrome) | Local Chromium | X scraping, chart rendering | Runtime dependency. Must be installed on VPS. |

### Fragility Notes

**Meme API:** Hardcoded to `http://93.127.214.75:8000`. If that server is down, all /meme commands fail silently. The Builder controls this server. There is no fallback endpoint and no retry logic beyond the request timeout. See `meme-command.md` for degradation behavior.

**X/Puppeteer:** DOM-based scraping of a hostile surface. X has changed auth flows, chat selectors, and page structure in the past. Breakages are silent until someone notices chat responses have stopped. X chat selector discovery tries 8 selectors; if all fail, it attaches to `<body>` and generates noise. Requires active, valid X auth cookies — these expire and must be refreshed manually via Director Console.

**pump-chat-client:** Wraps pump.fun's undocumented API. Treat as fragile. Any pump.fun deploy can break it.

---

## Deployment

### Stack

- **VPS:** Linux (Ubuntu recommended). This is the production environment.
- **Development:** Windows. Cross-platform path resolution handled by `platform.js`. FFmpeg binary path resolved at runtime.
- **Tunnel:** Cloudflare tunnel for remote access to Director Console and stream endpoints.
- **Auto-deploy:** GitHub webhook on port 3945, HMAC-SHA256 signature verification. Push to main branch triggers pull + restart.

### Known FFmpeg Issue on Windows

Running the Animation Server from within Cursor terminal on Windows produces `EPERM` (permission denied) errors from FFmpeg. This is a terminal-level permission issue, not a code issue.

**Workaround:** Run the Animation Server from a standard Windows terminal (PowerShell or CMD), not from within Cursor. This is development-only; Linux VPS production does not have this issue.

### Process Management

On VPS: use `pm2` or equivalent to keep both servers running. The GitHub webhook handler (port 3945) triggers `git pull` and restarts both servers on push. Verify both servers restart cleanly after deploy — FFmpeg subprocess must re-initialize.

### Configuration Files

- `orchestrator-config.json` — orchestrator settings (filler enable/disable, auto-approve toggle, buffer thresholds, model selection, TTS concurrency)
- Voice/personality config — persisted to disk via `persistVoicesFile()` on live update, no restart required
- Twitter auth cookies — configured via Director Console, persisted

---

## Known Fragile Points — Operational Guidance

**1. Meme API single point of failure**
Treat the meme API as always-possibly-down. Before launch sessions, verify `http://93.127.214.75:8000` is responding. Contact Builder if it is down — they control the server. During downtime: disable meme intake via Director Console to prevent a queue backlog of failing requests.

**2. X/Puppeteer breakage**
If tweet responses stop or X chat goes silent, check Puppeteer logs first. Common causes: expired auth cookies (refresh via Director Console Twitter config), DOM selector changes (requires code update to `XChatListener`), X rate limiting headless Chrome. Don't assume the stream is broken — audio may still be running fine.

**3. X chat selector noise**
If XChatListener falls back to `<body>` observer, it will generate many false messages. Symptom: rapid-fire nonsense chat responses filling the pipeline. Mitigation: disable X chat intake via Director Console until selectors are fixed.

**4. yt-dlp dependency**
Video reaction sessions require `yt-dlp` installed on the VPS and in PATH. Verify before attempting a video reaction: `yt-dlp --version`. If YouTube is blocking, downloads will time out — do not queue video reaction sessions until resolved.

**5. FFmpeg EPERM on Windows**
Development only. Always run Animation Server from a standard terminal, not Cursor.

**6. pump-chat-client breakage**
If pump.fun chat goes silent, check npm package version and pump.fun API status. May require a patch release or manual monkey-patch.

**7. LLM cost accumulation**
GPT-4o is called for every script, every expansion, every bridge, every tweet, every chart analysis, every memory update. During active chat sessions with expand chain enabled, costs compound. Monitor OpenAI usage dashboard. See `operations.md` for cost governance posture.
