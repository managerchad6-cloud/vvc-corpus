# Meme Factory

The Meme Factory is MemeFactory: a Python FastAPI service running on the VVC VPS that generates Virgin vs Chad meme images on demand. It is the backend engine for the `/meme` command on the LiveStream.

## What It Is

A two-pass AI pipeline that takes a text description of two archetypes and produces a finished Virgin vs Chad meme image — reskinned characters with callout labels — indistinguishable from organic memes made by hand. The service is live at `93.127.214.75:8000`, proxied behind Apache on `virginvschad.vip`.

## Why It Matters

The `/meme` command is one of the highest-engagement mechanics on the LiveStream. Viewers type `/meme [virgin description] vs [chad description]`, the LiveStream calls MemeFactory, and within seconds a generated meme appears in the stream overlay. The characters then react to it in a generated script. This loop — viewer input, live image generation, character reaction — is a core differentiator. No other livestream does this.

MemeFactory is also a standalone content engine. The Telegram bot gives a second interface for meme generation outside the stream. The gallery at `/memeGallery` accumulates every generated meme as a browsable archive. Every `/meme` command produces an artifact that can be clipped, shared, and cited.

## How It Connects to the LiveStream

```
Viewer types /meme command
        ↓
LiveStream backend calls POST /generate/freestyle
        ↓
MemeFactory parses description → runs pipeline → returns job_id
        ↓
LiveStream polls GET /jobs/{job_id} until status="done"
        ↓
LiveStream fetches GET /jobs/{job_id}/image (PNG)
        ↓
PNG appears in stream overlay
        ↓
Characters react to the meme in generated dialogue
```

The LiveStream is the primary production caller. The `/generate/freestyle` endpoint is the integration point — it accepts free text and handles the full parsing and generation autonomously.

## The Two Interfaces

**REST API** — The canonical interface. The LiveStream uses it. Direct access is by VPS IP for generation endpoints; proxied access through `virginvschad.vip` for status/gallery endpoints. Full async: POST to generate, poll for status, fetch PNG when done.

**Telegram Bot** — `telegram_bot.py`. Multi-user, async, job-isolated. Each user gets their own job directory. Two real users have used it historically. Runs independently of the LiveStream. Full feature parity: submit, poll, receive image.

**Web UI** — `ui/index.html` served by `ui_server.py` on port 8001. Manual generation interface. Not in pm2 — started by hand. Includes the meme gallery at `/memeGallery`.

## Navigation

| File | Contents |
|---|---|
| [architecture.md](architecture.md) | VPS setup, Apache proxy, two-pass pipeline, external services, job structure, fragile points |
| [generation.md](generation.md) | Meme format, Pass 1 + Pass 2 in detail, labels, context.json, content policy, base.png |
| [api.md](api.md) | All endpoints, request/response formats, async job pattern, LiveStream integration path |
| [interfaces.md](interfaces.md) | REST API, Web UI, Telegram bot — who uses each and how to access |
| [operations.md](operations.md) | How to run everything, current issues, monitoring, restart procedure, incident response |

## Current Status

The API was manually started and is currently NOT RUNNING. It has no pm2 entry. See [operations.md](operations.md) for the exact fix command.
