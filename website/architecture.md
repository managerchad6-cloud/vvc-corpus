# Website Architecture

## Stack

- **Vanilla HTML/JS** — single file (`index.html`, 4,366 lines), no framework
- **CSS**: `main.css`, `rainmaker.css`, `glitch-effect.css`
- **External dependencies**: jQuery, Lodash, Masonry, Splide.js, Three.js, FontAwesome, Slick (partially)
- **Custom utilities**: `scroll-progress-timeline.js` (debug overlay), `scroll-cue.js` (scroll indicator)
- **Image formats**: `.svg`, `.webp`, `.png`

## Two Scroll Trackers

The site runs two independent scroll-driven animation systems simultaneously:

### 1. `heroScrollSection` (progress 0.0 → 1.0)
The main creation myth sequence. Controls: the wizard sprites, screen overlays, Flower of Life circles, Yin-Yang, Gad/Gizzard icons, starfield, Eye of Ra, Zad speech bubbles.

**40+ discrete progress ranges**, each a self-contained animation state.

### 2. `charactersContainer` (progress 0.0 → 1.0)
The archetypal battle sequence. Runs as the sticky characters section passes over the lore sections. Controls: background color, character positions, emotion variant images, yin-yang effect, archetype titles, versus graphic.

### 3. `gizzardCave` (progress 0.0 → 1.0, independent)
A separate parallax section that intercepts scroll handling when active (rect.top ≤ 0 && rect.bottom ≥ window.innerHeight). Controls the Gizzard reveal sequence. While active, the main `handleScroll` function is blocked.

## Key Animation Systems

### Flower of Life
8 circle divs (`circle` through `circle8`), each animated by CSS transform/opacity driven by scroll position. The circles expand from center and move to their sacred geometry positions following hexagonal packing mathematics (using `Math.sqrt(3)/2` for vertical offset). Assembly sequence: center → right → left → top-right → top-left → bottom-left → bottom → full ring.

### Yin-Yang Spin
`requestAnimationFrame` loop. Runs via `startYinYang()` / `stopYinYang()`. Rotation: -30° to +270° (300° swing over 4s cycle). Two orbiting dot images (`smallImage1` = Gad, `smallImage2` = Gizzard) orbit at 25% radius from center, positioned via trigonometry. Stops gracefully by rotating clockwise back to -30°.

### Glitch Effect
CSS class-based. Three phases: `shake-light`, `shake-medium`, `shake-strong` applied to both the wizard and the `heroScrollSection` background. Glitch image transitions between `screenzad.webp` and `screenzad_eye.webp`.

### Typewriter Effect
`typeText(element, text, ordinal, speed=28)` — interval-based character-by-character write. Guards against re-triggering via `element.dataset.lastOrdinal`. Speed: 28ms per character.

### Starfields
Two Three.js canvases (`starfield`, `starfield2`). 2000 particles each, slow rotation (x: 0.0005, y: 0.001 rad/frame). `starfield2` has sticky positioning logic that pins it to parent when spanning viewport.

### Character Frame Animation
The dance sequence in the Chad section: 62 frames (`images/dance/stroke/100.webp` → `161.webp`) at 12fps, ping-pong (forward then reverse). Separate `setInterval` loop.

### Wizard Hand Sprites
Two hand states alternating on scroll: `herowizzard_hand_scroll_1.svg` / `herowizzard_hand_scroll_2.svg`. During cursor animation: `herowizzard_hand.svg`.

### Meme Gallery
Live Reddit feed via Splide.js carousel. Timeframe selector (week/month/year/all). Meme list populated into `#memeList` ul dynamically.

### Levitation
CSS `animate()` API. Applied to `.zadshow` (5% height, 4s) and `.chadProfessor` (5% height, 3s). Infinite ease-in-out, appends translateY to existing transform chain.

## Navigation

- **Arrow left/right** buttons: navigate between scroll breakpoints within the active section
- Breakpoints defined per section in `SECTIONS` array — normalized 0→1 values
- Special slow-scroll for two transitions (0.92→0.96 at 447ms, 0.70→0.86 at 2147ms)
- Header hides on scroll-down / shows on scroll-up once past `#memeOrigin`

## Scroll Cue
Custom utility (`scroll-cue.js`). Accent color: `#00e0a4`. Thickness: 3px. Bottom margin: 88px.

## Smoke Animation
59-frame SVG smoke loop on the wizard (`heroWizzard_smoke`). Driven by frame counter modulo.

## Load Sequence
1. Loader screen with yin-yang spinner (logo_virgin.svg + logo_chad.svg orbiting)
2. Fake progress bar fills to 95% at random intervals
3. On `window.load`: fills to 100%, hides loader after 500ms delay

## File Structure (relevant)
```
BSC (SOL)/
├── index.html            ← entire site
├── css/
│   ├── main.css
│   ├── rainmaker.css
│   └── glitch-effect.css
├── js/
│   ├── scroll-progress-timeline.js
│   └── scroll-cue.js
├── images/
│   ├── hero_wizzard/full_size/   ← wizard sprites
│   ├── dance/stroke/             ← 62-frame Chad dance
│   ├── smoke/                    ← 59-frame smoke SVGs
│   ├── gad.webp, gizzard.webp    ← Flower of Life dot images
│   ├── yinyang.webp, yinyang_base.svg
│   ├── chad.svg, virgin.svg      ← base character vectors
│   ├── chad_e1.webp → chad_e9.webp  ← emotion variants
│   ├── virgin_e1.webp → virgin_e9.webp
│   ├── chad_bw.webp, virgin_bw.webp ← original b&w
│   ├── Zad.webp                  ← Zad character
│   └── eyeofra.svg
└── gallery/
    ├── capital.mp4, capital.jpg
    └── [10 video clips + thumbnails]
```
