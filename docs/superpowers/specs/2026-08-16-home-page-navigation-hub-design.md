# Home Page Navigation Hub + Shards Section — Design

## Problem

The current home page (`layouts/_index.html`) shows "Latest Projects" (3 items) and
"Recent Writing" (5 items mixing Blog and Texts) as two flat lists. Projects, blog
posts, and texts read as one undifferentiated stream, which doesn't reflect that
they're three distinct content types with their own section pages already linked
from the main nav (Projects, Blog, Texts, About).

We're also adding a fourth content type: **Shards** — short, Twitter-sized notes,
lighter weight than a blog post.

## Goals

- Redesign the home page as a navigation hub: each content section gets its own
  panel with a short description and a few teaser links, rather than one merged
  chronological feed.
- Add a new "Shards" section as a full peer of Projects/Blog/Texts (own content
  directory, nav entry, list page — not a home-page-only widget).
- Keep the existing short "Welcome" intro blurb at the top of the home page.

## Non-goals

- No carousel or JS-driven interaction on the home page (rejected — see
  Alternatives Considered).
- No changes to individual section list pages or single-post templates beyond
  what's needed to support Shards.
- No automated test suite; this is a static Hugo site verified manually via
  `hugo server`.

## Content model: Shards

- New section `content/shards/`, each shard is its own page bundle
  (`content/shards/<name>/index.md`), consistent with how Projects/Blog/Texts
  already work.
- Frontmatter: `date` and `draft` only. **No `title` field** — shards are short
  enough that a headline is redundant; the body text is the whole point.
- Teaser text everywhere (list page, home panel) is the truncated plain-text body
  (~150 characters, from `.Plain` so truncation never cuts mid-tag), linking to
  the shard's permalink for the full text.
- `hugo.yaml`: add `"shards"` to `params.mainSections`. Add a `Shards` menu entry
  at weight 25, placing it Projects (10) → Blog (20) → **Shards (25)** →
  Texts (30) → About (40).
- New `content/shards/_index.md` with `title: Shards` and a one-line `description`.

## Home page design

### Layout

Replace the two flat lists in `layouts/_index.html` with a 2×2 grid of panels
(collapsing to 1 column on narrow viewports, matching PaperMod's existing
responsive behavior). The Welcome intro block stays unchanged above the grid.

Panel order follows the new nav order: **Projects, Blog, Shards, Texts.**

### Panel contents

Each panel shows, top to bottom:

1. Plain-text heading (section title) — no emoji/icons, matching the site's
   existing clean style.
2. One-line description, pulled from that section's `_index.md` `description`
   field (currently empty on Projects/Blog/Texts — this design adds one-line
   descriptions to all four).
3. Up to 3 most recent items from that section (`.Site.RegularPages` filtered by
   `Section`, sorted by date, `first 3`), each a teaser link:
   - Projects/Blog/Texts: existing `.Description` field, as today.
   - Shards: truncated plain-text body (no title/description available).
4. A "View all →" link to the section's list page.

### Empty state

Shards launches with zero (or very few) published notes. Rather than hiding the
panel or leaving it visually broken, an empty panel shows the heading,
description, and "View all →" link as normal, with a single muted line
("Nothing here yet.") in place of the teaser list.

### Styling

Extend `assets/css/extended/home.css` with the grid and panel box styles,
reusing existing theme tokens already used elsewhere on the site
(`var(--border)`, `var(--entry)`, `var(--radius)` — same tokens
`project-card.css` uses for its boxes), so panels are visually consistent with
the rest of the theme without introducing new colors.

## Files touched

- `layouts/_index.html` — rewritten panel-grid markup, intro block unchanged.
- `assets/css/extended/home.css` — extended with panel grid/box styles.
- `hugo.yaml` — `mainSections` gains `"shards"`; menu gains `Shards` (weight 25).
- `content/shards/_index.md` — new, with `title` + `description`.
- `content/{projects,blog,texts}/_index.md` — each gains a one-line `description`.
- One example `content/shards/<name>/index.md` — so the panel/list page has real
  content to verify against, rather than only the empty state.

## Data flow

Template ranges over `.Site.RegularPages`, filtered by `Section` per panel,
sorted by date (Hugo default descending), limited to 3 with `first 3`. No new
Hugo taxonomies or data files needed.

## Alternatives considered

- **Linear sectioned list** (heading + bullet list per section, no boxes) —
  simplest, closest to the current page. Rejected in favor of the panel grid,
  which gives clearer visual separation between the four content types at a
  glance.
- **Carousel** (one section visible at a time, paged via arrows/dots) —
  rejected: hides 3 of 4 sections behind an interaction most visitors won't
  take, adds JS complexity disproportionate to the site's content volume
  (currently ~13 items total across all sections), and hurts accessibility/SEO
  for no real benefit on a site this size.
- **Shards as a home-page-only widget** (no nav entry, no list page) —
  rejected: individual shards wouldn't be linkable/shareable, and the notes
  would have no permanent home once off the front page.
- **Optional title field on shards** — rejected in favor of no title at all, to
  keep the format consistently lightweight rather than inconsistently
  half-titled.

## Testing / verification

No automated test suite exists for this static site. Verification is manual:
run `hugo server -D`, check the home page grid at desktop and mobile widths,
confirm all four "View all →" links resolve to the correct section pages, and
confirm the empty-shards panel renders cleanly before the example shard is
published (and correctly once it is).
