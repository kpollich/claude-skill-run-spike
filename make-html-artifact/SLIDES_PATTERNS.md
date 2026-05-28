# Slide Layout Patterns

Quick reference for composing slideshow content.
Each pattern: when to use it + minimal HTML. Copy and adapt.
All patterns go inside `.slide-deck`. Each `.slide` is one screen.

---

## Title Slide

Use as slide 1. The cover page. One per deck.

```html
<div class="slide slide--title is-active" data-slide="1">
  <div class="slide-inner">
    <span class="slide-eyebrow">Elastic Observability · Ingest Team</span>
    <h1>Fleet Agent Lifecycle Automation</h1>
    <p class="slide-subtitle">A proposal for automated stale-agent detection and de-provisioning</p>
    <p class="slide-meta">Kyle Pollich · May 2026 · Engineering Review</p>
  </div>
</div>
```

---

## Section Divider Slide

Use between major topic groups. Acts as a chapter break.
Tinted background distinguishes it visually.

```html
<div class="slide slide--section" data-slide="N">
  <div class="slide-inner">
    <span class="slide-section-label">Part 2</span>
    <h2>The Proposed Solution</h2>
  </div>
</div>
```

---

## Content Slide (bullets)

Use for most informational slides. One main idea per slide.
Max 5-6 bullets. If you have more, split into two slides.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <span class="slide-label">Problem</span>
      <h2>Stale agents accumulate silently</h2>
    </div>
    <div class="slide-body">
      <ul>
        <li>Agents that go unreachable are never automatically removed</li>
        <li>Ops teams spend ~2 hours/quarter manually pruning per cluster</li>
        <li>No audit trail when agents are removed</li>
      </ul>
    </div>
  </div>
</div>
```

---

## Content Slide (prose)

Use when the content is a short paragraph rather than bullets.
Keep it to 3-4 sentences max. If it's longer, bullets serve better.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Why now?</h2>
    </div>
    <div class="slide-body">
      <p>
        Fleet's policy framework now supports per-policy configuration hooks,
        which gives us the leverage point we need to attach lifecycle rules
        without a schema migration. The upcoming 9.0 cycle is the right window.
      </p>
    </div>
  </div>
</div>
```

---

## Content Slide with Panel

Use when one item on the slide needs extra visual emphasis —
a key decision, a critical constraint, a recommended option.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Recommended approach</h2>
    </div>
    <div class="slide-body">
      <ul>
        <li>Agent marked <em>unreachable</em> after configurable TTL (default: 30 days)</li>
        <li>Dry-run mode before any destructive action</li>
      </ul>
      <div class="slide-panel slide-panel--primary">
        <div class="slide-panel-title">Design constraint</div>
        <p>De-provisioning is irreversible. The flow must require explicit operator confirmation.</p>
      </div>
    </div>
  </div>
</div>
```

---

## Content Slide with Callout

Use for open questions, risks, or key decisions inline with content.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Open questions</h2>
    </div>
    <div class="slide-body">
      <div class="slide-callout slide-callout--warning">
        <div class="slide-callout-title">Unresolved</div>
        <p>Should TTL be configurable at the policy level or the cluster level?</p>
      </div>
      <div class="slide-callout slide-callout--info">
        <div class="slide-callout-title">Needs legal review</div>
        <p>Audit log retention requirements may affect storage schema.</p>
      </div>
    </div>
  </div>
</div>
```

---

## Two-Column Slide

Use for tradeoff comparisons, option A vs B, before/after, problem/solution pairs.
Works best when both sides are roughly equal in density.

```html
<div class="slide slide--content slide--two-col" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Two approaches</h2>
    </div>
    <div class="slide-body">
      <div class="slide-cols">
        <div>
          <div class="slide-col-label">Option A — Policy-level TTL</div>
          <div class="slide-panel slide-panel--subdued">
            <ul>
              <li>Granular per-policy control</li>
              <li>Requires schema change</li>
              <li>More operator surface area</li>
            </ul>
          </div>
        </div>
        <div>
          <div class="slide-col-label">Option B — Cluster default</div>
          <div class="slide-panel slide-panel--subdued">
            <ul>
              <li>Single config point</li>
              <li>No schema change needed</li>
              <li>Less flexible for mixed workloads</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

---

## Stats Slide

Use to anchor a narrative with key numbers. 2-4 stats per slide.
The number must be meaningful on its own — don't use for vague estimates.

```html
<div class="slide slide--stats slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>By the numbers</h2>
    </div>
    <div class="slide-body">
      <div class="slide-stats-grid">
        <div>
          <div class="slide-stat-number">~30k</div>
          <div class="slide-stat-label">Active agents</div>
          <div class="slide-stat-note">Across all managed clusters</div>
        </div>
        <div>
          <div class="slide-stat-number">8%</div>
          <div class="slide-stat-label">Stale rate</div>
          <div class="slide-stat-note">Unreachable for 30+ days</div>
        </div>
        <div>
          <div class="slide-stat-number">2 hrs</div>
          <div class="slide-stat-label">Manual cleanup</div>
          <div class="slide-stat-note">Per cluster, per quarter</div>
        </div>
      </div>
    </div>
  </div>
</div>
```

---

## Quote / Emphasis Slide

Use to surface a key finding, a stakeholder quote, or a one-line
insight that deserves its own moment. No more than 2-3 lines.

```html
<div class="slide slide--quote" data-slide="N">
  <div class="slide-inner">
    <blockquote>
      "The system should never require a human to manually clean up state
      that it created itself."
    </blockquote>
    <p class="slide-attribution">— Design principle, Fleet charter</p>
  </div>
</div>
```

---

## Table Slide

Use for milestone lists, decision matrices, or risk/impact grids.
Keep tables to 4-5 rows max on a slide — more than that is unreadable.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Milestones</h2>
    </div>
    <div class="slide-body">
      <table class="slide-table">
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
            <td>TTL schema design</td>
            <td>@alice</td>
            <td>2026-06-10</td>
            <td><span class="slide-badge slide-badge--success">Done</span></td>
          </tr>
          <tr>
            <td>Dry-run mode</td>
            <td>@bob</td>
            <td>2026-06-24</td>
            <td><span class="slide-badge slide-badge--warning">In Progress</span></td>
          </tr>
          <tr>
            <td>Audit log integration</td>
            <td>@carol</td>
            <td>2026-07-08</td>
            <td><span class="slide-badge slide-badge--neutral">Planned</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</div>
```

---

## Code Slide

Use when showing a concrete implementation detail, config snippet,
or API shape. One code block per slide. Keep it ≤ 20 lines.
Include Prism CDN scripts in the output file.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Policy config shape</h2>
    </div>
    <div class="slide-body">
      <pre><code class="language-yaml">
agent_lifecycle:
  stale_threshold: 30d
  action: decommission
  require_confirmation: true
  audit_log: enabled
      </code></pre>
    </div>
  </div>
</div>
```

---

## Diagram Slide

Use when showing a flow, sequence, or component relationship.
One diagram per slide. Keep it ≤ 12 nodes.
Include Mermaid CDN script in the output file.

```html
<div class="slide slide--content" data-slide="N">
  <div class="slide-inner">
    <div class="slide-heading">
      <h2>Lifecycle flow</h2>
    </div>
    <div class="slide-body">
      <pre class="mermaid">
flowchart LR
    A[Agent] -->|goes unreachable| B[TTL timer starts]
    B -->|threshold reached| C[Marked stale]
    C --> D{Dry-run?}
    D -->|yes| E[Log + alert only]
    D -->|no| F[De-provisioned + audit logged]
      </pre>
    </div>
  </div>
</div>
```

---

## Closing Slide

Use as the final slide. Contact info, next steps, or a call to action.

```html
<div class="slide slide--closing" data-slide="N">
  <div class="slide-inner">
    <h2>Next steps</h2>
    <p class="slide-closing-body">
      Review the open questions, schedule a 30-min sync with the Fleet team,
      and target a design doc by end of sprint.
    </p>
    <p class="slide-closing-body">
      <strong>Kyle Pollich</strong> · kyle.pollich@elastic.co
    </p>
  </div>
</div>
```

---

## Slide Numbering

Assign `data-slide="N"` to each slide in order (1, 2, 3...).
The first slide must also have `is-active` class — the others should not.
The JS controller handles all state from there.

```html
<div class="slide slide--title is-active" data-slide="1">...</div>
<div class="slide slide--content"         data-slide="2">...</div>
<div class="slide slide--content"         data-slide="3">...</div>
<div class="slide slide--closing"         data-slide="4">...</div>
```
