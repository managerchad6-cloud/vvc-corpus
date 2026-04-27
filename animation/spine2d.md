# Spine 2D — Skeletal Rigging Pipeline and Roster

Spine 2D is the main animation tool for production content. It uses skeletal animation: you define a bone hierarchy for the character, attach PNG layers to bones (slots), and animate by setting keyframes for bone rotations and positions. The result is precise, repeatable, and exportable to any runtime that supports Spine's format.

Spine replaced ACA for content requiring specific motion choreography — dance sequences, action poses, character interactions. The lip sync and facial expression system from ACA carried over directly: same phoneme set (A–H), same discrete mouth shape approach, same blink layer logic.

---

## How Spine 2D Works

**The Skeleton:** A hierarchy of bones, each positioned at a joint. Bones are invisible in the final render — they are transform handles. Bones rotate and translate; attached images follow.

**Slots and Attachments:** Each bone has one or more slots. A slot holds an attachment — the PNG image for that body part. You can have multiple attachments per slot and switch between them (e.g., the mouth slot has attachments A through H; you keyframe which attachment is active on each frame to animate speech).

**Skins:** Spine supports skins — named sets of attachments that can be swapped at runtime. This is the correct mechanism for character variants (different costumes, expressions) without maintaining separate rigs.

**Export:** Spine exports to:
- `.json` — the skeleton, all bones, slots, skins, animations, and attachment metadata. Human-readable. Used for integration.
- `.atlas` / `.png` — texture atlas pack of all image assets
- `.skel` — binary format of the JSON, smaller and faster to load at runtime

---

## Project Structure

```
spineCharacters/
  [character]/
    [character].spine      — Spine project file (binary, open in Spine editor)
    [character].json       — Exported skeleton definition
    images/
      Head.png
      LeftArm.png
      Mouth_A.png
      Mouth_B.png
      ... (one PNG per slot attachment)
    [exported videos if any]
    [source PSD if any]
```

The `.spine` file is the working file. The `.json` export is what runtimes and downstream systems consume. Images are always in a named `images/` subfolder — the `.json` contains the path to this folder so Spine knows where to load textures from.

---

## The Rig Architecture

Based on the character JSON exports, the bone structure follows this pattern:

```
root
├── Torso
│   ├── Head
│   │   ├── Eye (L + R, with Blink/Cover)
│   │   ├── Eyebrow
│   │   ├── Nose
│   │   └── Mouth (slot with A–H + SMILE + SURPRISE attachments)
│   ├── LeftUpperArm
│   │   └── LeftForearm
│   │       └── LeftHand
│   └── RightUpperArm
│       └── RightForearm
│           └── RightHand
├── LeftThigh
│   └── LeftShin
│       └── LeftFoot
└── RightThigh
    └── RightShin
        └── RightFoot
```

Most characters use a single `root` bone as the anchor. The Gad.json reveals this explicitly — `bones: [{ name: "root" }]` — with all slots parented directly for a flat, pose-based rig rather than a fully articulated skeleton. More complex rigs like Virgin have a deeper hierarchy enabling full body movement.

---

## Phoneme Animation in Spine

Speech in Spine is animated identically to the livestream system — mouth shape swapping frame by frame:

1. The mouth slot has 10 attachment options: A, B, C, D, E, F, G, H, SMILE, SURPRISE
2. Each PNG in `images/` is named to match (e.g., `mouth_virgin_A.png`, `mouth_virgin_SMILE.png`)
3. The animator keyframes which attachment is active on each frame, following the phoneme map of the voiced line
4. Spine plays back the attachment swaps at runtime — producing lip sync without any smooth deformation

This approach is more labor-intensive than ACA's automatic audio analysis, but more accurate and controllable.

---

## Character Roster

### Virgin (`virgin/`)
**The most developed Spine rig. 1173 files.**

- Full body skeleton with complete phoneme set
- **Dance animation:** 45-frame PNG sequence (`dance_000_000.png` through `dance_000_044.png`) — used in `dance.mp4` (S0X06)
- Includes After Effects auto-save backups, suggesting the initial animation passes went through AE before Spine cleanup
- Most extensive mouth layer set of any character: all 8 phonemes + SMILE + SURPRISE
- The primary character alongside Chad

### Chad (`chad/`)
**105 files. Clean, production-complete rig.**

- Full body skeleton
- **Dance animation:** 15-frame PNG sequence — exported to `.mov` files in `export/` subfolder
- Used as the base for Spine-driven content in video production
- Paired with Virgin for dual-character scenes

### Wizard (`wizard/`)
**372 files.**

- **Jump animation:** 50-frame PNG sequence (`jump_000_000.png` through `jump_000_049.png`)
- The jump sequence is likely used in the bar/wizard scenes
- Different from the ACA Wizard variants — this is the Spine production version

### Gad (`Gad/`)
**35 files. Combat/deity archetype.**

- Sword, bowl props, 6 arm pose variants (`Arms 1–6`)
- Bar prop for the bar scene
- Flat rig structure (single root bone) — designed for static pose-based use
- Source: `Gad.psd`
- Represents the Radiant Yes / Chad deity from the core mythos

### Gizard (`Gizard/`)
**78 files. The antagonist archetype.**

- **6 face variants:** F1–F6, each with blink and neck layers
- Complex facial variation system — more face states than any other character
- Source: `Gizard.psd`
- Represents the Whisper of No / entropy force from the core mythos

### Stacy (`Stacy/`)
**28 files. The female axis character.**

- Hair layers, full facial set (blink, eye cover, eyebrow)
- Source: `stacy.psd`
- One of the few female characters in the VVC lore — the independent social force

### Dad (`Dad/`)
**150 files. Scene-specific rig.**

- BBQ scene context
- 50+ individual part PNGs: character body parts + props (food items, hand poses, BBQ equipment)
- More props than any other rig — the scene assets are part of the Spine project

### Cholo (`cholo/`)
**54 files. Hybrid AE + Spine workflow.**

- Adobe After Effects project (`.aep`) used for initial composition
- Exported `.mp4` (Cholo.mp4) and `.mov` (finaldance.mov)
- Cross/Jesus imagery in asset names — specific thematic content
- Represents the redemption arc character type (referenced by `JESUSCHROIST.mp4`, S0X07)

### Gad (`Gad/`) — Secondary note
The `Chad vs Virgin` reference images in this folder confirm it was used to calibrate the Gad character's visual relationship to the primary archetypes.

### Bars (`bars/`)
Single `.spine` file. Minimal skeleton definition only — likely a background environment rig (bar scene stage/props) rather than a character.

### Chiro
Empty directory. The Chiro (chiropractor) character exists in ACA output (`chiropractor.mp4`, S0X08) but the Spine rig has not been built.

---

## HeatScript — Python Tooling

`spineCharacters/HeatScript/` contains Python utility scripts that extend the Spine workflow:

| Script | Function |
|---|---|
| Mesh extraction | Pulls mesh data from Spine rigs |
| Depth mapping | Handles z-ordering/layer depth |
| Skeleton merging | Combines multiple Spine skeletons |
| Rendering | Batch render automation |

These tools suggest that as the character count grew, manual Spine operations were being automated — a sign of a maturing production pipeline.

---

## AE in the Spine Workflow

Several characters (`imagesChiroWizard/`, `cholo/`) involve Adobe After Effects `.aep` files alongside Spine assets. The pattern:

1. Complex scene composition (camera moves, multi-character interaction, effects) done in After Effects
2. Individual character animation done in Spine
3. Character sequences exported as image sequences or `.mov`
4. AE composites the Spine output with backgrounds and effects
5. Final video exported from AE

This is the production pipeline for the more complex Season 0 episodes (bar.mp4, vegas.mp4, reservoir.mp4).
