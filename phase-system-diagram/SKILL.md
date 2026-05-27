---
name: phase-system-diagram
description: Produce a clean, technical, phase-based system architecture diagram as a single self-contained HTML file. USE THIS SKILL whenever Fei asks to draw/diagram/visualize/illustrate a system, pipeline, workflow, or "how X works" with multiple components, especially when timing (cron, scheduled, event-driven) is part of the story. Also use for "update the diagram" requests pointing at an existing phase-based architecture HTML. The output is a Manrope + JetBrains Mono editorial-technical aesthetic with strict tier-grid layout (boxes physically cannot overlap), orthogonal SVG arrows only, single accent color, and a timing summary table. NOT for mermaid flowcharts (those have automatic layout — use mermaid-skill instead when Fei just wants a quick flowchart and the layout doesn't matter). USE THIS when the layout DOES matter — when Fei wants tiered phases, timing tags, three node types (owned/db/external), and pixel-precise orthogonal routing.
metadata: {"emoji":"📐"}
---

# Phase-based system architecture diagram

A skill for producing the specific diagram aesthetic Fei landed on after multiple rounds of feedback. The output is **one self-contained HTML file** — no build step, no dependencies, opens directly in a browser.

The reference output that defined this skill lives at `references/example-system-diagram.html`. Read it whenever you're unsure about a layout choice — it shows every pattern this skill encodes. It is the **marketing-pipeline project's actual diagram**, so the *content* is project-specific (schedulers, VTO routes, MongoDB collections); copy the **patterns** (tier structure, node classes, arrow grammar, CSS tokens), not the words.

## Why this skill exists (the lessons learned)

Five rounds of feedback shaped this aesthetic. Internalize the *why* — the rules aren't arbitrary:

1. **First attempts were "too stylish"** — editorial fonts, paper grain, italic flourishes. Fei wanted *clean technical*, not magazine-editorial. **Keep the visual style minimal; the layout does the work.**
2. **Arrows kept being curved beziers.** Fei wanted strict **orthogonal (right-angle) routing only**. Bezier arrows look fancy but make complex diagrams unreadable.
3. **Boxes overlapped.** This is the single most common failure. The fix that worked: a **strict tier grid with explicit y-bands and empty gap-bands between every tier**. Arrows only bend inside the gap-bands. With this grammar, overlap becomes geometrically impossible.
4. **Timing wasn't obvious.** When the system involves cron jobs, scheduled events, or "on-demand" flows, the diagram must answer *"when does X run?"* in three places: a top-of-page summary table, a tag in each phase header, and a kicker line inside the relevant node.
5. **Cron jobs and on-demand flows are different phases.** Don't merge them. A "Phase 1: Draft creation (cron 07:00 daily)" box separated from "Phase 2: Review (on demand)" reads better than one giant flow with mixed timing.

## The output is one HTML file

- Self-contained: inline CSS, inline SVG, Google-Fonts CDN link (one external request for fonts).
- No JS unless interaction is explicitly requested.
- Saves to wherever the user wants — usually `<repo>/docs/<feature>-diagram.html` or `<repo>/docs/system-diagram.html`.
- Opens by double-click or `open <path>`. No dev server.

## Working from the template

The reference HTML in `references/example-system-diagram.html` is a complete working example of every pattern below. **Copy it, edit it, don't rewrite from scratch.** When Fei asks for a new diagram or asks to update the current one:

1. **Read the reference** to refresh the patterns.
2. **Copy or edit in place.** If creating a fresh diagram, copy the reference to the target path and rewrite the phase contents. If updating an existing diagram, edit in place.
3. **Plan the tier grid on paper** (in your head or notes) before writing CSS. Sketch what goes in each row, with explicit y-ranges. This step is what prevents overlap. See §Layout grammar.
4. **Generate the HTML** with the exact patterns below.
5. **Verify no overlap** — trace every box and arrow path; confirm arrow bends land in gap-bands, not in box-bands.

## Layout grammar (the rule that prevents every overlap)

Each phase canvas is a fixed-width box (1000px is the working width). Boxes inside are positioned with absolute `left/top/width/height` in pixels. The non-negotiable discipline:

**Define horizontal tiers (rows) with explicit y-ranges. Between every tier, leave an empty gap-band where arrows can bend. Boxes live in tier-bands ONLY. Arrows bend in gap-bands ONLY.**

The y-coordinates below are concrete to *one* diagram — every system you draw will need its own tier-band sizing. The grammar is what's transferable, not the numbers.

Worked example from the marketing-pipeline diagram (Phase 1 — draft creation, canvas height 1000px):

```
y range     contents                                            kind
─────────   ─────────────────────────────────────────────────   ───────────
  20-130    Row A — external services (3 boxes side-by-side)   tier
 130-200    (empty)                                             gap-band
 200-360    Row B — VTO routes (2 boxes side-by-side)           tier
 360-430    (empty)                                             gap-band
 430-740    Row C — config | SCHEDULER (big centre) | catalog   tier
 740-800    (empty)                                             gap-band
 800-960    Row D — output (marketingposts | expo push)         tier
```

Concrete consequences:

- A box at `top: 200` with `height: 160` ends at y=360. The next tier starts at y=430. 70px of empty space between them.
- Horizontal gaps between boxes within the same tier: minimum 40px (60–80px is more comfortable).
- The big "central" box (usually the scheduler/worker) lives in the middle tier and is `border-width: 2px` so it pops.

If you find yourself wanting to "just nudge this box up by 20px so the arrow looks nicer," **stop**. Either expand the gap-band or move the box to a different tier. Nudging always leads back to overlap somewhere else.

## Arrow rules (orthogonal only)

Use SVG paths with the `M…L…L…` pattern. Never `Q`, `C`, or `A`. The shape of every arrow is a sequence of horizontal and vertical segments with right-angle bends.

```xml
<!-- Down then left then down — the canonical "bracket" shape -->
<path d="M 270,200 L 270,170 L 220,170 L 220,130" marker-end="url(#ah)"/>
```

Rules:

- **Source y** is at the top/bottom edge of the source box.
- **Bend y** is in the gap-band between source and target tiers.
- **Target y** is at the top/bottom edge of the target box.
- **`stroke-linecap="square"`** on the parent `<g>` — clean corners, not rounded.
- **Two arrow colours only**: `#1A1A1A` (ink) for normal data/call flow; the accent colour for **state-changing writes to a datastore** (so writes pop visually). One marker per colour.
- **Edge labels**: render as HTML over the SVG (not as SVG `<text>`), positioned in percentages with `transform: translate(-50%, -50%)`. White background, tiny mono font. They sit on the arrow line, not floating in space.

The arrow-bend lands in a gap-band ⇒ arrow doesn't cross any box. This is the second half of the no-overlap discipline.

## Node types (three only)

Three visual treatments, each carrying meaning:

| Class | Border | Fill | Used for |
|---|---|---|---|
| (default) | 1px solid `#1A1A1A` | white | Components owned by us (workers, services, frontends) |
| `.datastore` | 1px solid `#1A1A1A` | `#FFFAEF` (warm cream) | Any persistent storage — MongoDB collection, Postgres table, Redis key, S3 bucket, file on disk |
| `.external` | 1px **dashed** `#6B6B6B` | `#FAFAF7` (page bg) | Third-party services (LLM APIs, payment, push, storage, etc.) |
| `.center` | 2px solid `#1A1A1A` | white | The protagonist of the phase — the worker, service, or person that drives this phase |

Pick the right class — the diagram becomes self-explanatory because the *visual class* tells the reader what kind of thing each box is, before they read the text.

## Node content patterns

Every node has a **kicker** (uppercase mono label, what kind of thing this is), a **name**, and an optional body. The body shape depends on the node:

- **Workers/services with steps**: numbered `<ol class="steps">` — JetBrains Mono, small, decimal-leading-zero feel comes from the CSS `padding-left: 18px` indent.
- **Collections / list-of-fields**: `<ul>` with `·` bullets in the accent colour.
- **Small components**: a single `<p class="blurb">` paragraph.
- **The protagonist box**: gets a small `<span class="badge">runner.py</span>` next to its name — a thin terracotta-outlined chip with the source-file pointer.

## Document structure

A complete diagram document follows this order:

1. **`<header class="page">`** — title, one-sentence subtitle, and a mono meta line listing the involved repos.
2. **`<section class="timing">`** — the "When things run" table. Three columns: *when* (mono, accent colour), *what* (bold), *does* (muted). This is where the *answer to "when does this run?"* lives. Always include it for any system with crons or scheduled events; skip only if everything is on-demand.
3. **`<div class="legend">`** — small mono row showing the node types and arrow colours. Compact.
4. **One or more `<section class="phase">`** — each phase has a head (`Phase N` label · title · cron timing tag) and a `<div class="canvas">` body. **Each phase is independent** — its own canvas, its own SVG defs, its own absolute-positioned nodes. Don't try to make one massive canvas; phases are how complex systems become legible.
5. **`<footer class="page">`** — file path on the left, one-line system summary on the right.

## Aesthetic tokens (don't deviate without reason)

```css
:root {
  --bg:      #FAFAF7;   /* page background, off-white */
  --ink:     #1A1A1A;   /* primary text and borders */
  --muted:   #6B6B6B;   /* secondary text */
  --rule:    #D5D5D0;   /* hairlines */
  --fill:    #FFFFFF;   /* node body fill */
  --accent:  #B5552B;   /* the ONE accent colour — used for cron timing, datastore writes, accent bullets */
  --tier-bg: #F2F2EE;   /* phase header band */
  --datastore: #FFFAEF; /* fill for any persistent-storage node (db, bucket, file) */
}
```

> **About the accent colour:** terracotta `#B5552B` is what the bundled reference uses — it suits the marketing-pipeline brand. **Swap it freely** for any other single accent that fits the project (burnt orange, deep blue, forest green, plum, etc.). The rule is "*one* accent, used sparingly", not "must be terracotta". A new project should pick its accent in the first 30 seconds and never touch it again.

Fonts (already imported in the reference HTML):

- **Manrope** — body, UI text. Clean sans-serif, distinct enough from Inter to feel chosen.
- **JetBrains Mono** — every label that names a code artifact (`runner.py`, `/api/path`, field names, cron expressions, kicker text). Signals "this is a system element, not prose."

Do not introduce a third font. Do not introduce a second accent colour. The restraint is the style.

## Variants by content kind

The skill is one template, but content adapts:

### A. Pipelines with cron jobs (e.g. the marketing scheduler)

- Each phase header carries a cron expression: `cron · 0 7 * * * · Europe/Paris`.
- The "When things run" table at the top is mandatory.
- Each cron-driven node has a kicker like `brand_building · cron 07:00 daily`.

### B. Request/response flows (e.g. user opens app → BFF → DB)

- Phase header reads `on demand · no cron` for any phase driven by user action.
- Use top/bottom arrow pairs between the same boxes for separate request and response arrows; the *request* arrow is at the top, the *response* is at the bottom, with edge labels above each.

### C. Pure data flow (no timing) — e.g. an ETL diagram with no cron

- Skip the "When things run" table.
- Skip the `timing-tag` in phase headers.
- Otherwise identical.

## Common pitfalls (the things that always come back if you let them)

- **"Just one curved arrow to avoid the box."** No. Move the box or expand the gap-band.
- **Putting a box at the boundary of two tiers.** It ends up overlapping an arrow from the tier above. Boxes live *inside* a tier-band, never on its edge.
- **Mixing arrow stroke widths** to make some flows "more important." Use the two colours instead — ink for normal flow, accent for datastore writes. No third width.
- **Editorial flourishes** (italics, paper grain, rotated chapter labels). The design strength is restraint — they always feel out of place.
- **Forgetting the SVG `defs` markers per-phase.** Each phase canvas has its own `<svg>` with its own marker IDs (`p1-ah`, `p2-ah`, `p3-ah`, etc.) — sharing markers across SVGs leads to missing arrowheads.
- **Datastore *write* arrows in ink, not the accent.** A write changing the system's state is the most important kind of arrow to highlight; it should always be the accent colour.
- **Multi-line text overflowing a node.** Plan node widths against expected content. If a list item is long, widen the node by 20–40px rather than letting text wrap awkwardly.

## Updating an existing diagram

When Fei says *"update the diagram for X"*:

1. Read the file. Understand the current tier grid before changing anything.
2. Make the minimal text edits — usually changing kicker counts ("20 sub-angles" → "28 sub-angles"), adding a bullet to a node's list, or appending a step to a worker's `<ol class="steps">`.
3. **Resist the urge to relayout.** Adding 2-3 short bullets to an existing node almost never needs new tier rows. If the new content genuinely won't fit, expand the node's height first (and reduce the gap-band below it), then verify no arrow bend ends up inside the new bounds.
4. If the system has gained a new component, add it to the **same tier** as conceptually-similar components (a new external service → top tier; a new config file → config column; a new collection → mongo tier).
5. If new behaviour changes a flow (e.g. event-mode bypasses rotation), update the relevant `<ol class="steps">` of the worker node AND the relevant edge label, not both with the same words. The step describes the worker's logic; the edge label describes the data shape on the wire.

## Verifying no overlap (the final check)

Before declaring the diagram done:

1. Open the HTML in a browser (`open <path>`).
2. Scan each phase canvas: no two solid borders should be touching or crossing.
3. Trace every arrow: each bend lands in an empty band, not over a box.
4. Read every node's kicker, name, and body — confirm nothing is clipped.

If anything overlaps, the fix is *always* to widen a gap-band, not to nudge a box.

## Files in this skill

- `SKILL.md` — this file. The rules.
- `references/example-system-diagram.html` — the canonical reference. Copy-paste from this to start any new diagram.
