# MemeFactory Architecture

## VPS Deployment

**Host:** 93.127.214.75 (VVC VPS, Ubuntu)
**Service:** FastAPI + uvicorn, port 8000, bound to `0.0.0.0`
**Proxy:** Apache2 reverse proxy on `virginvschad.vip` handles TLS termination
**SSL:** Let's Encrypt certificates at `/etc/letsencrypt/live/virginvschad.vip/`
**Process manager:** pm2 — but MemeFactory has NO pm2 entry. It was started manually and is currently DOWN.

## Two-Server Setup

### Port 8000 — The API (api.py)

FastAPI + uvicorn. This is the production service. Handles all generation, job tracking, and serving.

- Bound to `0.0.0.0:8000` — directly internet-accessible by VPS IP
- Apache proxies a subset of endpoints through `virginvschad.vip` (TLS)
- The rest are intentionally exposed only via direct VPS IP

### Port 8001 — The UI (ui_server.py)

Python stdlib HTTP server. Serves the `ui/` directory (the web frontend). Started manually, not in pm2, not in any startup config. Treats `ui/` as its document root.

## Apache Proxy Configuration

Apache on `virginvschad.vip` proxies these endpoints:

| Endpoint | Proxied | Notes |
|---|---|---|
| `/jobs` | Yes | Job status polling, safe to expose publicly |
| `/health` | Yes | Health check, public |
| `/memes` | Yes | Gallery data, public |
| `/generate` | No | Generation endpoints require direct VPS IP only |
| `/generate/raw` | No | Same |
| `/generate/freestyle` | No | Same — LiveStream hits VPS IP directly |
| `/parse` | No | Same |
| `/memeGallery` | No | UI served direct from port 8001 |
| `/memeFactory` | No | UI served direct from port 8001 |

**Why generation is not proxied:** Intentional. Generation endpoints are for known callers (LiveStream backend, Telegram bot) that connect directly. Not proxied = not discoverable via the public domain. Still accessible to anyone who knows the VPS IP, but not in the public DNS-routed surface area.

## Two-Pass Generation Pipeline

This is the core of MemeFactory. A POST to any `/generate` variant triggers this sequence.

```
Caller → POST /generate/freestyle (or /generate or /generate/raw)
            ↓
api.py creates job record in memes.db (status=pending)
            ↓
api.py spawns subprocess: generate_idea.py (via stdin JSON)
            ↓
  generate_idea.py calls OpenAI gpt-5.2 (twice):
    - Call 1: generate reskin_prompt (what to change about the characters' appearance)
    - Call 2: generate annotation_prompt (what labels to add, where)
  Writes jobs/<job_id>/ideas.json
            ↓
[Optional] Label injection: if caller provided labels, they overwrite GPT's choices in ideas.json
            ↓
api.py spawns subprocess: run_batch.py
            ↓
  PASS 1: run_batch.py calls Gemini gemini-3.1-flash-image-preview
    Input: reskin_prompt + base.png
    Output: PNG at jobs/<job_id>/out/<id>.png (reskinned characters, no labels)
            ↓
  PASS 2: run_batch.py calls Gemini gemini-3.1-flash-image-preview
    Input: annotation_prompt + PASS 1 image
    Output: overwrites PNG (adds callout labels with leader lines)
    Retries: 3 attempts, 2s delay between
    Failure: if PASS 2 fails all retries, PASS 1 image is kept (degraded output)
            ↓
api.py updates memes.db (status=done, path to PNG)
            ↓
Caller polls GET /jobs/{job_id} → status=done
Caller fetches GET /jobs/{job_id}/image → PNG
```

## External Services

| Service | Used For | Model |
|---|---|---|
| OpenAI | Prompt generation in generate_idea.py | gpt-5.2 |
| Google Gemini | Image generation in run_batch.py (both passes) | gemini-3.1-flash-image-preview |

Both models are cutting-edge/preview releases. Monitor for deprecation notices. Model strings are hardcoded in `generate_idea.py` and `run_batch.py`.

## SQLite Job Tracking

**Database:** `memes.db` at the MemeFactory root
**Current state:** 36 rows total — 30 done, 6 failed
**Tracked fields:** job_id, status (pending/processing/done/failed), virgin archetype, chad archetype, timestamps, path to output PNG

The database is the authoritative record of completed memes. The `/memes` endpoint reads from it. On API restart, any jobs with status `processing` at crash time are permanently orphaned — they will never transition to done or failed.

## Job Directory Structure

```
jobs/
  <job_id>/
    ideas.json          ← reskin_prompt + annotation_prompt from GPT
    out/
      <id>.png          ← final meme image
  <job_id>/
    ...
  pngs.zip              ← 65MB manual archive created Jan 13, one-time
```

**Current state:** 259 job directories, 182MB total. No cleanup policy. Growing forever.

## File Map (VPS Production)

| File | Size | Notes |
|---|---|---|
| api.py | 16K | FastAPI v2.0.0, async, job-based. Production API. |
| _api.py | 5.2K | Old sync v1, backup only. Has a labels-injection bug. NOT wired to anything. |
| generate_idea.py | 11K | OpenAI prompt generation |
| run_batch.py | 12K | Gemini image generation, both passes |
| telegram_bot.py | 8.2K | Async Telegram bot |
| ui_server.py | 630B | Stdlib HTTP server for ui/ |
| ui/index.html | 15K | Main web UI |
| ui/memeGallery/index.html | 33K | Gallery browser |
| base.png | 427K | Virgin vs Chad base template |
| context.json | 8.6K | Prompt engineering constraints |
| memes.db | 12K | SQLite job/meme record |

The VPS production files are more advanced than any local copy. Always treat VPS as authoritative.

## Known Fragile Points

1. **No pm2 entry** — API must be manually started. If the VPS reboots, MemeFactory does not come back up. Fix in [operations.md](operations.md).

2. **In-memory job state lost on restart** — Jobs in `processing` state at crash time are stuck forever in memes.db. No recovery logic.

3. **No jobs/ cleanup** — 182MB and growing. No TTL, no cron, no archiving policy beyond the one manual ZIP.

4. **Log scatter** — run_batch.py logs go to `/home/MemeFactory/*.log` (root dir) instead of a `logz/` subdirectory. Dozens of loose log files accumulate.

5. **Direct port exposure** — uvicorn on `0.0.0.0:8000` is internet-scannable. No auth on generation endpoints. This is intentional but must be monitored.

6. **ui_server.py not in startup** — port 8001 UI dies on reboot and requires manual restart.

7. **Preview model strings** — gpt-5.2 and gemini-3.1-flash-image-preview are cutting-edge/preview names. If either is deprecated, the pipeline breaks silently or with an API error.
