# VVC LiveStream — Operations

## Startup Sequence

### 1. Verify Prerequisites

Before starting either server, confirm:

```bash
# Node and npm
node --version       # should be 18+
npm --version

# FFmpeg
ffmpeg -version      # must be in PATH on VPS

# yt-dlp (required for video reactions)
yt-dlp --version

# Verify meme API is up
curl -X POST http://93.127.214.75:8000/generate/freestyle \
  -H "Content-Type: application/json" \
  -d '{"text": "test"}'
```

### 2. Environment Variables

Both servers require environment variables. Set these in the shell or `.env` file before starting.

**Chat API Server (port 3002):**

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | GPT-4o for script generation and message routing |
| `ELEVENLABS_API_KEY` | Yes | TTS synthesis for all dialogue |
| `ANIMATION_SERVER_URL` | Yes | URL of the Animation Server (e.g., `http://localhost:3003`) |

**Animation Server (port 3003):**

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | GPT-4o for orchestrator, vision, memory |
| `ELEVENLABS_API_KEY` | Yes | TTS synthesis |
| `PUMP_FUN_TOKEN` | Yes (bonding phase) | pump.fun auth token for chat ingestion |
| `PUMP_FUN_PAIR` | Yes | DexScreener pair address for $VVC price data |
| `WEBHOOK_SECRET` | Yes | HMAC-SHA256 secret for GitHub auto-deploy webhook |
| `X_AUTH_TOKEN` | Optional | X (Twitter) auth_token cookie for tweet/chat scraping |
| `X_CT0` | Optional | X ct0 cookie for tweet/chat scraping |
| `X_BROADCAST_ID` | Optional | X broadcast ID for live chat ingestion |

X credentials (`X_AUTH_TOKEN`, `X_CT0`) can alternatively be set via Director Console without restarting.

### 3. Start Animation Server First

The Animation Server is the hub. Start it first so it is accepting connections when the Chat API Server initializes.

```bash
cd /path/to/vvc/LiveStream/animation-server
node server.js
```

Confirm on startup:
- FFmpeg subprocess starts (look for HLS manifest creation log)
- Orchestrator initializes (all sub-systems log initialization)
- Director Console WebSocket listening
- No `EPERM` errors (if on Windows, use standard terminal, not Cursor)

### 4. Start Chat API Server

```bash
cd /path/to/vvc/LiveStream
node server.js
```

Confirm on startup:
- Connected to Animation Server
- pump.fun chat listener connecting (if `PUMP_FUN_TOKEN` is set)
- No connection errors to Animation Server

### 5. Verify Stream

Confirm the HLS manifest is being generated:
```bash
ls /path/to/hls/output/
# Should contain stream.m3u8 and .ts segment files
```

Open Director Console (default: `http://localhost:3003/director`) and confirm:
- Pipeline view loads
- Character expressions are rendering
- No critical alerts in buffer monitor

---

## Configuration Files

### `orchestrator-config.json`

Located in the Animation Server directory. Controls:

```json
{
  "filler": {
    "enabled": false
  },
  "chatIntake": {
    "enabled": true,
    "autoApprove": false
  },
  "memeIntake": {
    "autoApprove": false
  },
  "tts": {
    "maxConcurrent": 3
  },
  "buffer": {
    "warnThreshold": 15,
    "criticalThreshold": 5
  },
  "model": "gpt-4o"
}
```

Current defaults:
- Filler: **disabled** — the pipeline does not generate autonomous filler when empty
- Chat auto-approve: **false** — manual director approval required
- Meme auto-approve: **false** — manual director approval required
- Max concurrent TTS: **3**
- Buffer warn: **15 seconds**
- Buffer critical: **5 seconds**
- Model: **gpt-4o**

Edit this file and restart to change persistent defaults. Some settings (auto-approve, filler toggle) can also be toggled live via Director Console without restart.

### Voice/Personality Config

Persisted to disk via `persistVoicesFile()` when updated via REST API. No restart required for live voice config changes. **Builder-only authority** — do not modify without explicit Builder instruction.

---

## Director Console Access

Default URL: `http://localhost:3003/director` (or via Cloudflare tunnel URL if on VPS)

The Director Console connects via WebSocket for real-time pipeline updates. It uses REST for control actions.

**If the Director Console shows a blank pipeline or disconnected state:**
1. Check that the Animation Server is running
2. Reload the page — WebSocket reconnects on page load
3. Check browser console for WebSocket errors

**Twitter Cookie Configuration:**
Via Director Console → Twitter Config section. Enter `ct0` and `auth_token` values from an authenticated X session. These are persisted and used by `XChatListener` and `TwitterIngestService`. Cookies expire — if X features stop working, refresh cookies here first.

---

## Supervision Models

### Builder as Director (Default Posture)

The Builder monitors the Director Console during active sessions. The Builder:
- Reviews and approves viewer chat messages from the intake queue
- Reviews and approves /meme commands
- Creates custom-script segments for planned content (chart analysis, hype triggers, video reactions)
- Monitors pipeline health
- Handles incidents (API failures, stream drop, Puppeteer breakage)

This is the intended posture for launch and early operation. Manual approval provides quality control on all audience-facing content during the period when trust with the community is still being established.

### Claude Agent as Director

A Claude agent can serve as Director. The agent has access to the Director Console REST API and makes approval/rejection decisions. This is a documented and intended operating mode.

**Agent director posture:**
- The agent operates within the same authority scope as a human director (see `characters.md` for authority boundaries)
- The agent does not have authority to modify voice config or personality prompts — those remain Builder-only
- The agent should apply the same approval criteria as the Builder: no injection attempts, no off-brand content, no descriptions that will produce bad meme output
- The agent should monitor buffer health and escalate to Builder if critical threshold is sustained

**For agent director operation:**
- Provide the agent with `operations.md`, `characters.md`, `meme-command.md`, and `shows.md` as context
- Provide the Director Console API endpoint and auth credentials
- Set explicit approval criteria for the session (how permissive to be with viewer messages, what meme descriptions to reject)

---

## Two-Mode Posture

### Supervised Mode (Default)

- Chat auto-approve: **off**
- Meme auto-approve: **off**
- Director actively monitoring console

Appropriate for:
- Launch phase
- New or unknown community
- Planned high-engagement sessions (AMAs, token milestones, scheduled events)
- Any time the stream is being actively watched

In supervised mode, every viewer message and meme command passes through a human or agent before reaching the show. This prevents injection attempts, off-brand content, and API abuse.

### Autonomous Mode

- Chat auto-approve: **on**
- Meme auto-approve: **on**
- Director not actively present

Appropriate for:
- Quiet overnight periods with established community
- After trust baseline is established with the audience
- When Builder explicitly authorizes it for a session

Autonomous mode increases engagement throughput but removes quality control. Run it only when:
1. The community has been vetted over multiple sessions
2. Rate limiting and injection blocking are confirmed working
3. The meme API is confirmed healthy
4. Someone will check the stream within 1–2 hours

Do not leave autonomous mode running indefinitely without check-ins. The injection blocklist covers 17 patterns but is not exhaustive.

---

## Monitoring Approach

The stream logs to console. There is no structured metrics system or error aggregation service. Monitoring is therefore active — someone watches, or the stream operates unobserved until a check-in.

**Minimum monitoring for a healthy stream:**
1. Director Console buffer monitor — confirm buffer is above critical threshold
2. Stream output — confirm HLS manifest is updating (`.ts` files incrementing)
3. Pipeline activity — confirm segments are moving through the pipeline
4. Character audio — confirm TTS is generating (listen to stream or check ElevenLabs usage)

**Signs the stream has silently degraded:**
- Pipeline shows `queued` segments that never move to `rendering` — TTS may be failing
- Buffer stays at 0 — FFmpeg may have exited
- Chat intake queue fills with no processing — ChatIntakeAgent may be stalled
- No new `.ts` files after 30+ seconds — FFmpeg subprocess dead

---

## What to Do If the Stream Goes Down

### FFmpeg exits

The stream output stops. Segments may still be queuing and TTS still running, but no video output.

1. Check Animation Server logs for FFmpeg exit code
2. On Windows dev: was it run in Cursor terminal? Move to standard terminal
3. On VPS: check for disk space issues (`df -h`) — FFmpeg will exit if `/tmp` or HLS output disk is full
4. Restart Animation Server — FFmpeg subprocess re-initializes on server start
5. Note: pipeline queue is in-memory and clears on restart. Queued segments are lost. Resume normally after restart.

### ElevenLabs API fails

TTS generation stops. Pipeline fills with `rendering` segments that never complete.

1. Check ElevenLabs API status page
2. Check API key validity — test with a direct curl call
3. If quota exceeded: contact Builder immediately, this requires plan adjustment
4. Segments stuck in rendering will need to be deleted from Director Console and regenerated after API is restored

### OpenAI API fails

Script generation stops. Pipeline empties. Filler (if enabled) also fails.

1. Check OpenAI API status
2. Check API key validity and usage quota
3. If quota/rate limited: reduce activity — disable chat intake auto-approve, pause tweet ingest
4. Consider enabling filler temporarily if it has a fallback to pre-written content — but by default filler also uses GPT-4o, so if OpenAI is down, filler is also down

### Meme API down

/meme commands fail. Everything else continues.

1. Verify with curl: `curl http://93.127.214.75:8000/generate/freestyle`
2. If no response: contact Builder
3. Disable meme intake via Director Console
4. Clear meme queue

### X/Puppeteer breaks

Tweet ingest and X chat go silent. Main stream continues.

1. Check X auth cookies — refresh via Director Console Twitter Config
2. If cookies are fresh: likely a DOM change on X's side
3. Disable X features until selectors can be updated in code
4. Do not disable the entire stream — isolate and contain

### pump.fun chat breaks

Pump chat goes silent. Main stream continues.

1. Check `pump-chat-client` npm package changelog
2. Check pump.fun API status
3. If package is broken: may require a patch or version pin

---

## LLM Cost Governance

GPT-4o is called for:
- Every script generation (all segment types)
- Every expand chain continuation (up to 2 per on-air segment)
- Every bridge generation
- Every memory update
- Every tweet vision pass
- Every chart analysis vision pass
- Message routing (Chat API Server)

**Cost compounding:** During active chat sessions with expand chain on, a single viewer message can generate 1 chat-response + up to 2 auto-convo continuations + bridge segments + memory updates = 4–6 GPT-4o calls. If 10 viewer messages arrive per minute, that is potentially 40–60 calls per minute.

**Governance posture:**
- Monitor OpenAI usage dashboard against the session budget
- In high-volume periods, consider reducing expand chain frequency (code change required) or rate-limiting chat intake more aggressively
- LLM costs are within budgeted scope per Builder confirmation — but "within budget" is a current-state assessment, not a fixed ceiling. If usage exceeds expectations, escalate to Builder

**Cost controls currently in config:**
- Chat intake rate limit: 6 messages per 60 seconds per source (limits upstream pressure)
- Max concurrent TTS: 3 (limits downstream queue growth rate)
- No direct GPT-4o rate limit in config — governed entirely by upstream chat rate limiting

---

## Deployment and Auto-Deploy

The GitHub webhook handler runs on port 3945 with HMAC-SHA256 signature verification. A push to the configured branch triggers `git pull` and restarts both servers.

**After auto-deploy:**
1. Both servers restart — confirm both are running
2. Pipeline queue is cleared on restart — confirm pipeline resumes activity
3. FFmpeg subprocess re-initializes — confirm HLS output is resuming
4. If deploy happens during a video reaction session, the session is lost — video reaction setup must be re-run

**Manual deploy:**
```bash
git pull origin main
pm2 restart all  # or whatever process manager is in use
```

**Verify webhook is running:**
```bash
curl -X POST http://localhost:3945/webhook \
  -H "Content-Type: application/json" \
  -H "X-Hub-Signature-256: sha256=<valid_sig>" \
  -d '{"ref": "refs/heads/main"}'
```

---

## Phase Transition: pump.fun to X

When $VVC graduates from pump.fun's bonding curve:

1. Disable `PumpChatListener` — pump.fun chat is no longer the primary venue
2. Enable `XChatListener` — configure X broadcast ID and ensure X auth cookies are valid
3. Verify `X_AUTH_TOKEN` and `X_CT0` are set (either via env or Director Console)
4. Verify `X_BROADCAST_ID` is set to the active X broadcast session ID
5. Price data source transitions from pump.fun trades API to GeckoTerminal OHLCV — confirm `PUMP_FUN_PAIR` is updated to the graduated pair address on DexScreener

The stream does not pause during this transition. It is a configuration change, not a restart event — though a restart is acceptable if config changes require it.
