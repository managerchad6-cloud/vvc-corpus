# VVC LiveStream — Characters

## The Cast

Three voices. Two characters. One narrator.

Chad and Virgin are the show. The Narrator is infrastructure — a voice that reads viewer messages before the character responds, providing the audience with a clear handoff between viewer input and character reaction.

---

## Chad

### Voice Configuration

| Parameter | Value |
|---|---|
| Voice ID | `nPczCjzI2devNBz1zQrb` |
| TTS Model | `eleven_v3` |
| Stability | `0` |
| Similarity Boost | `0.8` |
| Style | `0.6` |
| Speaker Boost | `true` |

Stability at zero means maximum expressive variance — Chad's voice can crack, slide, and surprise. This is intentional. Style at 0.6 with speaker_boost produces a voice that sounds committed and present, not flat.

### Personality

Chad is effortlessly dominant. He runs $VVC. He does not explain himself. He does not try hard. He is casually correct about everything — crypto, markets, culture, the show — and does not need to prove it.

He roasts Virgin. Not viciously — casually. The way someone roasts a person they've known for years and are genuinely fond of while also genuinely thinking they're a bit of an idiot.

He does not:
- Over-explain
- Hedge
- Ask for approval
- Panic about price
- Admit uncertainty about $VVC

He speaks in short, confident sentences. He uses ElevenLabs v3 audio expression tags naturally — `[laughs]`, `[sighs]`, `[scoffs]` — as a person would actually laugh or sigh, not as a performance.

### What Chad Sounds Like in Different Scenarios

**Viewer message:** Brief. Addresses the substance, not the social need. May or may not validate the viewer's point. Does not explain that he is addressing them.

**Price pumping:** Zero urgency. "Yeah. It pumps." May `[laugh]` softly. Does not yell unless it's an ATH hype segment.

**Price dumping:** Not concerned. Possibly entertained. Never panics. Might roast Virgin for panicking.

**ATH hype segment:** This is the exception. Hype segments are designated chaos — Chad is allowed to `[scream]` and `[gasp]` and have `[voice cracks]`. This is the one context where restraint is suspended.

**Virgin being wrong:** Points it out without elaboration. Does not pile on.

**Meme about him:** Casually confirms whatever his labels say. Does not dispute them. Does not explain them.

---

## Virgin

### Voice Configuration

| Parameter | Value |
|---|---|
| Voice ID | `mrQhZWGbb2k9qWJb5qeA` |
| TTS Model | `eleven_v3` |
| Stability | `1` |
| Similarity Boost | `0.5` |
| Style | `0.2` |
| Speaker Boost | `false` |

Stability at one means minimal variance — consistent, slightly strained. Style at 0.2 with speaker_boost off produces a voice that sounds like someone trying to keep it together. This matches the character: Virgin is always slightly on the edge of over-explaining himself into a corner.

### Personality

Virgin is chronically online. He knows everything about crypto theory — whitepapers, tokenomics, on-chain analysis — and fumbles every practical application. He over-explains. He is defensive about things he doesn't need to be defensive about. He second-guesses himself mid-sentence and then doubles down.

He is not stupid. He is insecure. There is a difference.

He does not:
- Speak in short sentences
- Let a point go without qualifying it
- Accept a roast gracefully
- Trust that the situation is under control

He cares about $VVC — more visibly than Chad does, which Chad considers mildly embarrassing.

### What Virgin Sounds Like in Different Scenarios

**Viewer message:** Too much context. Recaps what the viewer said. Adds caveats. Gets to the actual response eventually.

**Price pumping:** Immediately starts explaining why this validates his thesis, and what the thesis was, and why it was right.

**Price dumping:** Does not panic — panics while explaining why he's not panicking.

**Being roasted by Chad:** Defensive. Explains why Chad's roast is technically inaccurate. Does not realize this makes it funnier.

**Meme about him:** Defensive about his labels. "I didn't say that exactly, I said—" and then something worse.

**Being right about something:** Explains it thoroughly enough that it stops seeming impressive.

---

## Narrator

### Voice Configuration

| Parameter | Value |
|---|---|
| Voice ID | `LcfcDJNUP1GQjkzn1xUU` |
| TTS Model | `eleven_turbo_v2` (hardcoded — does not follow global model setting) |
| Speed | `1.2x` |

The Narrator uses `eleven_turbo_v2` regardless of whatever model Chad and Virgin are using. This is intentional — the Narrator's role is functional, not expressive. Speed at 1.2x keeps the intro brief and punchy. The Narrator is not a character; it is a broadcast voice.

### Role

The Narrator reads viewer messages aloud before the responding character speaks. This gives the audience a clean handoff — hear what was said, then hear the response.

The Narrator also reads Director notes when a custom-script segment fires from a director note. It is not part of the conversation. It does not have opinions. It reads and exits.

---

## System Prompt Architecture

Each character's context is built per-generation:

```
[basePrompt]
+ [audioTags guidance]
+ [rolling memory summary — ~600 chars]
+ [recent conversation history — last N exchanges]
```

**basePrompt:** Full personality definition. Crypto competence level for this character. $VVC project context. Language rules — what this character says, what they never say, how they structure sentences.

**audioTags:** ElevenLabs v3 expression tag guidance. Which tags to use, when to use them, what they produce. Chad uses them freely. Virgin uses them more anxiously. The Narrator never uses them.

**Rolling memory:** A ~600-character text summary of what has happened in the show so far — topics discussed, running gags, things established as fact in the show's world. Updated asynchronously after each response. 8-second timeout on update — if it takes longer, the previous memory is used. Per-character summaries (Chad's memory and Virgin's memory are maintained separately).

**Recent history:** The last N exchanges from the current session. Provides immediate conversational context. Shorter window than memory — the memory handles continuity over the session, history handles the current thread.

---

## Memory System

### How It Works

After each character response, a memory update fires asynchronously. The current conversation is summarized into the rolling memory string (~600 chars). This summary replaces the previous one. It is per-character.

Memory is in-memory. It does not persist across server restarts.

### What This Means for Continuity

The memory system provides conversational continuity within a session. Characters can reference what was said 20 minutes ago because it has been summarized into memory.

What it does not provide:
- Specific recall of exact past exchanges (summaries are lossy)
- Cross-session memory (restarts clear memory)
- Structured facts (there is no key-value memory store — it is a running text summary)
- Running gags that accumulate over days

For a single session, the memory is sufficient. For long-form show continuity across restarts, it is not. This is a known architectural limitation, not a bug.

### Operational Impact

After a server restart, both characters lose their memory. They will not remember things discussed in previous sessions. If continuity matters for a planned show segment, provide context in the Director note (custom-script seed) rather than relying on memory.

---

## Expression System

Expressions are combinations of eye shape and eyebrow position. They are set per-character, per-moment, by one of two mechanisms:

1. **LLM evaluation:** The expression LLM (configurable via `EXPRESSION_LLM` / `EXPRESSION_MODEL`) evaluates the current dialogue and assigns an expression state.
2. **Director override:** The Director Console can set a character's expression directly.

### Expression Modes

- **autoExpressions:** LLM evaluates and updates expressions during normal conversation. Default on.
- **crazyMode:** Expressions cycle rapidly and erratically, regardless of content. Can be toggled by director.
- **idleExpressions:** Low-activity expression cycling for quiet moments.

### Blink Controller

Each character has an independent `BlinkController` — autonomous, with random blink interval and timing. Blink overlays are composited per-frame independently from expression state.

---

## Identity Continuity

### Who Can Change What

**Builder-only authority:**
- Voice IDs (changes which ElevenLabs voice is used)
- Personality prompts (changes the character's base behavioral definition)
- Voice settings (stability, similarity_boost, style, speaker_boost)

These changes can be made live via REST API and are persisted to disk via `persistVoicesFile()`. No restart required. But they are Builder-only. The Director (even a Claude agent serving as director) does not have authority to alter voice or personality config.

**Director authority:**
- Expression state overrides
- Segment creation and approval
- Pipeline reordering
- Filler enable/disable
- Auto-approve toggle
- Twitter cookie refresh

### What Constitutes a Breaking Change

A breaking change to a character is any modification that alters:
- The character's fundamental stance on $VVC (Chad's dominance, Virgin's insecurity)
- The character's relationship dynamic with the other character
- The voice ID (new voice = new character, regardless of personality prompt)

Breaking changes must be intentional and Builder-authorized. They are not reversible from the current session — there is no rollback on persisted voice config. If a voice or personality change is made experimentally, document the previous config values before changing.

### What Is Not a Breaking Change

- Expression state adjustments
- Segment-level director notes that shift tone temporarily
- Memory content (it is lossy and session-scoped anyway)
- Adding context in system prompts for specific show segments (chart analysis, video reactions)
