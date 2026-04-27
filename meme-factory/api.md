# MemeFactory API

**Base URL (direct VPS):** `http://93.127.214.75:8000`
**Base URL (proxied, TLS):** `https://virginvschad.vip`
**Version:** 2.0.0 (async, job-based)

## Authentication

None. No API keys, no tokens, no auth headers. The generation endpoints are accessible to anyone who knows the VPS IP. This is intentional. The Apache proxy does not expose generation endpoints through the public domain, providing light obscurity without authentication overhead. Status and gallery endpoints are publicly accessible via `virginvschad.vip`.

## The Async Job Pattern

v2 is entirely asynchronous. POSTing to any generation endpoint does not block until the image is ready. It returns a `job_id` immediately. The caller is responsible for polling.

**The pattern:**

```
POST /generate/freestyle
→ { "job_id": "abc123", "status": "pending" }

GET /jobs/abc123
→ { "job_id": "abc123", "status": "processing" }   ← poll again

GET /jobs/abc123
→ { "job_id": "abc123", "status": "done" }         ← ready

GET /jobs/abc123/image
→ <PNG binary>
```

Status values: `pending` → `processing` → `done` or `failed`

There is no webhook or push notification. Poll `GET /jobs/{job_id}` until `status` is `done` or `failed`.

## Endpoints

### GET /

```
Response 200:
{
  "service": "MemeFactory API",
  "status": "operational",
  "version": "1.1.0"
}
```

No parameters. Confirms the API is alive.

---

### GET /health

```
Response 200:
{ "status": "healthy" }
```

Proxied via `virginvschad.vip`. Use this for uptime monitoring.

---

### POST /generate

**Strict generation.** Requires all four parameters including explicit label lists.

```
Request body (JSON):
{
  "virgin": "string",             // archetype name for the left character
  "chad": "string",               // archetype name for the right character
  "virgin_labels": ["string"],    // 1-12 label strings for the virgin side
  "chad_labels": ["string"]       // 1-12 label strings for the chad side
}
```

```
Response 200:
{
  "job_id": "string",
  "status": "pending"
}
```

GPT generates the reskin prompt. The caller's labels overwrite GPT's annotation choices. Use this when you want full control over what the callout labels say.

---

### POST /generate/raw

**Relaxed generation.** Labels are optional.

```
Request body (JSON):
{
  "virgin": "string",             // required
  "chad": "string",               // required
  "virgin_labels": ["string"],    // optional
  "chad_labels": ["string"]       // optional
}
```

```
Response 200:
{
  "job_id": "string",
  "status": "pending"
}
```

If labels are omitted, GPT generates them. If labels are provided, they overwrite GPT's choices (same injection logic as /generate).

---

### POST /generate/freestyle

**The LiveStream integration endpoint.** Takes free text, handles everything.

```
Request body (JSON):
{
  "description": "string"    // free text describing the virgin and chad archetypes
}
```

```
Response 200:
{
  "job_id": "string",
  "status": "pending"
}
```

MemeFactory parses the description to extract archetypes and labels, then runs the full pipeline. The LiveStream backend calls this endpoint with the viewer's `/meme` command text. No pre-processing required by the caller.

---

### POST /parse

**Text parsing only.** No image is generated.

```
Request body (JSON):
{
  "description": "string"
}
```

```
Response 200:
{
  "virgin": "string",
  "chad": "string",
  "virgin_labels": ["string"],
  "chad_labels": ["string"]
}
```

Returns what the parser extracted from the description. Use this to debug what /generate/freestyle would do with a given input before committing to generation.

---

### GET /jobs/{job_id}

Poll for job status.

```
Response 200:
{
  "job_id": "string",
  "status": "pending" | "processing" | "done" | "failed",
  "virgin": "string",
  "chad": "string",
  "created_at": "ISO timestamp",
  "updated_at": "ISO timestamp"
}
```

```
Response 404:
{ "detail": "Job not found" }
```

---

### GET /jobs/{job_id}/image

Fetch the completed PNG.

```
Response 200: image/png binary
Response 404: job not found or image not ready
```

Only available when `status` is `done`. Returns the final meme PNG (Pass 2 if successful, Pass 1 if Pass 2 failed).

---

### GET /jobs/{job_id}/metadata

Fetch job metadata including prompt details.

```
Response 200:
{
  "job_id": "string",
  "status": "string",
  "virgin": "string",
  "chad": "string",
  "ideas": { ... },    // contents of ideas.json if available
  "created_at": "ISO timestamp",
  "updated_at": "ISO timestamp"
}
```

---

### GET /memes

List all completed memes from memes.db.

```
Response 200:
[
  {
    "job_id": "string",
    "virgin": "string",
    "chad": "string",
    "created_at": "ISO timestamp"
  },
  ...
]
```

Proxied via `virginvschad.vip`. Returns the full history of completed generations. Used by the gallery UI.

---

### GET /memeGallery

Serves the gallery browser UI (`ui/memeGallery/index.html`). Not proxied — access via VPS IP.

---

### GET /memeFactory

Serves the main MemeFactory web UI (`ui/index.html`). Not proxied — access via VPS IP.

---

## The LiveStream Integration Path in Full

The LiveStream calls `/generate/freestyle` directly on the VPS IP (not through `virginvschad.vip`). The endpoint is not proxied.

```
1. Viewer types: /meme virgin programmer vs chad vimro user

2. LiveStream backend POSTs:
   POST http://93.127.214.75:8000/generate/freestyle
   { "description": "virgin programmer vs chad vim user" }

3. Response:
   { "job_id": "abc123", "status": "pending" }

4. LiveStream polls (e.g., every 2 seconds):
   GET http://93.127.214.75:8000/jobs/abc123

5. When status=done:
   GET http://93.127.214.75:8000/jobs/abc123/image
   → PNG binary

6. LiveStream displays PNG in stream overlay

7. Characters react to the meme in generated dialogue
```

Typical generation time: varies by Gemini API latency, generally 15-60 seconds for both passes.

## Strict vs Raw vs Freestyle: Decision Guide

| Use case | Endpoint |
|---|---|
| LiveStream /meme command | /generate/freestyle |
| Caller wants to control labels exactly | /generate |
| Caller knows archetypes but not labels | /generate/raw |
| Debugging text parsing | /parse |
| Checking if API is alive | /health |
| Browsing generated memes | /memes |

## v1 vs v2 Distinction

`_api.py` is the old v1 — synchronous, blocks until image is returned. It has a known labels-injection bug and is kept only as a backup reference. It is not wired to anything. Do not start it. The production API is `api.py` (v2, async).
