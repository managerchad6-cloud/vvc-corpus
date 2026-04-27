# Character Creation — Design and Decomposition

Before a character can be animated in any tool, it has to be built for animation. This means it cannot be a single flat image. Every part that needs to move — every limb, every eyelid, every mouth shape — must exist as its own isolated layer, drawn precisely so that pieces align when composited together.

This document covers the design-to-decomposition process that precedes rigging in both ACA and Spine 2D.

---

## Source Format

All VVC characters start in **Adobe Photoshop** as layered `.psd` files.

The PSD is not just a drawing — it is the rig specification. The layer names, layer order, and grouping structure tell the animation tool how to interpret the character. Getting this right at the PSD stage determines how cleanly the rigging goes.

**Known source PSDs:**
| File | Character | Notes |
|---|---|---|
| `brad.psd` | Brad | 507KB |
| `thad.psd` | Thad | ~1.6MB |
| `Gigachad2.psd` | GigaChad | 2.1MB — largest, most detail |
| `neckbeard.psd` | Neckbeard | 1.4MB |
| `Gad.psd` | Gad | Combat character source |
| `Gizard.psd` | Gizard | Antagonist archetype source |
| `stacy.psd` | Stacy | Female character source |

Some characters were designed directly in After Effects (notably the Chiro/Wizard composite in `imagesChiroWizard/`) and exported as image sequences. These represent an alternative entry point into the pipeline.

---

## Layer Decomposition Rules

A correctly decomposed character PSD follows this structure:

### Body Parts
Each major articulated segment is its own layer or group:
- `Head` — isolated from neck down
- `LeftUpperArm` / `RightUpperArm`
- `LeftForearm` / `RightForearm`
- `LeftHand` / `RightHand`
- `Torso`
- `LeftThigh` / `RightThigh`
- `LeftShin` / `RightShin`
- `LeftFoot` / `RightFoot`

The naming convention observed across Spine rigs uses explicit directional prefixes (`Left`, `Right`) and segmented limb names. This is not cosmetic — Spine reads these names to organize the bone hierarchy.

### Facial Layers (Critical)

The face has the most layers because it carries the most expression and all of the speech:

**Eyes:**
- `Eye` — open eye state
- `EyeCover` / `Blink` — the closed-eye layer, composited over the open eye to simulate blinking
- `L Eye` / `R Eye` — left and right eye treated independently for gaze control

**Eyebrows:**
- `Eyebrow` — typically one or two states (neutral, raised)

**Mouth — Phoneme Set:**
The mouth is drawn as 8–10 discrete shapes. These are not animation frames — they are held poses that get swapped to approximate speech:

| Phoneme | Approximate Sound |
|---|---|
| A | Open vowels (AH, AW) |
| B | Bilabial consonants (B, M, P) |
| C | Mid vowels (EH) |
| D | Dental consonants (D, T) |
| E | Closed vowels (EE, IH) |
| F | Labiodental consonants (F, V) |
| G | Velar consonants (G, K) |
| H | Rest/neutral mouth position |
| SMILE | Smile expression |
| SURPRISE | Open surprised mouth |

Each of these is a separate layer in the PSD and a separate PNG in the Spine images folder. The animation system (or the livestream's phoneme mapper) selects which mouth layer is visible on each frame based on the TTS phoneme output.

---

## Export for Rigging

### For Adobe Character Animator

ACA reads the PSD directly. No separate export step. The layer names must follow ACA's puppet naming conventions for automatic puppet recognition:
- Groups named `Head`, `Body`, `LeftArm`, etc. are automatically mapped to behaviors
- Face layers named according to ACA's behavior system get auto-wired to face tracking

The `.chproj` project file stores the puppet definition on top of the PSD.

### For Spine 2D

Spine requires individual PNG files — one per layer. The workflow:

1. In Photoshop: flatten each layer group to a single PNG, preserving transparency
2. Export all layers into an `images/` subfolder inside the character's Spine directory
3. Name each PNG to match the slot name it will occupy in Spine

The result is a folder of precisely named PNGs:
```
images/
  Head.png
  LeftUpperArm.png
  RightUpperArm.png
  Eye.png
  Blink.png
  Mouth_A.png
  Mouth_B.png
  ... (one file per layer)
```

Spine then imports this folder and assigns each PNG to its corresponding slot on the skeleton.

### For the Livestream

The same export-to-PNG approach, but all layers are exported at **4K resolution (3840×2160)** with the character positioned in the final composite frame. Each PNG is a full-canvas image (the character part exists in its correct spatial position; the rest is transparent). This means z-ordering is handled by layer stacking rather than positional transforms.

---

## Design Principles Specific to VVC

**The format dictates the aesthetic.** VVC characters use the Virgin vs Chad meme visual language — exaggerated proportions, bold lines, intentionally "sketchy" quality. Over-producing the character art undermines the format's legibility. Clean, angular, instantly readable.

**Character variants are new PSDs, not modifications.** The Wizard has four ACA variants (OG, Wizard 2 Crab, Wizard 2 MJ, Wizard). Each is a separate project, not a skin swap inside one rig. This was the approach before Spine's skin system made variant management cleaner.

**Virgin composition folder contains character references.** The `virgin composition/` folder holds `.webp` files for: Abominachad, Becky, Femcel, Gizzard, Grandwizard, Incel, Legbeard, Neckbeard, New_wizard, Witch, Wraith, Coomer. These are design references for extended cast members not yet fully rigged.
