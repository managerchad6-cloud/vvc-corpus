# Media — Asset Vault

This folder is the physical inventory of all VVC media assets stored in ContentBuilder. It is not the content deployment framework — that lives in [`content/`](../content/README.md). This is what exists in the can, organized for navigation and reference.

**ContentBuilder path:** `C:\Users\Money Getting Mfucka\Dev\vvc\ContentBuilder`

---

## What's Here

| File | What it contains |
|---|---|
| [`videos.md`](./videos.md) | Full video catalog: Season 0 (18 classified) + unclassified clips + raw captures. Cross-references deployment IDs from `content/production.md`. |
| [`memes.md`](./memes.md) | Meme Factory catalog (34 assets) and Author Memes (10 community-sourced assets). Full filename list with thematic groupings. |
| [`stills.md`](./stills.md) | Illustrated still series (175 numbered PNGs with scene descriptions) and named character reference images. |
| [`thumbnails.md`](./thumbnails.md) | Website gallery mapping: 12 video/thumbnail pairs from the live site, gallery layout, and videos not yet in the gallery. |

---

## Asset Summary

| Type | Count | Location in ContentBuilder |
|---|---|---|
| Videos | 24 files (21 MP4 + 3 MOV) | `video/` |
| Meme Factory images | 34 files | `Meme Factory/` |
| Author Memes | 10 files | `Author Memes/` |
| Illustrated stills | 175 numbered PNGs | `image/` (root) |
| Character reference images | 17 named JPGs | `image/` (root) |
| PNG subfolder assets | Variable | `image/png/` |

---

## Relationship to `content/`

`content/production.md` defines how assets are classified, packaged, and deployed (Season 0 framework, content classes, ID schema, publish gate).

This folder records what physically exists. When deploying, cross-reference both: confirm the asset is present here before assigning a canonical ID and deploying via the production framework.

---

## Hard Constraints

- Do not add unclassified content to active distribution without assigning a canonical ID per the naming schema in `content/production.md`
- Author Memes are community-sourced — they are reference material, not canonical VVC output. Do not distribute as first-party content without review
- The three raw `.mov` captures are unprocessed source files, not distribution-ready assets
