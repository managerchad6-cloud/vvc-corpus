# Website Visual Identity

The website is the definitive visual reference for the project. Any design decision not explicitly documented elsewhere should be resolved by inspecting the site.

## Color Palette

| Role | Value |
|------|-------|
| Background — deep (mythos/creation) | `#203d35` (dark forest green) |
| Background — light (characters/archetype) | `#ACD7DD` (teal) |
| Scroll cue accent | `#00e0a4` (bright mint) |
| Text | White |
| Footer/token section | Black |

The transition from `#203d35` → `#ACD7DD` happens in the `charactersContainer` as the archetypal battle begins. This color shift is the visual signal that the cosmic myth has become a human story.

## Typography

- **All caps display** — `hero__title_h1` class — used for section headers: "THE CHADIVERSE", "THE UNIVIRGIN", "THE ARCHETYPAL BATTLE", "THE OG MEME", "THE GALLERY"
- **Mixed-case with spans** — `hero__title` class — body narrative text. Key words wrapped in `<span>` tags for emphasis (rendered in accent color or bold)
- **Community text** — `community__text` — paragraph body, used for character descriptions and CTA copy
- No custom font specified; relies on system/loaded font stack from CSS

## Character Visuals

### Base Characters
- `chad.svg` / `virgin.svg` — primary vector art, used during most scroll states
- `chad_bw.webp` / `virgin_bw.webp` — original 4chan black & white versions, shown at the end of the archetype sequence (progress 0.90–1.0)

### Emotion Variants (9 states each)
Displayed during the final confrontation phase (charactersContainer 0.72 → 0.90):

| Sub-progress | Chad | Virgin |
|---|---|---|
| 0.0 → 0.1 | chad_e1.webp | virgin_e1.webp |
| 0.1 → 0.2 | chad_e2.webp | virgin_e2.webp |
| 0.2 → 0.3 | chad_e3.webp | virgin_e3.webp |
| 0.3 → 0.4 | chad_e4.webp | virgin_e4.webp |
| 0.4 → 0.5 | chad_e8.webp | virgin_e8.webp |
| 0.5 → 0.6 | chad_e5.webp | virgin_e5.webp |
| 0.6 → 0.7 | chad_e6.webp | virgin_e6.webp |
| 0.7 → 0.8 | chad_e7.webp | virgin_e7.webp |
| 0.8 → 0.9 | chad_e9.webp | virgin_e9.webp |
| 0.9 → 1.0 | chad_bw.webp | virgin_bw.webp |

Note: sequence is not e1–e9 in order — e8 is inserted at slot 5, and e5 follows it. This is intentional.

### Character Heights
- Base render height: **680px**
- At scroll peak (dominant character): **800px** (680 + 120px surge)
- Tablet/mobile: additional `scale()` transform applied on `transformOrigin: left/right bottom`

## Mythic Visuals

- **Eye of Ra** (`eyeofra.svg`) — appears during creation myth, fades as Flower of Life completes
- **Flower of Life** — 8 circles (`circle` divs), teal/outline stroke, 369px diameter each
- **Yin-Yang** (`yinyang.webp`) — appears when Gad and Gizzard are revealed; always shown at -30° initial rotation
- **Gad** (`gad.webp`) — small orbiting dot, represents positive creative force
- **Gizzard** (`gizzard.webp`) — small orbiting dot, represents negative destructive force
- **Zad** (`Zad.webp`) — the narrator demigod, displayed levitating (5% height, 4s loop)

## Section Aesthetics

### Intro / Creation Myth
Dark starfield background. Glitch effect on Zad's screen. Progressive screen shake. Sacred geometry circles in pale teal on dark. Eye of Ra in gold/amber. Monospace/typed speech text.

### The Chadiverse
Clouds, sky, sun (`sun.png` as Gad's domain visual). Gad's realm is bright, elevated, celestial.

### The Univirgin / GizzardCave
Dark cave aesthetic. Gizzard's domain is subterranean, shadow.

### Archetypes / Characters
Solid teal (#ACD7DD) background. Clean floor element. Left/right arrow navigation.

### Meme Theater
Theater seats image. Dark interior. Chad professor at lectern. Wizard head peeking from top.

### Gallery
Pure black background. Grid layout mixing portrait and landscape groups. Lightbox with click-to-play video.

### Tokenomics / Footer
Black. Token stats in clean card format. Footer with Virgin and Chad character illustrations flanking content.

## UI Elements

- **Community buttons** — pill-shaped CTAs in multiple color variants (red, red_1–5, gray)
- **Contract copy** — styled address block with SVG background + copy button
- **Arrow navigation** — fixed position left/right `webp` arrows for scroll-section jumping
- **Scroll cue** — bottom-center pulsing indicator, `#00e0a4` accent

## The Loader

Yin-yang spinner on black background:
- Outer ring: `yinyang_base.svg` spinning
- Inner halves: `logo_virgin.svg` + `logo_chad.svg` masked
- Progress bar fills 0% → 100% on page load
- Hides 500ms after full load

## What NOT to Do

- Do not use gradients where the site uses flat color
- Do not add animation easing that breaks from the established feel (ease-in-out for levitation, cubic-bezier for scroll transitions)
- Do not use fonts not present on the site
- Do not use light backgrounds in the creation myth section
- Do not render characters smaller than their established proportion hierarchy (Chad ≥ Virgin in scale when both present)
