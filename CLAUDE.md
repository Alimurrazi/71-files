# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A series of standalone, static HTML reports about the 1971 Bangladesh Liberation War (economic causes, military planning, Operation Searchlight, etc. — up to ~10 reports planned). There is no build system, package manager, bundler, or test suite — every report is a single self-contained `.html` file, opened directly in a browser (`file://`) or served as static files. There is nothing to build, lint, or test; verification is done by opening the page in a browser and checking it renders/behaves correctly.

## Structure

- `index.html` — series landing page. Lists every report as a card; live reports link out, unbuilt ones are marked "Planned". Add one card here per new report.
- `shared/report-theme.css` — the shared design system (typography, layout, color tokens, chart-card/table/footnote/blockquote styles) used by every report page. Edit this file, not per-page `<style>` blocks, when changing something that should apply across the whole series.
- `two_wings_report.html` — the first report (economic disparity between East and West Pakistan, 1947–1971), and the reference implementation for the conventions below.

## Conventions for building a new report

Each report is a single HTML file that:
- Links `shared/report-theme.css` (`<link rel="stylesheet" href="shared/report-theme.css">`) instead of inlining the design system.
- Loads its own fonts (Google Fonts: Source Serif 4, IBM Plex Sans, IBM Plex Mono) and Chart.js 4.4.1 via the cdnjs CDN — these stay per-report, not shared.
- Gets a card added to `index.html`.

Content structure, established in `two_wings_report.html`:
- Sections are lettered (`A`, `B`, `C`, ...) via `.chapter-letter`/`.chapter-title`, with a sticky jump nav (`.toc-nav`) linking to each section's `#sec-x` anchor, and an italic one-line dek (`.gist`) under each section heading.
- Paragraphs are numbered with `<p class="para"><span class="n">N</span>...</p>`, restarting at 1 within each lettered section.
- Key figures are wrapped in `<span class="fig">...</span>` so numbers visually pop out of dense prose; the single most load-bearing sentence per paragraph is wrapped in `<strong>`.
- Footnotes are `<sup class="fn">N</sup>` markers matching `<ol>` items in a `.footnotes` block at the end of `<main>`. Numbering is sequential in the order footnotes were added to the page — it does not need to match the original source document's footnote numbers, and does not need to match the physical order footnotes appear in the page (later sections have used lower numbers than earlier ones when content was added incrementally).
- A `.colophon` block at the very end documents sourcing/editing notes for the report.

Color system (`shared/report-theme.css`): a two-tone accent system, `--accent-a`/`--accent-b` (default green/rust), with `.tone-a`/`.tone-b` utility classes for two-sided comparisons (e.g. East vs. West, or two opposing military forces). A report needing a different color pairing overrides `--accent-a`/`--accent-b` in its own `<style>` block rather than editing the shared file.

Charts (Chart.js, inline per report, not shared):
- Wrap chart creation in `document.fonts.ready.then(() => { ... })`. Creating charts before the IBM Plex Mono webfont finishes loading causes Chart.js to mis-measure legend text and silently misrender/overlap legend items until something forces a re-layout.
- Give every multi-dataset chart an explicit visible `legend` config — do not set `legend:{display:false}` on a chart with more than one dataset, or it becomes unclear which color maps to which series.

## Git / push access

Remote is `https://github.com/Alimurrazi/71-files.git`, authenticated via `gh auth git-credential` (configured in `~/.gitconfig`). Two `gh` accounts may be logged in on this machine (`Alimurrazi` and `alimurrazi-alt`) — push access requires **`Alimurrazi`** to be the *active* `gh` account. If `git push` fails with a 403 permission error, check `gh auth status` and run `gh auth switch --user Alimurrazi` if the wrong account is active.
