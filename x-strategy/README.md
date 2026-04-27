# X Strategy

X is the primary distribution channel and the real-time doctrine engine. It is not a marketing feed — it is the live layer of the VVC universe: price action called in VVC grammar, meme drops paired with illustrations, community reactions looped back through the livestream.

**ContentBuilder path:** `C:\Users\Money Getting Mfucka\Dev\vvc\ContentBuilder`
**Primary data files:** `tweets.db`, `input.json` / `output.json`, `inject_intro_timeline.py`, `insert_manual_trigger.py`, `insert_manual_trigger_batch2.py`, `manualtrigger.json`

---

## System Architecture

The X content system has three layers:

| Layer | What it is | Where it lives |
|---|---|---|
| **Intro Timeline** | 40 scripted tweets across Launch Day + Days 1–3, each with a pre-assigned image | `inject_intro_timeline.py` |
| **Standing Library** | 129 categorized drafts for every situation: price events, milestones, meme format, announcements, lore drops | `input.json` / `output.json` |
| **Manual Trigger Banks** | 49 ready-to-fire tweets (40 + 9) each pre-paired with a specific image or video asset | `insert_manual_trigger.py` + `insert_manual_trigger_batch2.py` |

---

## Files in This Folder

| File | What it contains |
|---|---|
| [`intro-timeline.md`](./intro-timeline.md) | Full 40-tweet launch sequence: text, media, cadence, day-by-day breakdown |
| [`standing-library.md`](./standing-library.md) | All 7 standing tweet categories with full examples and usage rules |
| [`manual-triggers.md`](./manual-triggers.md) | Both manual trigger batches: 49 ready-to-fire tweet/media pairs |
| [`raids.md`](./raids.md) | Raid strategy: target selection, wave coordination, full reply bank, briefing format, post-raid recap |

---

## The Flywheel

```
Factory generates meme  →  user tags @virginvschad_sol
          ↓
     Livestream reacts live
          ↓
   Clip posted to X  →  more users generate memes
          ↓
     Manual trigger fired to match the energy
```

Every layer feeds the others. The Intro Timeline establishes the grammar. The Standing Library provides situational ammo. The Manual Triggers fire at high-energy moments. The Meme Factory keeps the community generating.

