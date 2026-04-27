# MemeFactory Interfaces

MemeFactory has three interfaces: the REST API, the Web UI, and the Telegram bot. They all run the same generation pipeline. They serve different users and contexts.

---

## 1. REST API

**What it is:** The FastAPI service running on port 8000. This is the canonical interface and the one everything else is built on top of.

**Who uses it:** The LiveStream backend (primary production caller), any direct API integrations, n8n automation workflows.

**Access:**
- Generation endpoints: `http://93.127.214.75:8000` (direct VPS IP, not proxied)
- Status/gallery endpoints: `https://virginvschad.vip` (Apache proxied, TLS)

**How to use:** See [api.md](api.md) for full endpoint reference. The core pattern is always: POST to a generation endpoint → get job_id → poll `/jobs/{job_id}` → fetch `/jobs/{job_id}/image`.

**When to use it:**
- LiveStream /meme command integration — call `/generate/freestyle`
- Batch generation — loop POST calls, collect job_ids, poll in parallel
- Debugging — call `/parse` to inspect what freestyle extraction would produce
- Checking service health — call `/health`

**n8n:** n8n is running on the VPS (ubuntu user) and is available for workflow automation against the API. Useful for scheduled batch generation, meme archiving, posting completed memes to social platforms, etc.

---

## 2. Public Website UI (Credit-Gated)

**What it is:** The user-facing Meme Factory accessible from the VVC website. Distinct from the internal Web UI below. This is what the public sees and uses.

**Interface layout:**
- **Context field** (top center) — free-text input for the topic/subject. Maps to the freestyle generation path.
- **Left panel** — Virgin character with label slot fields around it
- **Right panel** — Chad character with label slot fields around it
- **CREDITS counter** — displays remaining generation credits (e.g., "CREDITS: 3")
- **"CREATE YOUR OWN" button** — primary CTA, triggers generation
- **"Add more" link** — expands additional label/input fields

**Credit system:** Users have a credit balance that decrements on each generation. Credit allocation and top-up mechanics are gated — tied to holder status or purchase. This is the holder-gating mechanic for the public Factory.

**Current status:** Listed as live (private/beta) at launch. Not yet open to the public without credits.

---

## 3. Internal Web UI

**What it is:** A browser-based generation and gallery interface. Two HTML pages served by `ui_server.py` on port 8001.

**Files:**
- `ui/index.html` (15K) — main generation UI. Submit virgin/chad archetypes and labels, trigger generation, poll for result, view the image.
- `ui/memeGallery/index.html` (33K) — gallery browser. Browse all memes from memes.db. View images, search by archetype.

**Access:** `http://93.127.214.75:8001` — direct VPS IP only. Not proxied, no TLS.

**Who uses it:** Anyone with VPS access who wants to generate memes manually without writing API calls. Useful for testing the pipeline, browsing historical output, or generating memes for use outside the LiveStream context.

**Current state:** `ui_server.py` is NOT in pm2 and not in any startup config. If the VPS reboots, port 8001 goes dark. It must be restarted manually:

```bash
cd /home/MemeFactory
python3 ui_server.py &
```

Or add to pm2:

```bash
pm2 start "python3 ui_server.py" --name memefactory-ui
pm2 save
```

**Limitation:** The Web UI depends on the API (port 8000) being up. If the API is down, the UI can load but generation will fail.

---

## 4. Telegram Bot

**What it is:** `telegram_bot.py` — a multi-user, async Telegram bot that provides full meme generation through Telegram's messaging interface.

**File:** `telegram_bot.py` (8.2K, Jan 6 on VPS)

**Who uses it:** Two real users have used it historically (evidenced by job directory naming patterns). This is a real production feature, not a diagnostic or test tool.

**How it works:**
- Each Telegram user gets isolated job directories — one user's jobs do not interfere with another's
- User sends a command with their meme description
- Bot submits the generation job, returns the job_id
- Bot notifies the user on completion (async — user does not have to poll manually)
- Bot sends the completed PNG directly in the Telegram chat

**Job isolation:** The isolation is per-user. This matters because generation takes 15-60 seconds and multiple users may be generating simultaneously. Each user sees only their own jobs.

**How to access it:** Via the Telegram app. The bot token is in the VPS environment (not documented here). Connect via the bot's Telegram username.

**Operational status:** `telegram_bot.py` is a separate process from the API. It calls the API internally or runs the pipeline directly — check the file on VPS to confirm the current wiring. It is not in pm2's current configuration (same problem as the API — manually started).

---

## Interface Comparison

| Dimension | REST API | Public Website UI | Internal Web UI | Telegram Bot |
|---|---|---|---|---|
| Primary user | LiveStream backend | Public holders | Manual operators | End users via Telegram |
| Access path | Direct VPS IP / virginvschad.vip | virginvschad.vip/factory | Direct VPS IP port 8001 | Telegram app |
| Generation trigger | POST /generate/freestyle | Credit-gated form submission | Form submission in browser | Telegram command |
| Credit system | No | Yes — "CREDITS: N" counter | No | No |
| Polling | Caller's responsibility | UI handles it | UI handles it | Bot handles it, notifies user |
| TLS | Yes (proxied endpoints) | Yes | No | Yes (Telegram handles it) |
| Authentication | None | Credit balance / holder gate | None | Telegram account |
| History | /memes endpoint | — | memeGallery UI | Job directories |

---

## Which Interface to Use

**You're integrating a system that calls MemeFactory programmatically:** Use the REST API. Call `/generate/freestyle` with the description. Poll for status. Fetch the PNG. See [api.md](api.md).

**You want to manually generate a meme and see it in a browser:** Use the Web UI at `http://93.127.214.75:8001`. Make sure both the API (port 8000) and ui_server.py (port 8001) are running.

**You want to generate memes from Telegram and receive them in a chat:** Use the Telegram bot. Get the bot username from the VPS configuration.

**You want to automate batch generation or pipeline MemeFactory into another workflow:** Use the REST API with n8n or a custom script. The async job pattern is designed for parallel batch work.
