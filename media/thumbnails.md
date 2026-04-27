# Thumbnails — Website Gallery Mapping

Video-to-thumbnail mapping as implemented in the website gallery (`BSC (SOL)/index.html`). Each gallery item pairs a `.jpg` thumbnail with its corresponding `.mp4` via a `data-video` attribute.

**Gallery asset path:** `BSC (SOL)/gallery/`

---

## Video / Thumbnail Map

| Title | Video | Thumbnail |
|---|---|---|
| $VVC Capital | `gallery/capital.mp4` | `gallery/capital.jpg` |
| College Dropout | `gallery/university.mp4` | `gallery/university.jpg` |
| It's All A RUG-azzi | `gallery/fugazzi.mp4` | `gallery/fugazzi.jpg` |
| Intro: Reservoir Degens | `gallery/reservoir.mp4` | `gallery/reservoir.jpg` |
| Wizard's Secret Strategy | `gallery/bar.mp4` | `gallery/bar.jpg` |
| Lambo Takeover | `gallery/lambo.mp4` | `gallery/lambo.jpg` |
| This Is Chad Season! | `gallery/sparta.mp4` | `gallery/sparta.jpg` |
| AI Girlfriend | `gallery/ai_love.mp4` | `gallery/ai_love.jpg` |
| JESUS CHROIST! | `gallery/jesuschroist.mp4` | `gallery/jesuschroist.jpg` |
| Tension Relief | `gallery/chiropractor.mp4` | `gallery/chiropractor.jpg` |
| Fear & Loathing In Solana | `gallery/vegas.mp4` | `gallery/vegas.jpg` |
| Chadly Sheen | `gallery/parliament.mp4` | `gallery/parliament.jpg` |

---

## Gallery Layout

The gallery renders in three rows, grouped by aspect ratio:

**Row 1:** portrait (`capital`) · portrait (`university`) · landscape group (`fugazzi` + `reservoir`)

**Row 2:** four portraits — `bar` · `lambo` · `sparta` · `ai_love`

**Row 3:** portrait (`jesuschroist`) · portrait (`chiropractor`) · landscape group (`vegas` + `parliament`)

Landscape pairs are wrapped in a `.gallery__group-wide` container. Portrait items sit directly as `.gallery__item`.

---

## Not in Gallery

These Season 0 videos exist in `ContentBuilder/video/` but are not currently shown in the website gallery:

| File | Season 0 ID | Title |
|---|---|---|
| `mythos.mp4` | S0E01 | Mythos: The Beginning |
| `matrix.mp4` | S0X01 | The Choice |
| `living.mp4` | S0D03 | What Do You Do For A Living? |
| `helicopter.mp4` | S0X04 | Helicopter |
| `dance.mp4` | S0X06 | Too Stiff To Let Go |
| `cfk.mp4` | S0X03 | Chad Kennedy |

One entry is commented out in the HTML (`vvc1.mp4`) — present in the source but not rendered.

---

## Notes

- Thumbnail filenames mirror their video filenames exactly (same stem, `.jpg` extension)
- The website uses a lightbox pattern: thumbnail displays on load, video loads on click
- `JESUSCHROIST.mp4` in ContentBuilder maps to `jesuschroist.mp4` in the gallery (lowercase)
