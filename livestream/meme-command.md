# VVC LiveStream — The /meme Command

## What It Is

`/meme` is the primary real-time audience participation mechanic for the show. A viewer types `/meme [description]` in pump.fun chat or X broadcast chat, and the show generates a real meme — displayed on screen — that Chad and Virgin react to live. The viewer's creative input becomes a moment in the broadcast.

This is not a voting mechanism or a suggestion box. The meme appears. The characters see it. They argue about the labels.

---

## Command Detection

Pattern: `/meme\s+(.+)/is` — case-insensitive, dotall.

This pattern is matched **before** the message reaches `ChatIntakeAgent`. Meme commands bypass the normal chat intake filter entirely. They do not count against the viewer's chat rate limit. They have their own rate limiting.

This detection happens in both ingestion paths:
- `PumpChatListener` (pump.fun chat)
- `XChatListener` (X broadcast chat)

On match: `onMemeCommand(username, description)` is called. The original message is not forwarded to the chat pipeline.

---

## Full Flow — Manual Mode (Default)

This is the default operating mode. `memeIntakeAutoMode` is `false`.

```
1. Viewer types: /meme chad losing his mind over a green candle
2. PumpChatListener or XChatListener matches the pattern
3. onMemeCommand("username", "chad losing his mind over a green candle") fires
4. Meme placed in Director intake queue with status: pending
5. Director Console displays it in the meme queue section
6. Director reviews description
7a. Director approves → runMemeFromText(description) executes
7b. Director rejects → meme is discarded, no generation occurs
```

The Director approval step exists to catch:
- Low-quality or incoherent descriptions that will produce bad memes
- Potentially offensive or off-brand content
- Spam or bot-generated commands
- Descriptions likely to fail at the API level

---

## Full Flow — Auto Mode

`memeIntakeAutoMode` is set to `true` via Director Console.

Steps 1–3 identical to manual mode. At step 4, instead of entering the intake queue, `runMemeFromText()` executes immediately. No director review. Rate limiting still applies.

Use auto mode when:
- A trusted director has been reviewing for a session and is comfortable with the audience
- During high-engagement periods where manual approval is a bottleneck
- When running fully autonomous with a Claude agent as director and meme quality has been validated

Revert to manual mode when:
- New audience or unknown community members are active
- Stream is unmonitored
- Meme API is behaving erratically

---

## Meme Generation — `runMemeFromText()`

### API Call

```
POST http://93.127.214.75:8000/generate/freestyle
Body: { text: description }
```

The meme API is controlled by the Builder. This is an external server at a specific IP address. It generates a meme image from the text description and returns it.

The `generate/freestyle` endpoint accepts freeform text. There is no schema for the description — it can be a simple label instruction ("chad smoking a cigar") or a narrative description ("chad confidently pointing at a chart while virgin is crying").

### After API Response

1. `runMemeAndCreateSegment()` is called with the returned meme image
2. Meme image is downloaded and placed in the meme queue overlay (top-right corner of the stream)
3. `ScriptGenerator.generateMemeReactionScript()` generates the reaction script
4. A `meme-reaction` segment is created and enters the pipeline
5. The segment goes through normal rendering: TTS → bridge generation → playback

---

## Character Reaction Scripts

The meme reaction script must reference **at least 2 specific label texts** from the generated meme. The generator is instructed to read the actual labels and incorporate them.

**Chad's reaction pattern:** Casually confirms whatever his labels say. Does not dispute them, does not explain them. If a label says "sigma mode," Chad's response is something like "yeah, that's right." Matter-of-fact.

**Virgin's reaction pattern:** Defensive about his labels. He did not say that exactly, or there was context, or that's not the whole picture. He ends up making it worse by explaining. The more defensive he is, the funnier it reads.

This asymmetry is load-bearing for the bit. Chad accepting everything and Virgin disputing everything creates the comedic structure.

---

## What Makes a Good Meme Description

**Effective:**
- Specific situation: "chad explaining why $VVC will 100x while virgin nervously checks his phone"
- Contrast: "virgin reading a whitepaper, chad already bought"
- Price reaction: "chad calmly watching the chart go up while virgin is sweating bullets"
- Anything that gives the API clear label candidates

**Less effective:**
- Abstract: "something about crypto and winning"
- Too long or narrative: multiple paragraphs won't produce clean label text
- Unclear subjects: don't reference characters by name if you want them relabeled differently

The meme API generates from freeform text. Quality varies. The character reaction script is generated from whatever labels actually appear in the output — if the meme comes back with unexpected labels, the script will incorporate them.

---

## Rate Limiting

Meme commands are rate-limited. Cooldown is configurable. Queue capacity is limited. Overflow is discarded, not queued.

The rate limit is per-source, not per-user. Pump.fun chat and X chat are separate sources.

During high-volume sessions, the meme queue can fill quickly. Monitor the queue size in the Director Console. If the queue is filling faster than it is being processed, consider increasing cooldown or switching to manual mode to gate intake manually.

---

## The Meme API — Operational Reality

The meme API at `http://93.127.214.75:8000` is a single point of failure with no fallback.

**It is controlled by the Builder.** If it is down, contact the Builder. Do not attempt to reconfigure the endpoint or substitute a different API — this is not within Director authority.

**Before any planned high-engagement session:** Verify the API is responding.
```
curl -X POST http://93.127.214.75:8000/generate/freestyle \
  -H "Content-Type: application/json" \
  -d '{"text": "test"}'
```
If this returns an error or times out, the meme command is non-functional.

**During downtime:**
1. Disable meme intake via Director Console immediately
2. Notify Builder
3. If viewers ask why /meme isn't working, the Director can inject a custom-script segment acknowledging it is temporarily down
4. Do not leave auto-approve meme mode on during API downtime — it will generate a queue of failing requests that block other content

**There is no local fallback.** The system does not generate memes without the external API. Do not attempt to substitute images or fabricate meme reactions without actual generated content — the character reaction scripts reference specific label text from the actual meme.

---

## Degradation Behavior

When the meme API is down:

- Manual mode: Director can reject all pending memes from the intake queue. No generation is attempted.
- Auto mode: `runMemeFromText()` is called, the API call fails, the segment either errors or is dropped. This will produce console errors.

The stream itself does not go down if the meme API is unavailable. All other content pipelines (chat responses, auto-convo, tweet reactions, chart analysis) continue normally. The impact is contained to the /meme feature.

What to do:
1. Switch to manual mode if in auto mode
2. Clear the meme intake queue via Director Console
3. Continue operating without /meme until the API is restored
4. Consider injecting a custom-script segment where Chad and Virgin briefly acknowledge memes are "loading" — this prevents the audience from feeling ignored for their commands
