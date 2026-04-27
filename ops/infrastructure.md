# Technical Infrastructure

## Website

- **URL:** virginvschad.vip
- **Status:** Live
- **Hosting:** VPS (self-managed)
- **Notes:** Considered production-ready and high-quality by the Builder. Primary web presence for the project.

## Meme Factory

- **Status:** Live — demo available, private access only (not public yet)
- **Architecture:** LLM workflow powered by OpenAI (language) + Gemini (image generation)
- **Access:** Controlled — not open to the public at this stage. Will be a community-facing tool post-launch.

## Livestream System

- **Status:** Built and tested
- **Output:** Multi-platform simultaneous stream — outputs to all major platforms in one broadcast
- **Platform targets:** All (X, YouTube, TikTok, Twitch — exact confirmed list TBD)

## Tweet / Content Scheduling

- **Tool:** Custom-built by the Builder
- **Workflow:** Custom tool handles creation and preview. Posting is manual — the Builder reviews and pushes each piece.
- **No third-party scheduler** (Buffer, Hypefury, etc.) — full in-house control.

## Social Handles

| Platform | Handle | Status |
|----------|--------|--------|
| X (Twitter) | @virginvschad_sol | Active |
| Telegram | @virginvschad_sol | Active |
| TikTok | — | Not yet acquired |
| YouTube | — | Not yet acquired |
| Discord | — | Not yet set up |

⚠️ **Action needed:** Secure matching handles on TikTok and YouTube before launch. Discord setup needed before community scales past Telegram capacity.

## Asset Storage & Publishing

- **Current state:** All video and meme assets stored locally on the Builder's machine.
- **Publishing workflow:** Builder manually publishes assets alongside planned tweets — coordinated content drops, not reactive.
- **Risk:** Single point of failure — no cloud backup or shared team access to the asset bank.

⚠️ **Recommended:** Mirror the asset library to a cloud store (even a private S3 bucket or Google Drive) before launch. One hardware failure pre-launch would be catastrophic.

## Open Decisions

| Decision | Status |
|----------|--------|
| TikTok / YouTube handle acquisition | Not done |
| Discord setup | Not started |
| Asset library backup / cloud storage | Not set up |
| Livestream confirmed platform list | Partial |
