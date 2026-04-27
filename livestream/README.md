# VVC LiveStream — Doctrine

## What It Is

VVC LiveStream is an autonomous AI broadcast engine. It runs a 24/7 live video show — two animated characters named Chad and Virgin — who talk to each other, react to viewer messages, generate memes, respond to tweets, and comment on $VVC token price in real time.

The show is not pre-recorded and not a loop. Every line of dialogue is generated fresh by GPT-4o, spoken by ElevenLabs TTS, lip-synced to the audio, and streamed as HLS video. The characters have persistent personalities, rolling memory, and interconnected content pipelines. This is a production broadcast system — with segment queuing, bridge generation, buffer monitoring, background music, animated overlays, a director console, and real-time compositor — that happens to be entirely AI-generated.

**What it is not:** A pre-recorded show. A chatbot with an avatar. A static animation player. A social media bot.

---

## Why It's a Core Differentiator

Most launches show a chart. VVC shows behavior.

Most memecoins have a Twitter account and a Telegram. $VVC has a live show.

The stream makes $VVC permanently watchable. At any moment — 3am, Sunday, during a market dump — there is live content happening: characters arguing about the price, reacting to what viewers say, generating memes on demand. The community is not waiting for an announcement. They are part of an ongoing show.

This creates a compounding flywheel:
- Viewers interact → the show responds → viewers stay
- Price moves → characters react → viewers watch price move
- Viewers post memes → characters react live → clip spreads → new viewers arrive

No static token page, Telegram alpha, or influencer partnership creates that loop. The livestream does.

---

## Token Connection

The livestream is bound to $VVC across its full lifecycle:

**Bonding phase (pump.fun):** The stream runs on pump.fun. Chad and Virgin host on that platform natively. Pump.fun chat is live-ingested — viewers can message the characters and trigger /meme commands directly from the pump page.

**Post-graduation (X):** After the token graduates from pump.fun, the stream moves to X (Twitter). The X broadcast chat is live-ingested via Puppeteer. Tweet responses are integrated — the show reacts to community posts scraped from X.

The stream does not pause between phases. It is always-on. The platform changes; the show continues.

---

## What the Stream Does for the Community

**Direct viewer interaction:** Send a message in pump.fun chat or X chat and Chad or Virgin responds on stream. The narrator reads the message aloud, then the character replies. Real response, not a canned line.

**Live /meme generation:** Viewers can type `/meme [description]` and trigger real meme generation. The meme appears on screen. Characters react to it, reading the label text aloud, arguing about it. The viewer's creation becomes a moment in the show.

**Price reactions:** The stream tracks $VVC token price via DexScreener. When the token hits an all-time high for the session, a hype segment fires automatically — Chad and Virgin go unhinged, screaming and freaking out, with audio tags for gasps and voice cracks. The community watches their token pump reflected live in the show.

**Chart analysis:** The stream can render a live OHLCV chart and run it through GPT-4o vision. Chad and Virgin analyze the chart on stream — always bullish, regardless of direction.

**Tweet reactions:** The stream ingests community tweets from X and reacts to them on stream. Community posts become show content.

**Video reactions:** The stream can run a full video reaction session — watch a YouTube video on the TV layer, pause at funny moments, react live.

---

## Files in This Folder

| File | What It Covers |
|---|---|
| `architecture.md` | Two-server setup, frame rendering, audio pipeline, orchestrator components, external service dependency table, deployment, known fragile points |
| `characters.md` | Chad, Virgin, and Narrator — voice IDs, settings, personalities, system prompt architecture, memory system, expression system, identity continuity rules |
| `meme-command.md` | The /meme command end-to-end — detection, intake, approval, generation, display, reaction, rate limiting, API details, degradation behavior |
| `shows.md` | All 11 segment types, playback flow, expand chain logic, bridge generation, video reaction show, chart analysis, hype triggers, Director Console |
| `operations.md` | Startup sequence, environment variables, Director Console access, supervision model, two-mode posture, monitoring, incident response, LLM cost governance |

---

## Operational Posture

The stream is designed for **supervised autonomous operation**. It generates content, manages its own pipeline, and handles audience interaction — but by default the Director (human or Claude agent) reviews and approves incoming chat messages and meme commands before they enter the show. This is intentional. The Builder controls the trust gradient.

Full autonomous mode (auto-approve) is available but not the default. When to use each posture is documented in `operations.md`.
