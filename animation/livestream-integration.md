# Livestream Integration — Animation in the Broadcast System

The livestream uses the same decomposition principles as ACA and Spine — layered parts, phoneme-based lip sync, blink swapping — but implemented as a static PNG compositor rather than a running skeletal engine. This was the right MVP decision: prove the character interaction system, the AI dialogue, and the real-time reaction loop first. Body movement is Phase 2.

---

## Current MVP Architecture

### What's Running

The livestream characters are built from **pre-exported PNG layers**, composited in real time by the animation server. Every layer is a full 4K canvas (3840×2160) with the character part in its correct position and everything else transparent. Layering these PNGs in z-order produces the full character on screen.

**Asset path:** `LiveStream/exported-layers/`
**Total:** 82 files, 62MB
**Format:** PNG, 3840×2160, transparent background

### Layer Structure

```
Background layers
  Background.jpeg / Background.png
  Lighting: Day_Light / Night_Light / No_Light
  LED effects and emission layers

Fire effects (looped)
  Fire_1 through Fire_5
  Fire_Reflection_1 through Fire_Reflection_5

Set props
  TV.png, Table.png, Laptop (Portatil.png)
  Pillow.png, Wheel.png, Poster.png
  Keys.png, Bills_.png, Chad_Sculpture.png
  Lamborghini_.png, Wizard_.png, Virgin_ID.png

Virgin character layers
  static/            — base body, static pose
  blink/             — eye-closed overlay
  mouth/             — 10 phoneme PNGs (A–H, SMILE, SURPRISE)

Chad character layers
  static/            — base body, static pose
  blink/             — eye-closed overlay
  mouth/             — 10 phoneme PNGs (A–H, SMILE, SURPRISE)
```

### Manifest.json

`exported-layers/manifest.json` (20KB) is the compositor's instruction set. It defines:

- **61 total layers** with explicit z-index ordering
- **Layer types:** `static`, `blink`, `mouth`
- **Character attribution:** each layer tagged `"character": "virgin"` or `"character": "chad"`
- **Opacity metadata:** base opacity values for blending
- **Phoneme mapping:** A through H + SMILE + SURPRISE per character

The animation server reads the manifest to know which layers exist, what type each is, and in what order to render them. At runtime, it swaps between the static layer and blink/mouth variants based on the current animation state.

### What the MVP Animates

| Feature | How it works |
|---|---|
| **Lip sync** | TTS phoneme output from ElevenLabs is mapped to phoneme categories → corresponding mouth PNG is made visible → swapped frame by frame during speech |
| **Blink** | Timer-based random blink events → static eye layer replaced by blink overlay → held for ~150ms → returned to static |
| **Gaze control** | Eyes track defined gaze targets (the other character, the chat, forward) — implemented as eye position variants within the static layer set or as separate eye layers |
| **Expression changes** | Discrete swaps between expression variants within the static layer — not smooth transitions |

### What the MVP Does Not Animate

- Body movement — no arm raises, head turns, torso lean, walking
- Smooth transitions between poses — no interpolation between states
- Character-to-character interaction — no reaching, pointing, reacting physically
- Camera or perspective movement

The characters in the current livestream are essentially portrait-mode busts with animated faces. The body is a static image.

---

## Why This Was the Right First Step

The MVP's goal was not animation quality — it was system validation. Does the AI dialogue generation work? Does the phoneme pipeline sync speech to mouth shapes? Do characters respond to viewer input in real time? Does the overall show loop without breaking?

All of those were proven with the current architecture. The animation layer is intentionally thin. Adding a full Spine runtime to the system before the dialogue and interaction systems were stable would have made debugging impossible.

---

## Phase 2 — Full Body Movement

The next version of the livestream replaces the static PNG compositor with a real Spine 2D runtime. The Spine rigs already exist for both Chad and Virgin (`spineCharacters/chad/`, `spineCharacters/virgin/`). The work is integration, not re-rigging.

### What Changes

**Runtime:** The animation server loads the Spine `.json` skeleton and atlas instead of flat PNGs. The Spine runtime handles layer ordering, bone transforms, and attachment swapping natively.

**Lip sync:** Same phoneme system. The phoneme output from TTS still drives mouth attachment swaps — but now via Spine's slot/attachment API instead of direct PNG swapping.

**Body movement:** Animations defined in Spine (idle cycles, reaction poses, gestures, dance sequences) can be triggered programmatically. The Director or the dialogue system can call specific animations in response to content:
- Price pump detected → trigger Chad hype animation
- Virgin is speaking → trigger Virgin nervous idle
- Meme reaction segment → trigger character look-at-screen pose
- Hype segment → trigger both characters going unhinged

**Interaction:** With Spine's IK (inverse kinematics) and bone control, characters can turn toward each other, point at the screen, react physically to the other's dialogue.

### The Existing Spine Assets

| Asset | Relevance to Phase 2 |
|---|---|
| `spineCharacters/chad/chad.spine` + `chad.json` | Chad's full skeleton, ready to load |
| `spineCharacters/virgin/virgin.spine` + `virgin.json` | Virgin's full skeleton, ready to load. Dance animation already built. |
| All phoneme PNGs in `images/` | Same phoneme set — drop-in compatible |
| `dance_000_000` through `dance_000_044` (Virgin) | 45-frame dance sequence, reusable for reaction moments |
| `jump_000_000` through `jump_000_049` (Wizard) | 50-frame jump sequence for Wizard appearances |

### What Needs Building

- Spine runtime integration into the Node.js animation server
- Idle loop animations for both characters (currently missing — Spine has dance but no ambient idle)
- Reaction animation set: 8–12 short animations per character triggered by segment type
- Transition logic: how the system moves from one animation state to another without jarring cuts
- Gaze direction system: Spine-native eye bone control replacing the current layer-swap approach

---

## The Continuity Across All Tools

The same design principle has run through every version of the animation system:

| Tool | Lip Sync Method | Body |
|---|---|---|
| Adobe Character Animator | Audio-analyzed phoneme → mouth layer swap (automatic) | Webcam-tracked puppet (real-time) |
| Spine 2D | Keyframed attachment swap (manual) | Bone-driven skeletal animation |
| Livestream MVP | TTS phoneme map → PNG layer swap (programmatic) | Static PNG (no movement) |
| Livestream v2 (planned) | TTS phoneme map → Spine attachment swap (programmatic) | Spine skeleton animations (full body) |

The progression is a straight line: the same core technique, at increasing levels of control and expressiveness.
