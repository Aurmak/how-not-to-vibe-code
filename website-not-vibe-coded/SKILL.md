---
name: website-not-vibe-coded
author: Ahsan Jalil (AURMAK)
description: Rules for planning, writing, designing and building a marketing or product website so it reads as made by people, not generated. Use whenever the user asks for a website, landing page, marketing site, product site or web copy, or asks to audit, redesign or review one, or mentions "vibe coded", "AI-looking" or "looks generated".
---

# Website, not vibe-coded

Load `RULES.md` in this folder and follow it in full. It is the owner's own instructions, learned across a real build, and it wins over default design and copy habits.

## New site or existing site?

- **New site:** follow section 1 of `RULES.md` from the start.
- **Existing site:** skip to section 1b. The site is the reference; inherit its brand, structure and claims. Run the audits first, report in three lists (Fixing, Recommend, Flagged), fix form without asking, and leave substance alone unless the owner asks.

## How to apply it

1. **Before anything:** read `RULES.md` section 1 (how to work). Plan first; build only when told; one page first; ask for at least one design reference and the brand assets; ask which off-the-shelf component library to build on; never reverse an owner's choice without asking about that item on its own; a question is not an instruction; commit locally, push only when asked.
2. **Before writing copy:** section 2 (truth rules) and section 3 (copy voice). Run the banned-word and pattern scan on every draft, then read it aloud.
3. **Before any visual design:** section 4 (visual design) and the reference-handling rules. Colour and type from the brand and references, asymmetric left-aligned grid, no eyebrows, pills, blobs, nested cards or centred columns, no default fonts or component-library looks. Photo descriptions go in alt text, never in captions.
4. **While building pages:** section 5 (components) and section 6 (technical hygiene). Reusable parts come from the chosen library; spacing and heading sizes come from shared tokens; mock data lives in JSON files.
5. **After building:** always spawn the designer review agent from section 7 (a detail-obsessed UX/UI designer who spots widows, odd line breaks, misalignment and inconsistent spacing, and suggests ideas a top web designer would add). Brief it with the page or screenshots at four widths, not your conclusions. Fix what it finds and re-run until clean. Then the four audits in order (QA, design, SEO, copy), and the alignment check once a product exists.
6. **Before handover:** section 8, the final test: could someone who builds websites tell this was made with AI? Find the tell and remove it.

## Quick scan (run on every page of copy)

Reject on any of: an em dash or en dash used as punctuation; an exclamation mark; emoji; any word from the hype list in `RULES.md` section 3; "not just X, it's Y"; "whether you're"; "in today's"; "say goodbye to"; "imagine a"; a three-fragment stack; a colon-led headline; a rhetorical question opening a section; a statistic, quote or logo with no real source; a claim the product can't yet meet.

## Quick scan (run on every page of design)

Reject on any of: an eyebrow label; a decorative pill or badge; a gradient blob, glow or glass effect not in the references; a card inside a card; a page that is one centred column; an icon in a coloured box per feature; a caption under a photo; a dropdown chevron touching the right edge; spacing or heading sizes that differ between pages; a hand-coded copy of a component the library already has; a widow or an awkward line break in any heading, paragraph, button or link; colour used as decoration; fonts or colours picked by default instead of from the brand; a hero without a large image or live element.
