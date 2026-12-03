# How to build a website that doesn't look vibe-coded

Rules for building any marketing or product website, for a person or an AI. They were learned on one build and apply to all of them. Where a rule has a reason, the reason is given, because the reason is what stops the rule being gamed.

## 1. How to work

1. **Plan first, build when told.** Read the brief, ask the questions, write the plan, agree it. Don't start building until the owner says so. Planning and building are different modes; mixing them produces a site nobody asked for.
2. **One page first.** Build the most important page, get it approved, then do the rest. The first page sets the standard for everything after it.
3. **Wait for the references and the brand assets.** Ask for at least one design reference (a site or screenshots) before any visual work; never fall back on the usual generated look. No visual design starts until the owner has supplied it, the logo and any colours they own. The references are the North Star for layout, type, spacing and colour, and they override a brief's palette if the owner says so.
4. **Ask which component library at the start.** Before building, ask the owner which off-the-shelf component library they want, and build every reusable part (buttons, fields, selects, cards, dialogs, tables) from it, themed to the brand. Don't hand-code one-off versions of components the library already has.
5. **Confirm before reversing a choice.** If an audit suggests undoing something the owner chose, ask about that item on its own. A one-word "ok" to a list of suggestions is not consent to remove their decisions.
6. **A question is not an instruction.** "Do we need X?" is answered, not built.
7. **Commit locally, push only when asked.** Pushing may deploy. Say what is committed and wait for the word.
8. **Audit after building, in order:** QA, design audit, SEO audit, copy pass. Fix everything that doesn't reverse an owner decision; list what does.
9. **Keep internal documents out of the public repository.** Plans, pricing workings, competitor notes, research and audits stay git-ignored.

## 1b. Existing sites: form and substance

The rules apply to every site, new or inherited. What changes on an existing site is the entry point and the line between what is ours to fix and what belongs to the site.

**Entry point.** Skip rules 1 to 4 of section 1 (use whatever component library the site already has; ask only if it has none). The site is the reference: inherit its typefaces, colours, logo, grid and shape language and work inside them. Start with the audits in section 7 and produce the report below before changing anything.

**Form: always fix, no permission needed.** These never change what the site says or how it's branded.
- Punctuation and typography: em and en dashes, exclamation marks, emoji, three-fragment stacks, colon-led headlines.
- Decorative components: eyebrow labels, pills and badges that aren't live status, glows, blobs, glass, cards inside cards, icon-in-a-box grids, captions under photos.
- Mechanical copy patterns: "not just X, it's Y", "whether you're", "in today's", the hype-word list. Swap the word or restructure the sentence; keep the point the sentence makes.
- Duplicates: the same call to action twice on a page, the same message in two sections.
- Hygiene: alt text, heading outline, titles and descriptions, share card, favicon, redirects, cookie banner behaviour, external links, mobile layout.
- Legal page tells: "last updated", draft notes, placeholders.

**Substance: inherit unless the owner asks.**
- What the copy says: the claims, features, promises and positioning. A claim that looks overstated is reported, not changed; the owner may have grounds we don't know.
- The voice, if it's already human. Plain copy with a few dashes gets the dashes fixed, not a rewrite.
- Brand: typefaces, colours, logo, shape language. Colours or fonts that look off-brand are a finding, not a fix.
- Structure: page order, section order, the site map, what lives on which page.
- Imagery that exists.
- Anything that looks deliberate. Ask about it on its own before touching it.

**The grey zone.** Some fixes change form and substance at once: a page that is one centred column, a page built around three duplicate calls to action, a hero that is only a stats row, a claim with no source. Report these with the fix proposed and let the owner pick. For an unsourced claim, suggest the attributed version; never delete it.

**The report, before any change.** Three lists:
- *Fixing*: form. Done unless told otherwise.
- *Recommend*: grey zone and taste. The owner decides each one.
- *Flagged*: substance we won't touch: unsourced claims, stale legal clauses, brand choices that clash with these rules.

Fix in order of cost and effect: copy form first, then components, then hygiene. Show the owner after each layer.

## 2. Truth rules

A site that overclaims reads as generated, because generated copy overclaims by default.

1. **Only confirmed claims.** Every feature, timing, measure and promise must exist, or be explicitly agreed as a launch commitment.
2. **No invented testimonials, logos, case studies, stats or numbers.** If there are none, the site has none. Fake social proof is the most common tell there is.
3. **No internal numbers:** margins, costs, headcount, counts of customers or units, unless the owner wants them public.
4. **Certifications and audits in progress say so:** "working towards", "we'll update this page when it's issued".
5. **Hedge where the product depends on conditions:** "we can usually", not "we always".
6. **Say what the product does not do.** A short "what we chose not to do" builds more trust than a long feature list.
7. **History is a fact, not a track record.** A founding year appears once, on one page, never as "since", "over N years" or "trusted since".
8. **Never name without permission:** the technology stack, vendors, hosting providers, hardware brands, or any customer or client. Describe instead of naming when you must refer to one.
9. **Locations only if the owner decides.** Many businesses sell everywhere and don't want to look local.
10. **Legal pages are final from the day they're published.** No draft notes, no placeholders in brackets, no "last updated". Every clause must match what the site and product actually do. Remove clauses that can't yet be stated truthfully rather than guessing them.
11. **Third-party facts are attributed.** "Source: <publisher>" with a link; paraphrase, don't quote at length; don't name victims or vendors on the page; claim nothing the linked reporting doesn't support.
12. **Use the product's own words for its features.** Don't substitute a grander term for what the thing actually does.

## 3. Copy voice

Write like a person who has done the reader's job and knows what hurts. Plain, direct, not warm, not salesy.

**Do**
- Talk to the reader as "you". Name their real problems in their words.
- Short sentences. Plain words. Say it once. Cut repetition across pages.
- Specific over clever. A concrete sentence about what happens beats a slogan about how it feels.
- State facts and let the reader decide. One clear call to action where it belongs, no pressure.
- Pick one spelling convention for the audience and keep it.
- Use the words buyers actually search for, in the first sentence under a headline and in page titles, naturally, never stuffed.

**Never**
- Em dashes or en dashes as punctuation. Exclamation marks. Emoji.
- Hype words: seamless, elevate, unlock, empower, robust, cutting-edge, leverage, streamline, revolutionise, harness, delve, journey, game-changer, next-level, effortless, supercharge, transform, holistic, synergy, ecosystem, solution(s), state-of-the-art, best-in-class, world-class.
- AI patterns: "In today's fast-paced world", "Whether you're X or Y", "It's not just X, it's Y", "Say goodbye to", "Imagine a world", three-fragment stacks ("Fast. Simple. Secure."), a rhetorical question opening every section, colon-led headlines, every list in threes.
- Over-explaining, urgency tricks, a demo button on every block.
- Being overly warm. Friendly is fine; gushing is a tell.
- Repeating a message or a call to action on one page. Two buttons to the same destination become one. If a page exists for a topic, other pages link to it instead of restating it.
- Clutter lines that add nothing under a headline (tax notes, disclaimers, a price repeated from elsewhere).

**Check before handover:** an automated scan for the banned words and patterns, then a read-aloud pass. If a sentence sounds like an advert, rewrite it. If a paragraph sounds stupid read aloud, it is.

## 4. Visual design

**Never**
- Fonts picked by default instead of from the brand or the references, set at one flat weight.
- Out-of-the-box component-library looks (use the library, but theme it): stock dark mode, the same large radius on every card, default grey borders, framework-default backgrounds.
- Icon grids with a coloured box behind every icon.
- Eyebrow labels (small uppercase text above a heading). Headings stand on their own.
- Decorative pills or badges. Pills only for live status data.
- Glowing gradient blobs, radial blurs, neon, glassmorphism, unless the references show them.
- Cards inside cards. Keep the structure flat.
- The whole page stacked down one centred column.
- Captions under photos. Describe a photo in its alt text, never in visible text beneath it.
- Oversized icons. Icons are small, consistent and few.
- Images squeezed into small boxes, or a small hero image. Photos get room.
- Vector animations standing in for real photographs and video. Use real images, or generated images made to a brief, where a scene is needed.
- Backgrounds behind control bars or interactive controls. Controls sit on the page.

**Always**
- Asymmetric, left-aligned grid. Offset columns. Everything snaps to grid lines.
- Consistency everywhere: one spacing scale for padding and the gaps between components and content, and one size per heading level (h1, h2, h3) across every page. Define them once as tokens and reuse them; never set a one-off value inline.
- Generous white space, uneven on purpose: more above a heading than below it.
- Colour comes from the brand and the references, never from a default. Use it with intent, for actions, states and focal points, not as decoration.
- Typography comes from the brand and the references. Give it a clear hierarchy: headings, body and data each have a distinct role, size and weight.
- Buttons that look like buttons, standard form fields, quiet hover states (a darken, a nudge), no glows.
- Section backgrounds follow the brand. Alternate bands for rhythm instead of decoration.
- One signature shape taken from the logo or the brand, used in a few places only (photo crops, feature frames) so it stays special. If the owner likes it, keep it.
- A two-tone headline is allowed once, in the hero, if the brand supports it.
- Band rhythm that means something: the most serious section gets the strongest band.
- The logo at a size that reads on desktop and phone. Any parent company gets one line in the footer and one link, nothing more.

**Reference handling**
- One reference site is a mood, not a template. Take the feel (spacing, rhythm, hierarchy, tone, a plain FAQ, a short closing band). Leave out what breaks the rules above.
- No text, images, icons, layout order, illustrations or code from the reference. Different typeface, different accent, different shape language. Stay clear of copyright trouble.

## 5. Page and component specifics

- **Hero:** headline, one sentence, two buttons at most, one large photo or a live demo that can overlap into the next section. No price note, no eyebrow, no stats row.
- **Section headings:** no eyebrows; a smaller subheading only when a term needs clarifying.
- **Feature lists:** typographic (bold line, short sentence) on the grid, not icon cards. An odd last item spans the full width rather than leaving a gap.
- **Interactive demos:** bigger than feels comfortable; controls aligned with their labels; elements side by side at the same angle rather than overlapping; labels above the things they label; the explanation under the section title; no status chips the demo doesn't need; one control changes everything it should.
- **Photos:** real scenes, large, in the signature frame if there is one; descriptive file names (`what-the-photo-shows-1600.jpg`, not `img1.jpg`); multiple sizes with `srcset`; remove stray logos or wrong details from generated images before use; the first image on the page has fetch priority, the rest load lazily.
- **Forms:** full-width fields; radio options in equal columns across the form width; dropdowns and combo boxes with real right padding so the chevron never touches the edge (a common vibe-coded fault), and the text never runs under the chevron; the submit button full width; only the fields that are needed; no privacy line under the button if a privacy page exists; error and success messages that say what to do next.
- **Calculators and sliders:** large; a number and its unit must never wrap or separate at any width; no empty space above the result; one call to action.
- **FAQ:** a plain accordion, thin borders, a plus icon, questions people actually ask before buying, one answer each.
- **Footer:** parent-company line if any, a few columns of links, legal links on the base line. Column titles are styled text, not headings, so they don't pollute the page outline.
- **Cookie banner:** honest about what's set; Reject and Accept only; no "cookie settings" re-open; the choice stored once; nothing non-essential loads before Accept.
- **External links:** open in a new tab with `rel="noopener"` and a visually hidden "(opens in a new tab)".
- **Mobile:** every layout rechecked at phone width; never fix a desktop layout with inline styles that then override the phone layout; use classes.

## 6. Technical hygiene that makes it look built, not generated

- Self-hosted fonts in woff2, preloaded; nothing from third-party font or script hosts.
- One stylesheet (or the component library's theme), hand-edited. Never delete CSS by regex; it breaks selectors silently. The build fails on unbalanced braces.
- Cache-busting on CSS and JS.
- When mimicking a database, keep the data in JSON files and load it; never hard-code records into pages or components. Swapping in the real API later should mean changing one loader, not every page.
- Descriptive page titles (under 60 characters) and unique meta descriptions; one h1 per page; alt text on every image.
- Structured data only where it's true: organisation, product with real prices, FAQ from the real questions, website name.
- One branded social share card for the whole site, rendered at 2x, with width, height and alt tags; a new file name whenever it changes so caches can't serve the old one; author and publish date meta tags.
- Favicon as SVG plus a 48px ICO fallback, and an apple-touch-icon.
- Sitemap and robots.txt generated, noindex pages excluded; a real 404 page with a 404 status.
- Canonical domain decided (with or without www) and the other redirected; http to https at the host.
- Lighthouse above 95 in all four categories before launch; an uptime monitor after.

## 7. Audits, and what they look for

**QA:** every link; text balance at every width (no widows, no odd breaks); the contrast of every text and control colour pair; layout at four widths; forms with empty and bad input; interactive parts in every state; the 404 page; the cookie banner in a fresh browser.

**Design audit:** count sections per page and cut; find duplicate messages and calls to action; find anything on the banned list; check every image size; check that each page has one job.

**Designer review (always, by a separate agent):** after every page is built or changed, and again before handover, run a separate review agent briefed as a world-class UX/UI designer with obsessive attention to detail, someone who also thinks like an out-of-this-world web designer, not a checklist. Give it the live page or screenshots at phone, tablet, laptop and wide desktop widths, not your own conclusions, so its eye isn't anchored on yours. It looks for:
- Widows and orphans: a single word alone on the last line of a heading, paragraph, button or card.
- Unusual line breaks: a heading that breaks in an awkward place, a name, number and unit or a price split across lines, a link wrapping onto two lines, a lone short line under a long one.
- Rhythm and alignment: anything off the grid, uneven gaps between the same kind of element, mismatched heading sizes, padding that differs between components that should match, a column that ends far earlier than its neighbour.
- Component craft: chevrons touching edges, text under icons, inconsistent radii, frames and tilts that don't match, hover and focus states that are missing or loud.
- Hierarchy and flow: what the eye lands on first, whether each section has one job, where a visitor would hesitate.
- Ideas beyond correctness: one or two moves a top designer would make to lift the page from tidy to memorable, within the brand and the rules.
It reports in two lists, Fix (defects, with page, width and element) and Elevate (ideas). Fix the defects; offer the ideas to the owner. Re-run it after the fixes until Fix comes back empty.

**SEO audit:** search terms present naturally; titles and descriptions; heading outline; structured data; internal links in body copy, not only menus; image file names; share image; indexing.

**Copy pass:** banned-word scan; read aloud; cut repetition; every sentence talks to the reader, not about the product.

**Alignment check (once the product exists):** every claim on the site matched against the product, with the result in three lists: true, oversold, undersold. Fix the site or the product; never leave the gap.

## 8. The test at the end

Show the site to someone who builds websites for a living and ask one question: "Could you tell this was made with AI?" If they hesitate, find the tell and remove it. The usual tells, in order of frequency: a dash in a sentence, an eyebrow label, a pill, a glow, three fragments in a row, a centred column of cards, a font picked by default at one weight, a claim with no source, and copy that sounds pleased with itself.
