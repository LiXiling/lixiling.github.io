# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

Plain HTML + one stylesheet (`style.css`) + small vanilla JS in `main.js` (mobile menu, theme toggle,
clip autoplay, paper-rail arrows, publication search/filter). No CSS framework. Every page must stay
readable without JS (the inline head script adds a `js` class; the mobile menu only collapses under it).
No build step. Deployed to GitHub Pages via GitHub Actions on push to `main`.
Icons are Font Awesome Free 6.5.1 SVGs inlined as `<svg class="icon icon-NAME">` (CC BY 4.0, keep the
licence comment in `<head>`); copy an existing one to reuse it. The only external requests are Google
Fonts: Instrument Sans (headings, name, tagline via `--font-display`), Inter (text), IBM Plex Mono (labels).

## Version Control

Git, with a colocated Jujutsu (`jj`) repo in some checkouts; either works. Prefer `jj` where `.jj/` exists.

## Development

Open any `.html` file directly in a browser — no server needed.

For live reload during editing:
```
npx serve .
# or
python3 -m http.server
```

## Structure

```
index.html          — Home page (bio, research interests, contact)
publications.html   — Full publications list (grouped by year)
style.css           — All shared styles (single file)
main.js             — All shared behavior (single file, loaded with defer)
img/pubs/           — Publication teaser images (webp, ~640px wide, white frames trimmed)
media/              — Short muted research clips (mp4 + jpg poster)
photo.jpg           — Profile photo
mark.svg            — Penguin mark (favicon; same path is inlined as `<svg class="mark">` in nav/footer)
icon.png            — Original penguin PNG (favicon fallback)
robots.txt, sitemap.xml — search engine hints (update sitemap lastmod on content changes)
cv/                 — LaTeX CV sources and the published CV PDF (see below)
.github/workflows/deploy.yml  — GitHub Actions Pages deployment
```

## Customization

Nav, footer and `<head>` are copied into every page (no build step) — change them everywhere at once.

A posts section existed before and was removed while empty; it can be restored from version history.

To add a publication: copy an `<li class="pub">` in `publications.html` (instructions in the comment
above the list). Keep `id`, `data-year`, `data-venue` (= badge text, or `Preprint`) and the year/total
counts in sync. Accepted papers keep their venue badge; end `venue-full` with ", YEAR (to appear)"
(and the rail card's year with "· to appear") until the proceedings are out — the CV picks it up.
The home-page research chips and paper rail link to publications by `#id`; rail cards repeat the
full title and author list, so keep them identical to `publications.html`.

Search: page titles, meta descriptions (≤155 chars), the Person JSON-LD on the home page and the
ScholarlyArticle JSON-LD on the publications page carry the keywords. The publications JSON-LD mirrors
the `<li class="pub">` entries (one ScholarlyArticle per paper); edit it by hand when the list changes.
Keep `sitemap.xml` current.

## Design System (style.css)

Design ideas adapted (without the branding) from the IRL lab site: mono numbered section labels,
publication rows with teaser thumbnails and venue badges, a horizontal paper rail.

Look: flat, no gradients. White page with deliberate colour bands — soft blue (`--band-soft`) behind the
header, publications title and teaching; ink (`--band-ink`) behind the recent-publication cards, whose
cards switch back to base tokens. Text sits on the page between rules; only image cards are boxed.

Tokens in `:root` (single accent, no second brand colour):
- `--accent` / `--accent-soft` / `--on-accent` — links, badges, labels, primary button
- `--ground` / `--surface` / `--surface-2` / `--thumb-bg` — page, cards, wells, image tiles
- `--text` / `--muted` / `--faint`, `--line` / `--line-strong`

Key classes: `.wrap`, `.band`, `.eyebrow[data-index]`, `.section-head`, `.intro`,
`.theme`, `.rail` + `.paper`, `.sheet` + `.rows`, `.timeline`, `.feature`, `.course-grid` + `.course`,
`.page-head`, `.pub`, `.badge`, `.chip`, `.btn`, `.icon`, `.site-nav` + `.nav-menu` + `.nav-toggle`.

Purpose: a researcher profile for job and internship applications. Lead with research, publications
and experience; keep the tone factual (no vanity metrics or filler news).

Dark mode: `prefers-color-scheme` plus a manual toggle that sets `data-theme` on `<html>` (saved in
localStorage, applied by an inline script in `<head>`).
Dark tokens are defined twice (`[data-theme="dark"]` and the media query) — keep them in sync.
A `@media print` block forces light tokens and hides navigation for save-as-PDF.
Text colors meet WCAG AA on every surface; check contrast when changing tokens. Use American spelling.

## CV (`cv/`)

LaTeX CV in the style of the SheetsResume.com template (one column, EB Garamond from `cv/fonts/`, OFL),
built from one source into two PDFs (`make` in `cv/`, output in `cv/build/`, git-ignored).
`make publish` copies the one-page CV to `cv/Maximilian_Xiling_Li_CV.pdf`, which is committed and
linked from the website (opens in a new tab) — rerun it after any CV or publication change so it
doesn't go stale. The academic CV is built but not published; use it for academic applications. Variants:
`resume-sheets` — one-page industry résumé (compact paper entries, no summary), `resume-research` —
one-page research-internship résumé (`\ifresearch`: short profile, robot learning papers before education,
older roles in one line, hands-on skills; not published) and `cv-sheets` — full academic CV (all papers,
teaching, supervision).

- `profile.tex` — contact details and `\CVselectedpubs` (résumé paper ids)
- `content.tex` — all CV text, written with semantic macros; `\ifresume` / `\ifacademic` for variants;
  `\Todo{...}` prints red for missing info
- `pubs.tex` — generated by `gen_pubs.py` from `publications.html` (git-ignored, never edit by hand)
- `cvcommon.tex` — shared logic; `style-sheets.tex` — the design
- Keep the résumé to one page: check `pdfinfo build/resume-sheets.pdf` after edits.
- Engine: XeLaTeX. Use real Unicode dashes (– —) in content.
  This machine lacks `texlive-xetex`, so the system xelatex format is stale; install it, or build a
  format with `xetex -ini -etex -jobname=xelatex -progname=xelatex '*xelatex.ini'` and pass its
  directory via `TEXFORMATS=<dir>: make`.
  This works (2026-11-24): build the format into any directory, then `TEXFORMATS=<dir>: make publish`.

## Deployment

Push to `main` — GitHub Actions deploys. The workflow assembles `_site/` from the repo minus `cv/`
sources, `CLAUDE.md` and git files, then adds the CV PDF; new top-level site files are included
automatically.
Requires GitHub Pages enabled in repo settings with source set to **GitHub Actions**.
