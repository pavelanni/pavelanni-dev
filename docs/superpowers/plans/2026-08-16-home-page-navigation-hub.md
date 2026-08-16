# Home Page Navigation Hub + Shards Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the home page's mixed project/post feed with a four-panel navigation hub (Projects, Blog, Shards, Texts), and add Shards as a new lightweight, title-less content section.

**Architecture:** Hugo static site (theme: PaperMod, vendored as a git submodule under `themes/PaperMod/`). All changes are project-level overrides in `layouts/`, `assets/css/extended/`, `content/`, and `hugo.yaml` — no theme files are modified, per project convention (see `CLAUDE.md`).

**Tech Stack:** Hugo (extended), YAML front matter, Hugo templates (Go `html/template`), plain CSS.

**Spec:** `docs/superpowers/specs/2026-08-16-home-page-navigation-hub-design.md`

## Global Constraints

- Requires Hugo **0.146.0 or later** (theme's stated minimum). The system's `hugo` was 0.136.5 and has been upgraded to 0.165.0 via `brew install hugo` — verify with `hugo version` before starting.
- Do not edit anything under `themes/PaperMod/` — extend via `layouts/` overrides and `assets/css/extended/`, per `CLAUDE.md`.
- Reuse existing theme CSS custom properties for visual consistency: `var(--border)`, `var(--entry)`, `var(--radius)`, `var(--secondary)` (already used in `assets/css/extended/project-card.css`).
- Match the theme's existing mobile breakpoint: `768px` (see `themes/PaperMod/assets/css/core/zmedia.css`).
- Front matter style in this repo uses single-quoted `date`/`title` values (see any file under `content/blog/`) — follow that convention in new/edited front matter.
- No automated test suite exists for this static site. Every task is verified by running `hugo` to build to a scratch output directory and grepping the generated HTML for expected strings — this is the standard verification method for this repo, not a substitute pending a "real" test suite.
- Per-item teaser text in home panels is **title only** (or, for Shards, the truncated body) — no secondary description line per item. This matches the approved mockup (Option B) and supersedes a more ambiguous phrase in the design spec ("existing `.Description` field, as today"), which is corrected below in Task 5.

---

### Task 1: Fix the home template filename

**Problem found during planning:** `layouts/_index.html` is *not* a valid Hugo template name for the home page — Hugo's template lookup for the home page (`Kind == "home"`) resolves `layouts/index.html`, not `layouts/_index.html` (the underscore prefix is a *content* file convention for section/branch bundles, e.g. `content/_index.md`, and has no special meaning for layout filenames). This means the custom "Latest Projects" / "Recent Writing" template has been dead code: Hugo has actually been falling back to the theme's `layouts/_default/list.html`, which renders the `homeInfoParams` welcome blurb via `partial "home_info.html"` followed by a single flat, paginated list of **every** page in `mainSections` (projects, blog, texts all merged, un-differentiated — worse than the "mixed" behavior described when this project was scoped). Confirmed by temporarily renaming the file locally and diffing build output.

This rename is a prerequisite for every later task in this plan — none of the panel-grid work will appear on the site until this is fixed.

**Files:**
- Modify (rename): `layouts/_index.html` → `layouts/index.html`

**Interfaces:**
- Produces: an active `main` template block for the home page (`{{- define "main" }}`) that later tasks (4, 5) will edit in place.

- [ ] **Step 1: Confirm Hugo version**

Run: `hugo version`
Expected: version `0.146.0` or later reported (currently `0.165.0` after the brew install done during planning).

- [ ] **Step 2: Rename the file with git mv**

```bash
git mv layouts/_index.html layouts/index.html
```

- [ ] **Step 3: Build and verify the template is now live**

```bash
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -c "Latest Projects" /tmp/pavelanni-verify/index.html
grep -c "Recent Writing" /tmp/pavelanni-verify/index.html
```

Expected: both greps print `1` (the custom template's section headers are now rendering — confirming `layouts/index.html` is the template Hugo actually uses for the home page). Before this task, both would print `0` and the theme's own `<h1>Welcome</h1>` / flat paginated list would appear instead.

- [ ] **Step 4: Commit**

```bash
git add layouts/index.html
git commit -m "fix: rename home template to index.html so Hugo actually uses it

layouts/_index.html was never a valid Hugo template name for the home
page — Hugo looks up layouts/index.html for Kind=home. The custom
template was dead code; the site was silently falling back to the
theme's default list.html this whole time."
```

---

### Task 2: Add descriptions to existing section index pages

**Files:**
- Modify: `content/projects/_index.md`
- Modify: `content/blog/_index.md`
- Modify: `content/texts/_index.md`

**Interfaces:**
- Produces: a `description` front matter field on each section page, read by Task 5's home panel template as `$sectionPage.Description` and by the theme's own list-page headers (`themes/PaperMod/layouts/_default/list.html` already renders `.Description` in a `<div class="post-description">` when present).

- [ ] **Step 1: Add description to `content/projects/_index.md`**

```markdown
---
date: '2024-12-23T19:24:42-05:00'
draft: false
title: 'Projects'
description: 'Things I have built and am building.'
---
```

- [ ] **Step 2: Add description to `content/blog/_index.md`**

```markdown
---
date: '2024-12-23T19:24:51-05:00'
draft: false
title: 'Blog'
description: 'Longer write-ups on how things work.'
---
```

- [ ] **Step 3: Add description to `content/texts/_index.md`**

```markdown
---
date: '2024-12-23T19:24:57-05:00'
draft: false
title: 'Texts'
description: 'Essays and other longer-form thoughts.'
---
```

- [ ] **Step 4: Build and verify all three descriptions render on their section pages**

```bash
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -o 'Things I have built and am building.' /tmp/pavelanni-verify/projects/index.html
grep -o 'Longer write-ups on how things work.' /tmp/pavelanni-verify/blog/index.html
grep -o 'Essays and other longer-form thoughts.' /tmp/pavelanni-verify/texts/index.html
```

Expected: each grep prints the matched string once (found inside a `<div class="post-description">` in each page's header).

- [ ] **Step 5: Commit**

```bash
git add content/projects/_index.md content/blog/_index.md content/texts/_index.md
git commit -m "content: add one-line descriptions to section index pages"
```

---

### Task 3: Add the Shards content section

**Files:**
- Create: `archetypes/shards.md`
- Create: `content/shards/_index.md`
- Create: `content/shards/hugo-page-bundles/index.md`
- Modify: `hugo.yaml`

**Interfaces:**
- Produces: `content/shards/` as a Hugo section with `Section == "shards"`, consumed by Task 4 (custom templates) and Task 5 (home panel). Produces a `Shards` entry in `site.Menus.main`, and `"shards"` in `site.Params.mainSections`.
- Consumes: nothing from earlier tasks.

- [ ] **Step 1: Create the shards archetype (no title field)**

```markdown
---
date: '{{ .Date }}'
draft: false
---
```

Save as `archetypes/shards.md`.

- [ ] **Step 2: Create the shards section index page**

```markdown
---
date: '2026-08-16'
draft: false
title: 'Shards'
description: 'Quick, Twitter-sized notes.'
---
```

Save as `content/shards/_index.md`.

- [ ] **Step 3: Create one example shard**

```markdown
---
date: '2026-08-16'
draft: false
---

TIL: Hugo page bundles + `relative: true` images make managing photos so much easier than the old `static/` folder juggling. Wish I'd switched sooner.
```

Save as `content/shards/hugo-page-bundles/index.md`.

- [ ] **Step 4: Add Shards to `hugo.yaml`**

In the `params` block, change:

```yaml
  mainSections: [ "blog", "projects", "texts" ]
```

to:

```yaml
  mainSections: [ "blog", "projects", "texts", "shards" ]
```

In the `menu.main` list, add a new entry so the full list reads:

```yaml
menu:
  main:
  - name: Projects
    identifier: projects
    url: /projects/
    weight: 10
  - name: Blog
    identifier: blog
    url: /blog/
    weight: 20
  - name: Shards
    identifier: shards
    url: /shards/
    weight: 25
  - name: Texts
    identifier: texts
    url: /texts/
    weight: 30
  - name: About
    identifier: about
    url: /about/
    weight: 40
```

- [ ] **Step 5: Verify the archetype produces a title-less file**

```bash
hugo new content/shards/archetype-test/index.md
cat content/shards/archetype-test/index.md
rm -rf content/shards/archetype-test
```

Expected: the printed front matter contains `date` and `draft` only — no `title` line. Remove the test file immediately after (it's scaffolding for verification only, not real content).

- [ ] **Step 6: Build and verify the section, its content, and the nav entry**

```bash
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -o 'TIL: Hugo page bundles' /tmp/pavelanni-verify/shards/hugo-page-bundles/index.html
sed -n '/<ul id="menu">/,/<\/ul>/p' /tmp/pavelanni-verify/index.html | grep -oE '>[A-Za-z]+</span>'
```

Expected: the first grep prints the matched string once (the example shard's page built successfully). The second command prints, in this exact order:
```
>Projects</span>
>Blog</span>
>Shards</span>
>Texts</span>
>About</span>
```

- [ ] **Step 7: Commit**

```bash
git add archetypes/shards.md content/shards/ hugo.yaml
git commit -m "content: add Shards section (short, title-less notes)

New peer section alongside Projects/Blog/Texts: own content directory,
nav entry, and list page. No title field in front matter — shards are
short enough that a headline is redundant."
```

---

### Task 4: Custom Shards templates (list + single)

**Problem:** The theme's default `_default/list.html` renders `<h2 class="entry-hint-parent">{{ .Title }}</h2>` for every entry, and `_default/single.html` renders `<h1 class="post-title...">{{ .Title }}</h1>`. Since shards have no `title`, both would render an empty (but present) heading element — functionally harmless but sloppy. This task adds section-specific templates that drop the title heading and, on the list page, show the truncated body text as the entry itself.

**Files:**
- Create: `layouts/shards/list.html`
- Create: `layouts/shards/single.html`

**Interfaces:**
- Consumes: `content/shards/` pages from Task 3.
- Produces: the truncation convention `.Plain | truncate 150` for shard teaser text — Task 5's home panel reuses this exact expression for consistency.

- [ ] **Step 1: Write the shards list template**

```html
{{- define "main" }}

{{- if .Title }}
<header class="page-header">
  {{- partial "breadcrumbs.html" . }}
  <h1>{{ .Title }}</h1>
  {{- if .Description }}
  <div class="post-description">
    {{ .Description | markdownify }}
  </div>
  {{- end }}
</header>
{{- end }}

{{- $pages := .RegularPages }}
{{- $paginator := .Paginate $pages }}

{{- range $paginator.Pages }}
<article class="post-entry">
  <div class="entry-content">
    <p>{{ .Plain | truncate 150 }}</p>
  </div>
  {{- if not (.Param "hideMeta") }}
  <footer class="entry-footer">
    {{- partial "post_meta.html" . -}}
  </footer>
  {{- end }}
  <a class="entry-link" aria-label="shard link" href="{{ .Permalink }}"></a>
</article>
{{- end }}

{{- if gt $paginator.TotalPages 1 }}
<footer class="page-footer">
  <nav class="pagination">
    {{- if $paginator.HasPrev }}
    <a class="prev" href="{{ $paginator.Prev.URL | absURL }}">&laquo;&nbsp;{{ i18n "prev_page" }}</a>
    {{- end }}
    {{- if $paginator.HasNext }}
    <a class="next" href="{{ $paginator.Next.URL | absURL }}">{{ i18n "next_page" }}&nbsp;&raquo;</a>
    {{- end }}
  </nav>
</footer>
{{- end }}

{{- end }}{{/* end main */}}
```

Save as `layouts/shards/list.html`.

- [ ] **Step 2: Write the shards single template**

```html
{{- define "main" }}

<article class="post-single">
  <header class="post-header">
    {{ partial "breadcrumbs.html" . }}
    {{- if not (.Param "hideMeta") }}
    <div class="post-meta">
      {{- partial "post_meta.html" . -}}
    </div>
    {{- end }}
  </header>

  {{- if .Content }}
  <div class="post-content">
    {{ .Content }}
  </div>
  {{- end }}
</article>

{{- end }}{{/* end main */}}
```

Save as `layouts/shards/single.html`.

- [ ] **Step 3: Build and verify no empty title elements, and that content renders**

```bash
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -c '<h2 class="entry-hint-parent">' /tmp/pavelanni-verify/shards/index.html
grep -c '<h1 class="post-title' /tmp/pavelanni-verify/shards/hugo-page-bundles/index.html
grep -o 'Hugo page bundles.*juggling' /tmp/pavelanni-verify/shards/index.html
```

Expected: first two greps print `0` (no title heading elements present — confirming the custom templates are in effect, not the theme defaults). Third grep prints the truncated snippet of the example shard's body, ending in `…` around the 150-character mark (word-boundary truncated, per Hugo's `truncate` function, verified during planning).

- [ ] **Step 4: Commit**

```bash
git add layouts/shards/
git commit -m "feat: add title-less list/single templates for Shards

Theme defaults assume every page has a Title; shards deliberately
don't, so the default templates would render empty heading elements.
These overrides drop the heading and show the truncated body as the
list entry itself."
```

---

### Task 5: Home page panel grid + styling

**Files:**
- Modify: `layouts/index.html`
- Modify: `assets/css/extended/home.css`

**Interfaces:**
- Consumes: `$sectionPage.Description` from Task 2, `content/shards/` pages and nav config from Task 3, the `.Plain | truncate 150` convention from Task 4.
- Produces: final home page markup (`class="home-panels"`, `class="home-panel"`, `class="home-panel-list"`, `class="home-panel-empty"`, `class="home-panel-viewall"`) — no later task depends on these class names, but keep them stable if this page is revisited later.

- [ ] **Step 1: Replace the home template's list rendering with the panel grid**

Replace the full contents of `layouts/index.html` with:

```html
{{- define "main" }}
<!-- Custom home template: navigation hub -->

{{- if (and site.Params.profileMode.enabled .IsHome) }}
{{- partial "index_profile.html" . }}
{{- else }} {{/* if not profileMode */}}

{{- if site.Params.homeInfoParams }}
{{- partial "home_info.html" . }}
{{- end }}

{{- $panels := slice
  (dict "page" (site.GetPage "/projects") "section" "projects")
  (dict "page" (site.GetPage "/blog") "section" "blog")
  (dict "page" (site.GetPage "/shards") "section" "shards")
  (dict "page" (site.GetPage "/texts") "section" "texts")
}}

<div class="home-panels">
  {{- range $panels }}
  {{- $sectionPage := .page }}
  {{- $items := first 3 (where site.RegularPages "Section" .section) }}
  <section class="home-panel">
    <h3><a href="{{ $sectionPage.Permalink }}">{{ $sectionPage.Title }}</a></h3>
    {{- with $sectionPage.Description }}
    <p class="home-panel-description">{{ . }}</p>
    {{- end }}
    {{- if $items }}
    <ul class="home-panel-list">
      {{- range $items }}
      <li>
        <a href="{{ .Permalink }}">
          {{- if .Title }}{{ .Title }}{{ else }}{{ .Plain | truncate 150 }}{{ end -}}
        </a>
      </li>
      {{- end }}
    </ul>
    {{- else }}
    <p class="home-panel-empty">Nothing here yet.</p>
    {{- end }}
    <a class="home-panel-viewall" href="{{ $sectionPage.Permalink }}">View all &rarr;</a>
  </section>
  {{- end }}
</div>

{{- end }}{{/* end profileMode */}}
{{- end }}{{/* end main */}}
```

- [ ] **Step 2: Add panel grid styles**

Append to `assets/css/extended/home.css` (the existing `.home-info`, `.recent-projects`/`.recent-posts`, and `h3` rules can stay — `.recent-projects`/`.recent-posts` are now unused dead CSS but harmless; leave them for this task, cleanup is out of scope):

```css
.home-panels {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin: 2rem 0;
}

.home-panel {
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: var(--entry);
    padding: 1.25rem;
}

.home-panel h3 {
    margin: 0 0 0.4rem 0;
    font-size: 1.2rem;
}

.home-panel h3 a {
    text-decoration: none;
}

.home-panel-description {
    margin: 0 0 0.75rem 0;
    color: var(--secondary);
    font-size: 0.95rem;
}

.home-panel-list {
    list-style: none;
    margin: 0 0 0.75rem 0;
    padding: 0;
}

.home-panel-list li {
    margin-bottom: 0.4rem;
    font-size: 0.95rem;
}

.home-panel-empty {
    margin: 0 0 0.75rem 0;
    color: var(--secondary);
    font-style: italic;
    font-size: 0.95rem;
}

.home-panel-viewall {
    font-size: 0.9rem;
}

@media screen and (max-width: 768px) {
    .home-panels {
        grid-template-columns: 1fr;
    }
}
```

- [ ] **Step 3: Build and verify the panel grid, teaser links, and welcome blurb**

```bash
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -c 'class="home-panels"' /tmp/pavelanni-verify/index.html
grep -o '<h1>Welcome</h1>' /tmp/pavelanni-verify/index.html
grep -c 'href="/projects/ssh_login_monitor/"' /tmp/pavelanni-verify/index.html
grep -c 'href="/shards/hugo-page-bundles/"' /tmp/pavelanni-verify/index.html
grep -c 'View all' /tmp/pavelanni-verify/index.html
```

Expected: `class="home-panels"` count `1`; `<h1>Welcome</h1>` found once (the existing `homeInfoParams` blurb now renders, via the theme's own `home_info.html` partial, for the first time — previously dead due to Task 1's bug); at least one teaser link to a real project and to the example shard; `View all` appears 4 times (once per panel).

Then find the compiled stylesheet and confirm the new CSS shipped:

```bash
STYLESHEET=$(grep -oE '/assets/css/stylesheet\.[a-z0-9]+\.css' /tmp/pavelanni-verify/index.html | head -1)
grep -c 'home-panels' "/tmp/pavelanni-verify${STYLESHEET}"
```

Expected: `1` or more (the new class name appears in the fingerprinted, concatenated stylesheet that PaperMod builds from every file under `assets/css/extended/*.css`).

- [ ] **Step 4: Verify the empty-state panel renders correctly**

Temporarily draft the only shard so the Shards panel has zero items:

```bash
sed -i "s/draft: false/draft: true/" content/shards/hugo-page-bundles/index.md
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -o 'Nothing here yet.' /tmp/pavelanni-verify/index.html
grep -c 'href="/shards/hugo-page-bundles/"' /tmp/pavelanni-verify/index.html
```

Expected: `Nothing here yet.` found once inside the Shards panel; the link count for the drafted shard is `0` (correctly excluded). Then restore it:

```bash
sed -i "s/draft: true/draft: false/" content/shards/hugo-page-bundles/index.md
hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir
grep -c 'href="/shards/hugo-page-bundles/"' /tmp/pavelanni-verify/index.html
```

Expected: `1` (back to normal).

- [ ] **Step 5: Visual check with the dev server**

```bash
hugo server -D
```

Open `http://localhost:1313/` in a browser. Confirm: the Welcome blurb appears at the top, the four panels form a 2×2 grid on a normal-width window and stack to 1 column when the window is narrowed below ~768px, and all four "View all →" links navigate to the correct section pages. Stop the server with Ctrl+C when done.

- [ ] **Step 6: Commit**

```bash
git add layouts/index.html assets/css/extended/home.css
git commit -m "feat: redesign home page as a four-panel navigation hub

Replaces the flat, merged Projects/Blog/Texts feed with a 2x2 grid of
panels (Projects, Blog, Shards, Texts), each with a short description,
up to 3 recent teaser links, and a View all link. Also fixes the
homeInfoParams welcome blurb, which was never rendering due to the
Task 1 template-filename bug."
```

---

## Final full-site verification

- [ ] Run `hugo --minify=false -d /tmp/pavelanni-verify --cleanDestinationDir` one more time after all five tasks and confirm zero warnings/errors beyond the pre-existing, unrelated `languageCode`/`LanguageDirection` deprecation warnings (present before this work started, out of scope to fix here).
- [ ] Run `rm -rf /tmp/pavelanni-verify` to clean up the scratch build directory (it was never part of the repo — `public/` is the real build output and is already gitignored).
