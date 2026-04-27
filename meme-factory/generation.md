# MemeFactory: Generation

## The Meme Format

MemeFactory generates Virgin vs Chad memes. This is a specific, fixed visual format from internet culture with a locked composition and a known visual language. The pipeline works because it respects these constraints exactly.

### What Is Locked (Never Changes)

- **Pose** — the Virgin hunches, the Chad stands broad. These poses are the entire joke structure.
- **Composition** — Virgin on the left, Chad on the right. Title text above each character. Callout labels with leader lines around each character.
- **Facial structure and proportions** — same base template in every meme
- **Background** — plain, flat, intentionally cheap-looking
- **Visual style** — ugly, flat, low-fidelity, meme-like. No polish, no gradients, no shading. This is intentional and load-bearing. A polished version would not read as a Virgin vs Chad meme.

The `base.png` file (427K) is the original Virgin vs Chad template from internet culture. It is the literal starting point for every Pass 1 generation.

### What Changes (The Reskin)

Pass 1 changes everything about the characters' appearance without changing their structure:

- Clothing — outfit, costume, uniform, gear
- Props — anything carried or held
- Accessories — hats, glasses, bags, weapons, tools
- Hair — length, style, color
- Skin tone — to match archetype if relevant
- Title text — "Virgin [X]" on the left, "Chad [Y]" on the right

The result looks like a new meme using the same template — which is exactly what it is.

### What Gets Added (The Annotation)

Pass 2 adds callout labels with leader lines. These are the descriptive text bubbles pointing to specific parts of each character.

- 5-8 labels per character
- Distributed around head, torso, and legs
- Each side (virgin/chad) stays within its half of the image
- Labels on the Virgin side mock or pathologize. Labels on the Chad side glorify or characterize.
- Leader lines connect each label to the relevant body part or feature

This is what makes the meme readable as social commentary — the labels do the comedic/argumentative work.

## The Two-Pass Pipeline in Detail

### Pass 1: Reskin

**Input to Gemini:** reskin_prompt (from generate_idea.py) + base.png
**Output:** PNG with reskinned characters, no labels yet

The reskin_prompt instructs Gemini to keep the composition, poses, and structure identical to the base template while redressing both characters. The goal is a meme that looks like it was made organically for this specific archetype pairing.

**Success criterion for Pass 1:** The image is recognizably Virgin vs Chad, with both characters clearly representing their respective archetypes in appearance, and the title text is correct.

### Pass 2: Annotation

**Input to Gemini:** annotation_prompt (from generate_idea.py or label injection) + Pass 1 PNG
**Output:** PNG with callout labels added, overwrites Pass 1 image

The annotation_prompt instructs Gemini to add specific text labels at specific positions, with leader lines. The labels are the most archetype-specific content — they encode the joke logic.

**Retries:** 3 attempts with a 2-second delay between each.

**Degradation behavior:** If Pass 2 fails all three retries, the Pass 1 image is kept. The meme is served without labels. This is a degraded but usable output — the reskinned characters are there, the title text is there, but the callout labels are missing. The caller receives this image normally; there is no error flag on the job to indicate degradation at the API level. Check ideas.json and the output PNG to distinguish Pass 1-only from Pass 2-complete outputs.

## Labels: Strict vs Raw vs Freestyle

The three generation endpoints differ primarily in how labels are handled.

### POST /generate (Strict)

Caller must provide:
- `virgin` — archetype name
- `chad` — archetype name
- `virgin_labels` — list of 1-12 label strings
- `chad_labels` — list of 1-12 label strings

GPT still generates `reskin_prompt` and `annotation_prompt`, but after generate_idea.py writes ideas.json, the caller's labels overwrite GPT's label choices. GPT's reskin work stays. Only the labels are replaced. This gives the caller full control over the annotation layer.

### POST /generate/raw (Relaxed)

Caller provides `virgin` and `chad`; labels are optional. If labels are provided, same injection logic applies. If labels are omitted, GPT's generated labels are used as-is.

### POST /generate/freestyle (LiveStream Path)

Caller provides a free-text description (e.g., "virgin programmer who uses tabs vs chad programmer who uses spaces"). MemeFactory parses the description to extract virgin/chad archetypes and any implied labels, then runs the full pipeline autonomously.

The `/parse` endpoint performs the same text extraction without triggering generation — useful for debugging what freestyle would extract from a given description.

## The context.json Prompt System

`context.json` (8.6K) contains prompt engineering constraints passed to generate_idea.py. It encodes:

- What the Virgin vs Chad format is
- What properties are locked vs changeable
- How to write reskin prompts that preserve template structure
- How to write annotation prompts that produce correctly positioned labels
- Style guidance (ugly, flat, meme-like — not polished)
- Spatial constraints (labels stay in their character's half)

This is the primary mechanism for keeping generations on-format. Drift in context.json or changes to its constraints are the most likely cause of off-format outputs (over-polished images, wrong composition, labels crossing sides).

## Content Policy

GPT-4o (used in generate_idea.py via OpenAI API) serves as the content filter. There is no explicit banned topics list in MemeFactory's own code. The LLM's own judgment handles edge cases. The format is fully open by design — the Virgin vs Chad template can accommodate any archetype pairing without needing category-specific rules.

If GPT refuses a generation, it will fail at the generate_idea.py step, and the job will be marked failed in memes.db. The caller receives a failed job status, not an error message explaining the refusal.

## base.png Provenance

`base.png` is the original Virgin vs Chad meme template — the same image that has circulated organically across internet culture for years. It is from the internet commons. No licensing concern. This is the community's template. Using it as the base for generation is consistent with how the format has always propagated — remixes of the template are the format.

## What Makes a Good Meme Description (for /freestyle)

The richer the archetype description, the better the output. Archetypes that have strong visual and behavioral associations produce better reskins and more specific labels.

Good: "virgin mall goth vs chad blacksmith" — clear visual anchors, obvious clothing/props, strong contrast
Good: "virgin indie film critic vs chad guy who only watches Marvel movies" — behavioral contrast, label-rich archetypes

Weak: "virgin bad person vs chad good person" — too abstract, no visual specifics for the reskin

The parse endpoint can be used to sanity-check what MemeFactory would extract from a description before committing to generation.
