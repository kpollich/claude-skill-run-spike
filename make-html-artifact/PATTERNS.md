# HTML Block Patterns

Quick reference for composing artifact body content.
Each block: when to use it + minimal HTML. Copy and adapt.

---

## Panel

Use for discrete sections that benefit from visual grouping (e.g. a proposal, a POC description, an option in a tradeoff comparison). Add `--border` by default; `--shadow` only for prominent standalone cards.

```html
<div class="eui-panel eui-panel--border">
  <h3 class="eui-title-xs">Panel heading</h3>
  <div class="eui-spacer-s"></div>
  <p>Panel content.</p>
</div>
```

Semantic color variants (background tinted to color):
```html
<div class="eui-panel eui-panel--primary eui-panel--border"> <!-- blue tint -->
<div class="eui-panel eui-panel--success eui-panel--border"> <!-- green tint -->
<div class="eui-panel eui-panel--warning eui-panel--border"> <!-- yellow tint -->
<div class="eui-panel eui-panel--danger  eui-panel--border"> <!-- red tint -->
<div class="eui-panel eui-panel--subdued eui-panel--border"> <!-- neutral -->
```

---

## Callout

Use for open questions (info), risks (warning/danger), notes/context (success, info). Not for prose sections.

```html
<div class="eui-callout eui-callout--info">
  <div class="eui-callout-title">Open Question</div>
  <p>Should we gate behind the existing feature flag or ship directly?</p>
</div>

<div class="eui-callout eui-callout--warning">
  <div class="eui-callout-title">Risk</div>
  <p>Backfill migration touches 50M rows. Needs runbook and rollback plan.</p>
</div>

<div class="eui-callout eui-callout--danger">
  <div class="eui-callout-title">Blocker</div>
  <p>Legal sign-off required before shipping. Owner: @alice</p>
</div>

<div class="eui-callout eui-callout--success">
  <div class="eui-callout-title">Decision Made</div>
  <p>Using the existing auth middleware. No new deps.</p>
</div>
```

---

## Badge

Use for status labels, categories, severity. Inline with text or in table cells.

```html
<span class="eui-badge eui-badge--primary">In Progress</span>
<span class="eui-badge eui-badge--success">Done</span>
<span class="eui-badge eui-badge--warning">Needs Review</span>
<span class="eui-badge eui-badge--danger">Blocked</span>
<span class="eui-badge eui-badge--neutral">Backlog</span>
```

---

## Stat

Use for a small number of key metrics. Group in a flex row.

```html
<div class="eui-flex-group">
  <div class="eui-flex-item">
    <div class="eui-stat">
      <span class="eui-stat-number">~2 weeks</span>
      <span class="eui-stat-label">POC Timeline</span>
      <span class="eui-stat-description">Vertical slice, single engineer</span>
    </div>
  </div>
  <div class="eui-flex-item">
    <div class="eui-stat">
      <span class="eui-stat-number">3</span>
      <span class="eui-stat-label">Open Questions</span>
    </div>
  </div>
</div>
```

---

## Steps

Use for ordered processes — acceptance criteria, POC phases, runbook steps.

```html
<ol class="eui-steps">
  <li class="eui-step">
    <span class="eui-step-number">1</span>
    <div class="eui-step-content">
      <div class="eui-step-title">Scaffold the integration</div>
      <p>Stand up the agent package with a working local data stream.</p>
    </div>
  </li>
  <li class="eui-step">
    <span class="eui-step-number">2</span>
    <div class="eui-step-content">
      <div class="eui-step-title">Validate metrics in Kibana</div>
      <p>Confirm transforms render in the expected dashboards.</p>
    </div>
  </li>
</ol>
```

---

## Table

Use for milestones, decision matrices, tradeoff comparisons, risk/impact grids.

```html
<table class="eui-table">
  <thead>
    <tr>
      <th>Milestone</th>
      <th>Owner</th>
      <th>Target</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Agent scaffold complete</td>
      <td>@alice</td>
      <td>2026-06-01</td>
      <td><span class="eui-badge eui-badge--success">Done</span></td>
    </tr>
    <tr>
      <td>Performance validation</td>
      <td>@bob</td>
      <td>2026-06-15</td>
      <td><span class="eui-badge eui-badge--warning">In Progress</span></td>
    </tr>
  </tbody>
</table>
```

---

## Flex Group (side-by-side layout)

Use for two-option tradeoff comparisons, stat rows, or horizontally grouped panels.

```html
<div class="eui-flex-group">
  <div class="eui-flex-item">
    <div class="eui-panel eui-panel--border">
      <h4 class="eui-title-xxs">Option A</h4>
      <div class="eui-spacer-xs"></div>
      <p>Description of option A and its tradeoffs.</p>
    </div>
  </div>
  <div class="eui-flex-item">
    <div class="eui-panel eui-panel--border">
      <h4 class="eui-title-xxs">Option B</h4>
      <div class="eui-spacer-xs"></div>
      <p>Description of option B and its tradeoffs.</p>
    </div>
  </div>
</div>
```

---

## Collapsible

Use for long supporting context that's important but not primary reading: alternatives considered, raw transcript excerpts, appendix material.

```html
<details class="eui-collapsible">
  <summary>Alternatives Considered</summary>
  <div class="eui-collapsible-body">
    <p>We evaluated approach X, but dismissed it because Y.</p>
    <p>Approach Z was considered but deprioritized due to Z.</p>
  </div>
</details>
```

---

## Code Block (Prism)

Use when the source contains actual code, config, queries, or command-line examples.
Specify the language in `class="language-..."` for syntax highlighting.
**Include the Prism CDN scripts when any code block is present.**

```html
<pre><code class="language-yaml">
integrations:
  - name: nginx
    type: logfile
    streams:
      - paths: [/var/log/nginx/*.log]
</code></pre>

<pre><code class="language-bash">
fleet-server -c /etc/fleet-server/config.yml
</code></pre>
```

Common language identifiers: `bash`, `yaml`, `json`, `typescript`, `javascript`,
`python`, `go`, `sql`, `dockerfile`, `toml`, `diff`.

---

## Mermaid Diagram (opt-in)

Use ONLY when the content describes a clear flow, sequence, or architecture with
distinct nodes. Keep diagrams to ≤ 12 nodes. One diagram per artifact unless
the source explicitly has multiple distinct flows.

**Include the Mermaid CDN scripts when any diagram is present.**

```html
<!-- Flowchart: POC phases or architecture components -->
<pre class="mermaid">
flowchart LR
    A[Fleet Server] --> B[Elastic Agent]
    B --> C[Integration Package]
    C --> D[Elasticsearch]
    D --> E[Kibana Dashboard]
</pre>

<!-- Sequence diagram: request flow -->
<pre class="mermaid">
sequenceDiagram
    participant Client
    participant API
    participant Auth
    Client->>API: POST /enroll
    API->>Auth: validate token
    Auth-->>API: ok
    API-->>Client: 200 agent-id
</pre>
```

---

## Section Structure (bare prose)

Most sections don't need a special block. Plain headings + paragraphs are correct.

```html
<h2>Problem Statement</h2>
<p>
  Fleet currently has no mechanism to automatically de-provision agents that
  have been unreachable for more than 30 days. Operations teams must manually
  identify and remove stale agents, which takes ~2 hours per quarter per cluster.
</p>

<h2>Goal</h2>
<p>
  Automated stale-agent detection and de-provisioning, configurable per policy,
  with a dry-run mode and audit log.
</p>
```

---

## Horizontal Rule + Spacers

Use `<hr class="eui-hr">` to separate major sections. Use spacers to control vertical rhythm.

```html
<hr class="eui-hr">

<div class="eui-spacer-m"></div>
```

---

# Additive components

These are not in the verbatim `TEMPLATE.html` style block. Do not edit that block.
Add a single extra `<style>` block immediately after it, and paste the CSS for whichever
of these you use. The HTML then references the classes.

---

## Inline Icon

Use to label a recurring concept (a section, decision, workstream, stat). Feather-style
line icons. `stroke: currentColor` so it inherits text color. Never emoji, never images.

```css
.ico {
  width: 18px; height: 18px; vertical-align: -3px; margin-right: 7px; flex: 0 0 auto;
  stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round;
}
h2 .ico { width: 24px; height: 24px; vertical-align: -4px; color: var(--eui-color-primary); }
```

```html
<div class="eui-callout-title">
  <svg class="ico" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
  Two-layer auth
</div>
```

A few reliable 24x24 paths: lock `rect x=3 y=11 w=18 h=11 rx=2 + path M7 11V7a5 5 0 0 1 10 0v4`,
home `M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z`, layers `M12 2 2 7l10 5 10-5z`,
flag `M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z`, calendar
`rect x=3 y=4 w=18 h=18 rx=2 + path M16 2v4M8 2v4M3 10h18`.

---

## Stat Card

Use for a small row of headline counts. Icon + number + label, as bordered cards.
Prefer over bare `eui-stat` when the numbers open a deck or anchor a summary.

```css
.stat-card {
  flex: 1 1 0; min-width: 150px; text-align: center;
  padding: var(--eui-size-l) var(--eui-size-m);
  display: flex; flex-direction: column; align-items: center; gap: var(--eui-size-xs);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}
.stat-card:hover { transform: translateY(-3px); border-color: var(--eui-color-primary); box-shadow: var(--eui-shadow-s); }
.stat-card .ico-lg {
  width: 30px; height: 30px; stroke: var(--eui-color-primary); fill: none;
  stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; margin-bottom: var(--eui-size-xs);
}
.stat-card .eui-stat-number {
  background: linear-gradient(90deg, var(--eui-color-primary), var(--eui-color-accent-secondary));
  -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
}
```

```html
<div class="eui-flex-group">
  <div class="eui-panel eui-panel--border stat-card">
    <svg class="ico-lg" viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>
    <span class="eui-stat-number">3</span><span class="eui-stat-label">Days</span>
  </div>
  <!-- repeat per stat -->
</div>
```

The hover lift counts as animation - only use it in `slides` mode or when animation
is otherwise unlocked. In `report` mode, drop the `:hover` and `transition` lines.

---

## Equal-height Card Grid (legacy flex variant)

Kept for compatibility with older artifacts. **For new work, use the Uniform Grid pattern
below** - CSS Grid gives true uniform widths without the flex-wrap quirks.

```css
.card-grid { display: flex; gap: var(--eui-size-m); flex-wrap: wrap; }
.card-grid > .eui-flex-item { display: flex; }
.card-grid .eui-callout, .card-grid .eui-panel { margin: 0; width: 100%; }
```

```html
<div class="card-grid">
  <div class="eui-flex-item"><div class="eui-callout eui-callout--success">...</div></div>
  <div class="eui-flex-item"><div class="eui-callout eui-callout--success">...</div></div>
</div>
```

Put one `card-grid` per row and separate rows with a spacer, rather than letting many
cards wrap inside a single grid (wrapping breaks the equal-height effect across rows).

---

## Uniform Grid (CSS Grid - prefer this)

Use whenever you have N evenly weighted items in a row. Unlike the flex `card-grid`, this
gives **true uniform widths** - cards never grow/shrink to different sizes based on
content, and they break cleanly to one column on narrow screens.

```css
.grid-2, .grid-3, .grid-4 { display: grid; gap: var(--eui-size-l); align-items: stretch; }
.grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.grid-4 { grid-template-columns: repeat(4, minmax(0, 1fr)); gap: var(--eui-size); }
@media (max-width: 760px) { .grid-2, .grid-3, .grid-4 { grid-template-columns: 1fr; } }
.grid-2 > *, .grid-3 > *, .grid-4 > * { min-width: 0; }
```

```html
<div class="grid-3">
  <div class="concept-card"> ... </div>
  <div class="concept-card"> ... </div>
  <div class="concept-card"> ... </div>
</div>
```

Pick `grid-N` to match the number of items. `grid-2` for paired comparisons. `grid-3` for
trios of decisions / pillars / reassurances. `grid-4` for short-content cards (4
definitions, 4 quick facts). Don't use `grid-3` with two items - center them in `grid-2`
instead.

---

## Concept Card

Use as the default card for slides that present a row of related items: decisions,
reassurances, mental-model parts, workstreams, open questions. Cleaner than a callout-
with-icon-in-title: an icon-squircle on top, an optional eyebrow, a tight title, a
one-sentence body.

```css
.concept-card {
  display: flex; flex-direction: column; align-items: flex-start;
  background: var(--eui-panel-plain);
  border: 1px solid var(--eui-border-color);
  border-radius: var(--eui-border-radius);
  padding: var(--eui-size-l);
  height: 100%;
  transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}
.concept-card:hover { transform: translateY(-2px); box-shadow: var(--eui-shadow-s); border-color: var(--eui-border-plain); }
.concept-card h4 { margin-bottom: var(--eui-size-xs); color: var(--eui-color-title); }
.concept-card p { font-size: 15px; line-height: 1.55; color: var(--eui-color-text-subdued); margin-bottom: 0; }
.concept-card .concept-meta {
  font-size: 12px; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase;
  color: var(--eui-color-text-subdued); margin-bottom: var(--eui-size-xs);
}

.icon-stack {
  width: 44px; height: 44px; border-radius: 10px;
  display: inline-flex; align-items: center; justify-content: center;
  margin-bottom: var(--eui-size);
}
.icon-stack svg { width: 24px; height: 24px; stroke: currentColor; fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
.icon-stack--primary   { background: var(--eui-panel-primary); color: var(--eui-color-primary); }
.icon-stack--success   { background: var(--eui-panel-success); color: var(--eui-color-success); }
.icon-stack--accent    { background: var(--eui-panel-accent);  color: var(--eui-color-accent); }
.icon-stack--warning   { background: var(--eui-panel-warning); color: #B47A0C; }
.icon-stack--secondary { background: rgba(0,139,135,0.12);    color: var(--eui-color-accent-secondary); }
[data-theme="dark"] .icon-stack--secondary { background: rgba(22,197,192,0.18); }
[data-theme="dark"] .icon-stack--warning   { color: #FCD883; }
```

```html
<div class="grid-3">
  <div class="concept-card">
    <div class="icon-stack icon-stack--primary">
      <svg viewBox="0 0 24 24"> ... </svg>
    </div>
    <span class="concept-meta">Locked</span>
    <h4>The data model</h4>
    <p>Source, Pipeline, Route, Destination. Canonical everywhere.</p>
  </div>
  <!-- next card: change icon-stack--* color -->
</div>
```

**Vary `icon-stack--*` across the cards in a row** - rotate through primary, accent,
success, warning, secondary. A row of all-primary icon stacks reads monotone; a varied
row reads warm and structured.

The `concept-meta` eyebrow is optional but useful as a status label ("Locked", "Open
question", "Architecture call", "Layer 1"). Keep `<h4>` to one short phrase and `<p>` to
one sentence - this card is a poster, not a paragraph.

Drop the `:hover` and `transition` lines in `report` mode (animation only).

---

## Hand-built Hero Illustration

Use on a deck cover or a section opener to convey the big-picture shape of the artifact
(data flow, before/after, system topology). One handcrafted inline SVG outperforms a
mermaid diagram for this - it can use brand colors and gradients without the mermaid
chrome.

```css
.hero-illustration { width: 100%; max-width: 720px; height: auto; display: block; }
```

```html
<svg class="hero-illustration" viewBox="0 0 720 220" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
  <defs>
    <linearGradient id="flowGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%"   stop-color="var(--eui-color-primary)" stop-opacity="0.25"/>
      <stop offset="55%"  stop-color="var(--eui-color-primary)"/>
      <stop offset="100%" stop-color="var(--eui-color-accent-secondary)"/>
    </linearGradient>
  </defs>
  <!-- sources on the left -->
  <circle cx="50" cy="60"  r="16" fill="var(--eui-color-primary)" opacity="0.85"/>
  <circle cx="40" cy="110" r="16" fill="var(--eui-color-primary)" opacity="0.7"/>
  <circle cx="50" cy="160" r="16" fill="var(--eui-color-primary)" opacity="0.55"/>
  <!-- converging lines into a hub -->
  <path d="M70 60 Q 200 60 300 110" stroke="url(#flowGrad)" stroke-width="2.5" fill="none"/>
  <!-- ... -->
</svg>
```

Use CSS custom properties (`var(--eui-color-primary)`) in `fill` and `stroke` so the
illustration follows the theme tokens. Keep it under 5KB of markup - if it's getting
fiddly, switch to mermaid.

---

## Progress Strip

Use to orient the reader within a known sequence (milestones, phases, steps of a journey).
Highlights the current item and dims the rest. Especially useful as a per-slide header
in a deck so the audience always knows where they are.

```css
.ms-strip { display: flex; align-items: stretch; gap: var(--eui-size-s); flex-wrap: wrap; }
.ms-node {
  flex: 1 1 0; min-width: 150px;
  border: 1px solid var(--eui-border-color); border-radius: var(--eui-border-radius);
  padding: 10px 14px; background: var(--eui-panel-subdued); opacity: 0.5;
  transition: opacity 0.3s ease, transform 0.3s ease, background 0.3s ease;
}
.ms-node .ms-tag { font-size: var(--eui-font-size-xs); font-weight: var(--eui-font-weight-bold); letter-spacing: 0.06em; text-transform: uppercase; color: var(--eui-color-text-subdued); }
.ms-node .ms-lbl { font-size: var(--eui-font-size-s); font-weight: var(--eui-font-weight-semibold); color: var(--eui-color-title); }
.ms-node.current { opacity: 1; background: var(--eui-panel-primary); border-color: var(--eui-color-primary); transform: translateY(-2px); }
.ms-node.current .ms-tag { color: var(--eui-color-text-primary); }
```

```html
<div class="ms-strip">
  <div class="ms-node current"><div class="ms-tag">M1</div><div class="ms-lbl">Managed core</div></div>
  <div class="ms-node"><div class="ms-tag">M2</div><div class="ms-lbl">More sources</div></div>
  <div class="ms-node"><div class="ms-tag">M3</div><div class="ms-lbl">Edge</div></div>
</div>
```

In `report` mode, drop the `transition` and the `translateY` lift; keep the
opacity/background distinction for the current item (that is layout, not animation).
