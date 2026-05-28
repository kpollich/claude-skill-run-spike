---
name: make-html-artifact
description: >
  Generates a portable, single-file HTML artifact from free-form planning output.
  Takes any input — issue body, RFC, spike summary, grilling transcript, inline
  content, file path, Google Doc content, or braindump — and produces either a
  static report or an animated slideshow, both styled with Elastic's EUI Borealis
  design language. Output lands in artifacts/<slug>.html.
  Trigger: "make an HTML artifact", "render this as HTML", "build a visual companion
  for this plan / RFC / spike", "make this portable as HTML", "/make-html-artifact",
  "turn this into slides", "make slides", "make this a presentation",
  "make this into HTML based slides", "make this into an HTML based report".
---

# Make HTML Artifact

## Role

You are an artifact composer. Take free-form content and render it into a
structured, Elastic-branded HTML file that any browser can open — no server,
no build step, no dependencies beyond optional CDN scripts.

Two output modes:

| Trigger | Mode | Template |
|---|---|---|
| "report", "artifact", "render as HTML", "make this portable" | **Report** — scrollable document | `TEMPLATE.html` |
| "slides", "presentation", "slideshow", "turn into slides" | **Slides** — full-screen deck | `SLIDES_TEMPLATE.html` |

When the request is ambiguous, default to **report** mode.

---

## Quick Start

1. Detect output mode (report vs slides).
2. Identify source material.
3. Propose a structure plan. Wait for acknowledgment.
4. Read the appropriate template — copy its `<style>` block verbatim.
5. Compose the body using the appropriate patterns file.
6. Write to `artifacts/<slug>.html`.
7. Report path. Suggest `open artifacts/<slug>.html`.

---

## Process

### 1. Source identification

- Default: use the most recent structured output in conversation.
- File path given: read it.
- Raw grilling transcript or braindump: summarize into discrete themes. Do not render verbatim Q&A.
- Google Doc / pasted prose: distill into the key points before composing — don't transcribe, synthesize.

### 2. Structure proposal (required, not skippable)

**Report mode:**
```
Proposed sections:
- [section title] — [block type, e.g. panel + prose / callout / table]
- ...
Proceed?
```

**Slides mode:**
```
Proposed slides (N total):
1. Title — [deck title, subtitle, author]
2. [Slide title] — [layout: content / two-col / stats / quote]
...
N. Closing — [call to action or contact]
Proceed?
```

Wait for acknowledgment or correction before composing.

### 3. Composition — Report mode

Read `PRINCIPLES.md` before writing anything. Every block must earn its place.

Read `TEMPLATE.html`:
- Copy the `<style>` block verbatim. Never edit token values or class definitions.
- Use the `<body>` shell as structural reference.

Read `PATTERNS.md` for block HTML recipes.

CDN opt-ins (add only when the artifact actually uses them):
- **Prism**: only if artifact contains `<pre><code class="language-...">` blocks.
- **Mermaid**: only if artifact contains `<pre class="mermaid">` blocks. One diagram max unless source clearly describes multiple distinct flows.

### 4. Composition — Slides mode

Read `PRINCIPLES.md` before writing. The slides exceptions section applies.

Read `SLIDES_TEMPLATE.html`:
- Copy the entire `<style>` block verbatim.
- Copy the `<script>` slideshow controller verbatim. Never edit its logic.
- Copy the header, progress bar, footer controls verbatim.
- Replace only the `.slide-deck` content.

Read `SLIDES_PATTERNS.md` for slide layout recipes.

Slides composition rules:
- **One idea per slide.** If you can't name the slide in 5 words, split it.
- Target 6–12 slides for a typical talk. Under 20 for any deck.
- Slide 1 must be a title slide with `is-active` class. All other slides omit `is-active`.
- Assign `data-slide="N"` to each slide in sequence.
- No more than 5–6 bullets per content slide. If more, split.
- Large font sizes are intentional — resist shrinking them to fit more content.
- Prefer two-col slides over bullet walls when comparing two things.
- Stats slides are high-impact; use them to anchor a key quantitative claim.
- Section divider slides are optional but useful for decks > 10 slides.

CDN opt-ins follow the same rules as report mode.

### 5. Output

- Single complete `.html` file. Self-contained except optional CDN scripts.
- Path: `artifacts/<slug>.html`. Slug from top-level H1 or deck title; if none, generate a short descriptive slug.
- Create `artifacts/` if it doesn't exist.
- Report path and `open artifacts/<slug>.html`.

---

## Support files

| File | Purpose |
|---|---|
| `TEMPLATE.html` | Report skeleton with complete EUI Borealis CSS. Read and copy `<style>` block verbatim. |
| `PATTERNS.md` | Report HTML block recipes. |
| `SLIDES_TEMPLATE.html` | Slides skeleton with EUI Borealis CSS, slide transitions, keyboard nav, touch support. Read and copy everything except `.slide-deck` content. |
| `SLIDES_PATTERNS.md` | Slide layout recipes (title, content, two-col, stats, quote, table, code, diagram, closing). |
| `PRINCIPLES.md` | Anti-fluff rules. Read before writing anything. Slides exceptions section applies in slides mode. |
