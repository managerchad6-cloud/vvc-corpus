# Video Production — From Character Assets to Final Video

The `video/` folder is the production workspace where character rigs, rendered sequences, background artwork, 3D assets, and audio are assembled into the final VVC videos. Every Season 0 episode and short has a corresponding project folder here. Each folder is a complete record of how that video was made.

---

## The Full Pipeline

```
Character designed in Photoshop (PSD)
        ↓
Rigged in ACA or Spine 2D
        ↓
Animation performed or keyframed → exported as image sequence (PNG) or MOV
        ↓
Imported into After Effects
        ↓
Backgrounds, effects, audio, and transitions composited
        ↓
Rendered to MP4/MOV via Adobe Media Encoder (AME)
        ↓
Final video
```

All roads lead to After Effects. ACA, Spine, and Blender all produce intermediate outputs that get pulled into AE for final compositing.

---

## Software Stack

| Tool | Role in Pipeline |
|---|---|
| **Adobe Photoshop** | Character design, background artwork, asset creation. All characters start as `.psd` files. |
| **Adobe Character Animator** | Puppet performance. Face-tracked or audio-driven animation. Exports PNG sequences or MOV for AE. |
| **Spine 2D** | Skeletal animation. Bone-driven character movement. Exports PNG sequences. |
| **Adobe After Effects** | Primary compositor. Assembles all assets, adds motion, effects, and audio. Every project has at least one `.aep` file. |
| **Adobe Media Encoder (AME)** | Batch render output. All `_AME` subfolders in the project directories are AME's render queue outputs — PNG sequences or video. |
| **Blender** | 3D modeling and rendering. Used for complex environment scenes (parliament, living). Exports PNG sequences that AE composites. |
| **Python** | Automation scripts. Batch color adjustments, file processing, render pipeline utilities. Found in `shorts/10/` and `parliament/`. |

**File count by type across the production workspace:**
- PNG files: 12,500+
- AEP (After Effects projects): 427
- Character Animator projects: 46+
- PSD files: 151+
- MP4 outputs: 292
- MOV intermediates: 38
- JSON configs: 1,329

---

## Project-by-Project Record

### `intro/`
**What it produced:** The intro sequence across all character variants.

- 1,937 files across 15+ character subfolders: Brad, Brad Smoke, Chad, Chad Front, Gigachad, Gigachad Puro, Gigachad Smoke, Lad Front, Thad, Thad Front, Virgin, Wizard, Wizard Front, Neckbeard Front
- Each character subfolder is a Character Animator project with its own `.chproj` and performance data
- `walk cycles/` — locomotion animation reference folder
- `exports/` — 66 rendered frames
- `clips/` — video and audio source clips
- 3 AEP compositions, 7 PSD source files, 1 ZIP archive
- **Software:** ACA + After Effects + Photoshop
- **Complexity:** Very high — most character variants of any single project

---

### `intro2/`
**What it produced:** The alternate intro with cosmic and matrix visual themes.

- `Chadiverse_AME/` — 195 files. The main "chad universe" composite render.
- `space_AME/` — 29 files. Space background sequence.
- `matrix_AME/` — 8 files. Matrix effect sequence.
- `main_AME/` — 14 files. Final composite renders.
- Also contains: `nigga/`, `snoop/`, `river/` — thematic scene folders
- 5 AEP files, 2 PSD files, 1 Spine project, 12 MOV intermediates, 24 PNG images
- **Software:** After Effects + Spine + Photoshop
- **Note:** Spine was used directly here for character integration into a composite scene.

---

### `fugazi/`
**What it produced:** Multi-character dialogue and lip-sync sequences.

- The most technically complex dialogue production:
  - `Chad Front/` — 463 files (Character Animator project + exports)
  - `Chad Hand Roll/` — 125 files
  - `Chad Side/` — 103 files
  - `Chad Side Up Down/` — 114 files
  - `Hand rotation/` — 109 files
  - `Virgin Front/` — 60 files
  - `virgin side/` — 51 files
  - `Winged Chad/` — 111 files
- 37 AEP projects (the highest of any single production folder)
- 193 ARF files (After Effects render cache)
- 34 WAV + 2 MP3 audio assets
- 18 MP4 outputs
- 342 PNG images, 271 JSON configs
- `.chproj` files indicate Character Animator projects used for multiple character angles
- **Software:** ACA + After Effects + Photoshop
- **Note:** The multiple Chad angle variants (Front, Side, Hand Roll, Side Up Down) suggest a production that required the same character filmed from multiple camera positions — each angle is a separate ACA performance.

---

### `shorts/`
**What it produced:** Short-form episodes. Three numbered subfolders.

**`shorts/1/`** (310 files)
- `elevator panel/` — elevator set scene with layered sub-renders
- `office/` — interior office scene with multiple sub-scene renders
- `Virgin Walking Back/` — Character Animator project for a specific movement
- Multiple AME render folders
- **Software:** ACA + After Effects

**`shorts/2/`** (82 files)
- Smaller scope short
- **Software:** After Effects

**`shorts/10/`** (2,647 files) — **The largest single production folder**
- Full Character Animator projects for: Chad, GigaChad, Thad, Thad Sit Casino, Thad Walk
- Each character has `Ch Data/` (compiled puppet) and `Ch Media/` folders
- 2,070 PNG frames
- 67 AEP projects
- 140 JSON configs, 22 PSD files
- Python scripts: color adjustment batch processing
- **Software:** ACA + After Effects + Python automation
- **Note:** The scale of this project — 5 separate character rigs, 67 AEP compositions, Python automation — suggests this was a multi-scene episode requiring systematic production tooling.

---

### `chiropractor/`
**What it produced:** The chiropractor scene — S0X08.

- `2nd/` — 1,195 PNG frames, the main animation sequence
- `3d/` — 33 files, 3D-rendered elements imported into the composite
- `images/`, `imagesBed/`, `virginlay/` — character asset folders
- 9 AEP projects, 8 PSD files, 3 Spine animation files
- 3 audio files (WAV/MP3)
- 6 MP4 + 5 MOV outputs
- 1,227 total PNG frames
- **Software:** After Effects + Spine + Photoshop + 3D tool
- **Note:** One of two projects (with parliament) that incorporates 3D-rendered elements. The Spine rig noted in `spineCharacters/Chiro` (empty) may not have been used here — the `images/` folder in this project contains the character PNGs used directly.

---

### `parliament/`
**What it produced:** The parliament/NYC street scene. The most technically sophisticated production in the catalog.

- **The only production with a Blender project file:** `ny.blend` — NYC building geometry
- 7 STL files: imported 3D building models (Chrysler Building, Empire State Building, etc.)
- `clean.py` — Python script for geometry cleanup
- Scene render folders:
  - `front car/` — 314 files (hero shot)
  - `hotel arrive 2/` — 250 files
  - `hotel arrive 2 car/` — 250 files
  - `chirsler1/`, `chrisler/`, `chirsler background/` — vehicle and building renders
  - `commerce court/` + background variants
  - `empire estate/` + background variants
  - `hotel shot 2/` — 60 files
  - `hotel top down/` — 26 files + Spine animations
  - `hotel arrive/` — 147 files
  - `video arrive car/` — 153 files
- Character assets: Stacy (Spine), Chad Front, Chad Walk, Chad Walk Back
- `video renders/` — 101 PNG frames
- 1 MP4 master output
- **Software:** Blender + After Effects + Spine + Python
- **Workflow:** 3D buildings rendered in Blender → PNG sequences → imported into After Effects → 2D characters (Spine/ACA) composited over 3D backgrounds → final composite

---

### `buybot/`
**What it produced:** The buybot video.

- 32 AEP files (suggests iterative compositing passes)
- `Dad.psd` — 2 PSD source files for the Dad character
- 2 Spine animation files (the Dad Spine rig)
- 102 PNG images, 10 MOV/MP4 clips
- `Buying bot/` subfolder (95 files)
- `dad/` subfolder (10 files)
- 7 output video files
- **Software:** After Effects + Spine + Photoshop
- **Note:** The Dad character (from the BBQ rig documented in Spine 2D) appears here — likely in a different context.

---

### `mythos/`
**What it produced:** The Eye of Ra / mythological arc segment.

- `eyeofra/` — 286 files (the main render sequence)
- `Chad End Scene/` — 65 files
- `main_AME/` — 25 files
- 1 AEP, 1 PSD source, 3 PNG images
- 1 MP4 output
- **Software:** After Effects + Photoshop

---

### `onlyHands/`
**What it produced:** The hands-only animation segment. Appears to be a specific visual style where only character hands are visible.

- **4,935+ PNG frames** in `frames/` — the largest single frame sequence in the project
- Stacy character hands: `stacy/` (28 files), `stacyHands/` (57 files + Spine rig)
- Animation variations: `r1/`, `r2/`, `r3/`, `r4/` (9–16 files each)
- 2 PSD files, 2 JSON configs
- `hands.mov`, `jump.mov`, `jump2.mov` outputs
- **Note:** Contains an `errors.txt` documenting Spine layer naming conflicts — export issues were encountered and logged during production. Spine complained about duplicate layer names.
- **Software:** Photoshop + Spine + rotoscoping

---

### `living/`
**What it produced:** Interior scene — inside a car and living space.

- `Inside Car/` — 71 files, interior geometry/renders
- 2 AEP projects, 4 PSD files
- 6 PNG character/background images
- 2 MP4 outputs
- **Software:** After Effects + Photoshop

---

### `sparta/`
**What it produced:** The Sparta/warrior-themed scene.

- `Chanidas/` — 103 files (spartan character animation)
- `Pergin/` — 59 files (second character animation)
- 2 AEP projects, 5 PSD files
- 15 PNG images including generated imagery
- `main_AME/` output folder
- **Software:** After Effects + Photoshop
- **Note:** "Chanidas" and "Pergin" are Chad + Virgin with Spartan names — the This Is Sparta meme format applied to the VVC characters.

---

### `script 1/` and `script 3/`
**What they produced:** Early scripted ACA productions.

**`script 1/`** (366 files)
- 5 Character Animator projects with subdirectories
- `storyboard.svg` — a full visual storyboard
- `characters/` — shared character resources
- iStock background images (office, living space environments)
- 13 MP4 outputs (scene1, scene2, scene3, chad_standing, virginstanding + variants)
- **Note:** This is the earliest workflow — storyboard → ACA performance → AE assembly. The iStock sourcing suggests backgrounds were licensed stock photos at this stage.

**`script 3/`** (65 files)
- 1 Character Animator project
- 8 PSD files (chad front variations, virgin variants)
- 19 PNG scene exports
- 4 scene background PNGs
- **Software:** ACA + Photoshop

---

### Smaller Scene Projects

| Folder | Scene | Assets | Software |
|---|---|---|---|
| `helipocter/` | Helicopter scene | `main.aep`, chad/zad character folders | After Effects |
| `jfk/` | JFK-themed scene | Gigachad + Thad PNGs, `main.aep` | After Effects |
| `scooter/` | Scooter scene | Scooter + Lambo PNGs | After Effects |
| `wizardclub/` | Wizard club scene | `main.aep` | After Effects |
| `myaelv/` | Multi-scene project | 13 AEP, 5 scene subfolders | After Effects |
| `banner/` | Animated web banner | `banner.aep`, 376 PNG sequence | After Effects |

---

## The AME Render Pattern

Every project uses the same export strategy: After Effects compositions are queued in Adobe Media Encoder, which outputs to a folder named `[composition]_AME/`. The AME folder contains either:
- **PNG sequences** — `Comp 1000.png`, `Comp 1001.png`, etc. — for further compositing passes
- **Video files** — MP4 or MOV for delivery

This creates a clear audit trail: you can always tell what a composition produced by finding its corresponding `_AME/` folder.

---

## 3D Integration

Two projects used 3D-rendered geometry:

**Parliament** (Blender)
- NYC building geometry built in Blender
- 7 STL building models (Chrysler, Empire State, etc.)
- `clean.py` preprocessed the geometry
- Buildings rendered to PNG sequences in Blender
- Character animations (Spine-based) composited over 3D environments in After Effects

**Chiropractor** (`3d/` subfolder)
- 3D-rendered elements (unknown tool — likely Blender or similar)
- 33 files
- Imported into the AE composite alongside Spine character rigs

---

## Character Animation Input by Tool

| Tool | Projects That Used It | Output Format |
|---|---|---|
| ACA | intro, fugazi, shorts/1, shorts/10, script 1, script 3 | PNG sequence + MOV |
| Spine | buybot, chiropractor, intro2, parliament, onlyHands, spineCharacters/ | PNG sequence + JSON |
| Blender | parliament | PNG sequence |
| Photoshop (direct) | banner, helipocter, jfk, scooter, sparta, mythos, living | PNG assets |

---

## Production Scaling

The project shows clear production scaling over time:

**Early productions** (`script 1/`, `script 3/`)
- ACA-only pipeline
- Stock photo backgrounds
- SVG storyboard for planning
- Simple scene structure

**Mid productions** (`fugazi/`, `intro/`)
- Multiple character angles per scene
- Character-specific ACA projects per angle
- 37 AEP compositions in a single project
- Audio integration (34 WAV files in fugazi)

**Late productions** (`shorts/10/`, `parliament/`)
- Python automation for batch processing
- Blender 3D environments
- Spine integration alongside ACA
- 2,600+ files per project
- Modular scene architecture

---

## Errors.txt — Production Issues

`onlyHands/` contains an `errors.txt` documenting Spine layer naming conflicts encountered during export. This is the only explicit error log in the production workspace. The pattern: when characters have duplicate slot or bone names in Spine, the exporter cannot distinguish between them. The fix is renaming layers before export. This same class of issue is noted in `intro2/Intro/` as well.

---

## Connection to the Season 0 Catalog

The `video/` subfolders map to Season 0 outputs documented in `media/videos.md`:

| Season 0 Output | Production Folder |
|---|---|
| `intro.mp4` (X01) | `intro/` |
| `intro2.mp4` | `intro2/` |
| `buybot.mp4` | `buybot/` |
| `chiropractor.mp4` (X08) | `chiropractor/` |
| `bar.mp4` / `wizardclub` content | `wizardclub/` |
| Sparta-format content | `sparta/` |
| JFK-themed content | `jfk/` |
| Parliament/NYC content | `parliament/` |
| Short-form episodes | `shorts/1/`, `shorts/2/`, `shorts/10/` |
| Banner asset | `banner/` |

Some Season 0 videos (dance.mp4, living.mp4, reservoir.mp4) map to folders not fully covered here — the production workspace extends into the `spineCharacters/` directories for Spine-native exports.
