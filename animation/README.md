# Animation — Character Creation and Rigging Pipeline

VVC characters are hand-drawn and hand-rigged. Every animated character in the project — on stream, in videos, in lore content — started as a Photoshop file and was decomposed into layers, rigged with bones, and animated by hand.

The pipeline evolved across two tools: **Adobe Character Animator** (ACA) was the first system learned, used for real-time puppet performance. **Spine 2D** came later — more precise, better suited to serialized content and the livestream. The core principles carried across both: layered decomposition, named body parts, phoneme-based lip sync, and facial expression swapping.

The current livestream is an MVP built on the same principles — static layer compositing with phoneme swapping and blink — without full body movement. The next phase of the livestream extends this into real Spine skeletal animation, enabling free body movement for both characters on stream.

---

## Files in This Folder

| File | Contents |
|---|---|
| [`character-creation.md`](./character-creation.md) | Design and decomposition: how a character goes from concept to a layered, animation-ready PSD |
| [`adobe-character-animator.md`](./adobe-character-animator.md) | ACA pipeline: puppet rigging, real-time performance, the full ACA character roster |
| [`spine2d.md`](./spine2d.md) | Spine 2D pipeline: skeletal rigging, JSON export format, the full Spine character roster |
| [`livestream-integration.md`](./livestream-integration.md) | How animation assets power the livestream MVP and the roadmap to full body movement |
| [`video-production.md`](./video-production.md) | Full video production workflow: how ACA, Spine, Blender, and After Effects combine to produce the final Season 0 videos |

---

## Tool Progression

```
Phase 1 — Adobe Character Animator
Real-time puppet animation. Face-tracked via webcam or audio-driven.
Good for performance. Limited for precise frame-by-frame animation.
Used to build: Chad, Virgin, Wizard variants, GigaChad, Thad, Neckbeard, Brad

Phase 2 — Spine 2D
Skeletal animation. Bone hierarchy, slot-based layer ordering, keyframe curves.
Better precision, exportable to real-time engines and compositors.
Used to build: Virgin, Chad, Wizard, Gad, Gizard, Stacy, Dad, Cholo, Chiro

Phase 3 — Livestream MVP (current)
PNG layer compositing. Same decomposition principles — layers per body state —
but rendered as static PNGs with runtime phoneme/blink swapping.
No full skeletal playback yet. Faces only.

Phase 4 — Livestream v2 (planned)
Spine 2D integrated into the livestream. Full body movement.
The skeleton animations built in Spine will drive the characters live on stream.
```

---

## The Shared Principle Across All Tools

The same fundamental technique runs through ACA, Spine, and the livestream layer system:

**A character is not a single image. It is a stack of named parts that the system swaps in real time.**

- Body parts are drawn as separate elements and layered precisely
- Joints define where pieces connect and rotate
- Facial expressions are discrete states (eye open / eye closed / blink)
- Mouth is not animated as smooth movement — it is a set of phoneme shapes (A through H) that get swapped frame by frame to approximate speech
- The animator or system selects which state to show at any given frame

This principle is identical whether the runtime is Adobe Character Animator's puppet engine, Spine 2D's skeletal system, or the livestream's manifest-driven PNG compositor.

---

## Character Roster Summary

| Character | ACA | Spine | Livestream | Notes |
|---|---|---|---|---|
| Chad | ✓ (chad finale) | ✓ | ✓ | Primary character. Most developed rig. |
| Virgin | — | ✓ | ✓ | Primary character. Extensive phoneme/dance sets. |
| Wizard | ✓ (OG, 2 Crab, 2 MJ) | ✓ | — | 4 ACA variants; jump animation in Spine |
| GigaChad | ✓ | — | — | ACA only |
| Thad | ✓ | — | — | ACA only |
| Neckbeard | ✓ | — | — | ACA only |
| Brad | ✓ | — | — | ACA only |
| Blue Shirt Guy | ✓ | — | — | ACA only |
| Red Shirt | ✓ | — | — | ACA only |
| Gad | — | ✓ | — | Combat character. Sword, bowls, multiple arm poses. |
| Gizard | — | ✓ | — | Face variants F1–F6. The antagonist archetype. |
| Stacy | — | ✓ | — | Female character. Hair, blink layers, full facial set. |
| Dad | — | ✓ | — | BBQ scene. Props: food items, hand poses. |
| Cholo | — | ✓ | — | Dance animation. AE + Spine hybrid. |
| Chiro | — | (empty) | — | Folder exists, rig not yet built |
