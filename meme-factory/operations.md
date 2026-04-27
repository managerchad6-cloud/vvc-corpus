# MemeFactory Operations

## Starting the API

The API has no pm2 entry. It was manually started and is currently NOT RUNNING. A VPS reboot or a manual kill leaves MemeFactory dark until someone restarts it.

**Fix — register with pm2 and start:**

```bash
cd /home/MemeFactory
pm2 start "uvicorn api:app --host 0.0.0.0 --port 8000" --name memefactory
pm2 save
pm2 startup
```

Run the command that `pm2 startup` outputs (it will be a `sudo env PATH=...` command). This registers pm2 to start on boot, which means MemeFactory comes back automatically after a reboot.

**Verify it's running:**

```bash
pm2 status
curl http://localhost:8000/health
```

Expected: `{"status": "healthy"}`

## Starting the UI Server

`ui_server.py` is not in pm2 and not in any startup config. To run it:

```bash
cd /home/MemeFactory
python3 ui_server.py &
```

To add to pm2:

```bash
pm2 start "python3 ui_server.py" --name memefactory-ui
pm2 save
```

The UI server serves `ui/` on port 8001. It has no dependencies on the API at startup, but generation via the UI requires the API to be up.

## Checking Current Status

```bash
pm2 status                          # see all pm2-managed processes
curl http://localhost:8000/health   # API health check
curl http://localhost:8001/         # UI server check
ss -tlnp | grep -E '8000|8001'     # confirm ports are bound
```

## Restarting the API

```bash
pm2 restart memefactory
```

Or if not in pm2 yet:

```bash
pm2 start "uvicorn api:app --host 0.0.0.0 --port 8000" --name memefactory
```

## Viewing Logs

**pm2 logs (after pm2 registration):**

```bash
pm2 logs memefactory
pm2 logs memefactory --lines 100
```

**run_batch.py log scatter** — logs currently go to `/home/MemeFactory/*.log` (root of MemeFactory dir) rather than a `logz/` subdirectory. Check:

```bash
ls /home/MemeFactory/*.log
tail -f /home/MemeFactory/run_batch_*.log
```

This is a known issue. Until fixed, loose log files will accumulate in the MemeFactory root.

## Known Operational Issues

### 1. API Not Running (Critical)

**Problem:** No pm2 entry. API was manually started. Currently down.
**Impact:** All generation is down. LiveStream /meme commands will fail. Telegram bot may also fail depending on wiring.
**Fix:** See "Starting the API" above. Takes 2 minutes.

### 2. Jobs Directory Growing Without Bound

**Problem:** `jobs/` has 259 directories, 182MB, no cleanup policy. No TTL, no cron, no archiving. The only evidence of past cleanup is a manual `jobs/pngs.zip` (65MB, Jan 13, one-time).
**Impact:** Disk fills up eventually. No current urgency at 182MB but this will become a problem.
**Fix needed:** A cron job that deletes job directories older than N days:

```bash
# Example: delete job dirs older than 30 days
find /home/MemeFactory/jobs -maxdepth 1 -type d -mtime +30 -exec rm -rf {} +
```

Add to crontab:

```bash
crontab -e
# Add: 0 3 * * * find /home/MemeFactory/jobs -maxdepth 1 -type d -mtime +30 -exec rm -rf {} +
```

Before implementing, verify that memes.db records are the authoritative history (they are — the gallery reads from memes.db, not the filesystem), so deleting job dirs does not break the gallery.

### 3. Log Scatter

**Problem:** `run_batch.py` writes logs to `/home/MemeFactory/*.log` instead of a `logz/` subdirectory.
**Impact:** The MemeFactory root accumulates dozens of loose `.log` files. Difficult to navigate.
**Fix needed:** Update `run_batch.py` to write to `logz/` subdirectory and add `logz/` to `.gitignore` if applicable. Short-term workaround:

```bash
mkdir -p /home/MemeFactory/logz
mv /home/MemeFactory/*.log /home/MemeFactory/logz/
```

### 4. In-Memory Job State Lost on Restart

**Problem:** Jobs in `processing` state at crash/restart time are orphaned in memes.db. They never transition to `done` or `failed`. They appear stuck.
**Impact:** Jobs submitted just before a crash are permanently unresolvable. The caller polling those job_ids will never see `done` — they will see `processing` forever.
**Fix needed:** On API startup, scan memes.db for rows with `status=processing` older than some threshold (e.g., 10 minutes) and mark them `failed`. Add this to `api.py`'s startup event handler.

### 5. ui_server.py Not in Startup Config

**Problem:** Port 8001 UI server is not in pm2. Dies on reboot.
**Fix:** Add to pm2 (see "Starting the UI Server" above).

### 6. Preview Model Strings

**Problem:** Models are `gpt-5.2` and `gemini-3.1-flash-image-preview` — cutting-edge/preview identifiers.
**Impact:** If either model is deprecated or renamed, generation breaks silently (API call fails, job marked failed).
**Monitoring:** Watch OpenAI and Google AI platform changelogs. Test generation end-to-end after any platform announcement about model changes. Model strings are hardcoded in `generate_idea.py` and `run_batch.py`.

## memes.db Maintenance

```bash
cd /home/MemeFactory
sqlite3 memes.db

# Check current counts
SELECT status, COUNT(*) FROM memes GROUP BY status;

# Find orphaned processing jobs
SELECT job_id, created_at FROM memes WHERE status='processing';

# Manually mark orphaned jobs as failed
UPDATE memes SET status='failed' WHERE status='processing' AND created_at < datetime('now', '-1 hour');

# Check recent failures
SELECT job_id, virgin, chad, created_at FROM memes WHERE status='failed' ORDER BY created_at DESC LIMIT 10;
```

## Incident Response: API Down During a Livestream

This is the highest-urgency incident. Viewers are typing /meme commands that are failing silently.

**Symptoms:** LiveStream logs show 500s or connection refused on calls to `http://93.127.214.75:8000`. Meme overlay does not appear.

**Response — target time under 3 minutes:**

```bash
# 1. SSH to VPS
ssh <user>@93.127.214.75

# 2. Check if uvicorn is running
ss -tlnp | grep 8000
pm2 status

# 3. If not running, start it
cd /home/MemeFactory
pm2 start "uvicorn api:app --host 0.0.0.0 --port 8000" --name memefactory

# 4. Verify
curl http://localhost:8000/health
# → {"status": "healthy"}

# 5. Register pm2 to prevent recurrence
pm2 save
pm2 startup   # run the output command with sudo
```

**If uvicorn fails to start:**

```bash
# Try manual start to see errors
cd /home/MemeFactory
uvicorn api:app --host 0.0.0.0 --port 8000
```

Common causes:
- Port 8000 already bound (check with `ss -tlnp | grep 8000`, kill the occupying process)
- Missing environment variables (API keys for OpenAI/Gemini — check `.env` or environment)
- Python dependency missing (`pip install -r requirements.txt`)
- Syntax error in api.py (unlikely unless recently edited)

**If generation succeeds but images are wrong or missing:**

Check that `base.png` is present:

```bash
ls -la /home/MemeFactory/base.png
```

Check recent job logs:

```bash
ls -t /home/MemeFactory/*.log | head -5
tail -50 /home/MemeFactory/<most-recent>.log
```

Check memes.db for failure pattern:

```bash
sqlite3 /home/MemeFactory/memes.db "SELECT job_id, virgin, chad, status FROM memes ORDER BY created_at DESC LIMIT 10;"
```

## Monitoring Approach

There is currently no automated monitoring. The health check endpoint exists and is proxied:

```
GET https://virginvschad.vip/health
```

**Recommended minimum:** Set up an uptime monitor (UptimeRobot, Better Uptime, or similar) pinging `https://virginvschad.vip/health` every 60 seconds with an alert to wherever operators are reachable. This catches API-down incidents before a livestream exposes them.

**n8n option:** n8n is running on the VPS. A workflow that pings `/health` on a schedule and sends a Telegram or Discord notification on failure is achievable without any new infrastructure.

## Disk Usage Watch

```bash
du -sh /home/MemeFactory/jobs/
du -sh /home/MemeFactory/
df -h /
```

At 182MB with 259 jobs and no cleanup, the growth rate is roughly 700KB per job. At that rate, 10,000 jobs = ~7GB. Monitor `df -h /` if generation volume increases significantly.

## Full Startup Sequence (After a Clean Reboot)

```bash
# 1. Start API
pm2 start "uvicorn api:app --host 0.0.0.0 --port 8000" --name memefactory

# 2. Start UI server
pm2 start "python3 /home/MemeFactory/ui_server.py" --name memefactory-ui

# 3. Save pm2 config
pm2 save

# 4. Verify both
curl http://localhost:8000/health
curl http://localhost:8001/

# 5. Verify Apache is running
systemctl status apache2
```

Once pm2 is saved and `pm2 startup` has been run, steps 1-3 become automatic on future reboots.
