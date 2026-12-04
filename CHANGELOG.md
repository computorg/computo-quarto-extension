# Changelog

## v1.2.0

### New Features

- **Volume and article number**: Computo now numbers its articles, as indexing services such as zbMATH Open require: one volume per year (2022 is Volume 1) and an article number within the volume, in order of publication. They are set in the `citation` block of `_quarto.yml`:

  ```yaml
  citation:
    volume: 5
    issue: 3
  ```

  A published article shows "*Computo*, Volume 5, Article 3" in the HTML title block (under "Published in") and on the PDF title page. Quarto then also cites it as "*Computo* 5 (3)", fills the Google Scholar `citation_volume` and `citation_issue` tags, and adds `volume` and `number` to the BibTeX entry. The `cite-as` shortcode gives "*Computo*, 5(3)". Without `volume`, nothing changes.

### Bug Fixes

- **No month in `cite-as`**: the shortcode is meant to cite a published article with the month and year of publication ("September 2026"), but showed the year only, as Quarto hands filters the date already formatted ("September 3, 2026") rather than as an ISO date. Both forms are now read.

## v1.1.1

### Bug Fixes

- **Bold text not rendered in HTML** (#55, by Johan Larsson): the Open Sans and Oswald imports loaded no weight, so Google Fonts served the regular weight only and bold text looked like plain text. The imports now load the weights and italics used by the theme, and `b`/`strong` are set to 700. Body text stays in the regular weight (400), as it was effectively rendered before: the theme asked for 300, which was never loaded.
- **Abstract too close to the links**: more space between the title block metadata (links, badges) and the abstract in HTML.

## v1.1.0

### Changes

- **Date and DOI in the title block follow the status**: a published article shows its publication date ("Published"), its last modification ("Modified") and its DOI, read from `citation.doi` (the DOI of Computo articles was set there and no longer shown on the page). A submitted or accepted article shows a single "Last updated" date, since its `date` is the date of the last render, and no DOI, since it carries a placeholder.

### Bug Fixes

- **"accepted" in the citation of every article**: Quarto sets the CSL `available-date` of the document to its date, and Pandoc's default style (Chicago author-date, 18th edition) cites an article without volume, issue or pages as "accepted, <date>", which is the case of every Computo article ("*Computo*, accepted, September 3"). The extension now ships `computo.csl`, the same style without that clause, and uses it by default; reference lists are unchanged.
- **Citation box shown on submitted articles**: Quarto's "Citation" appendix ("For attribution, please cite this work as") is now hidden while `status: submitted`, since a submitted article is not citable yet. It appears as soon as the status becomes `accepted` or `published`.

## v1.0.4

### Bug Fixes

- **HTML figures rendered as invisible/black boxes**: R's Cairo-based `svg()` device (used by default for `fig-format: svg`) emulates semi-transparent layers (e.g. `scale_color_viridis(na.value = NA)`, alpha-blended ribbons) via SVG filter chains (`feImage`/`feColorMatrix` compositing groups) that most browsers fail to render correctly, leaving a solid black rectangle in place of the plot. Switched the HTML knitr device to `svglite`, which supports transparency natively without this filter-based workaround.

---

All notable changes to the Computo Quarto extension, from `v0.2.9` to `v1.0.3`.

## Features

- Canonical link filter: automatically generates the canonical link in published HTML output.
- Manuscript status (`draft`/`submitted`/`accepted`/`published`): new `status` metadata field, with a dedicated HTML banner and a neutral PDF header for drafts; default status changed from "draft" to "submitted".
- DOI shown in the PDF of published articles.
- `shields-encode` shortcode: generates DOI badge URLs (shields.io).
- `author-list` shortcode: auto-generates the author list in the README.
- `cite-as` shortcode: "how to cite" line adapted to the manuscript's status (submitted / accepted "in press" / published with month-year).
- AMS math support enabled for both PDF and HTML.
- Shortcodes made available to all formats, including `gfm-commonmark` (generated README).
- Adaptive PDF title banner: now grows to fit long titles instead of clipping them; author affiliations use numbered superscripts.
- GitHub Actions release workflow: automatically publishes a GitHub Release on every version tag.

## Bug Fixes

- Fixed a `lualatex` crash when a math formula appears in a section title.
- Fixed a title color regression in the branded PDF banner.
- Fixed incorrect spacing and stale links in the HTML title metadata block (several successive fixes).
- Removed the redundant `description` metadata field.
- Fixed a malformed version string (`0.3-3` → `0.3.3`).
- **PDF math fonts**: replaced `libertinust1math` with `unicode-math` + Libertinus Math for correct math rendering under `lualatex`.
- **HTML algorithm rendering**: `pseudocode.js` sniffs `MathJax.version` to pick its math backend, which races MathJax 3's asynchronous startup. Depending on timing this either crashed (`MathJax.version.split is not a function`) and left the algorithm empty, or silently dropped all math inside an otherwise-rendered algorithm. Fixed by having `pseudocode.js` use KaTeX (natively and synchronously supported) instead of relying on the page's MathJax.
- **Missing HTML math macros**: `\operatornamewithlimits`, `\llbracket`/`\rrbracket` (`stmaryrd`) and `\sfrac` (`xfrac`) are not defined by MathJax by default (unlike LaTeX), so they rendered as literal text. All four are now defined as MathJax macros.
- **HTML math clobbered by Plotly figures**: every Plotly figure embeds its own legacy MathJax 2.7.5 loader as a fallback. When it runs on a Computo page (which always already loads MathJax 3 with our macro config), it silently reinitializes `window.MathJax` for its incompatible v2 API, breaking every macro above (and any other math) rendered after that point. The redundant legacy loader is now stripped from Plotly's embedded HTML.
- **PDF tables overflowing the page margin**: results tables with long/technical column names (e.g. from a `pandas` Styler) were rendered as unconstrained-width `longtable` and could overflow into the margin. These are now shrunk to fit via `adjustbox`, but only when actually wider than the text column; narrower tables are left untouched.
  - Follow-up fixes: this initially crashed the PDF build for tables without a crossref id (e.g. a bare `knitr::kable(caption=)`), for tables using pandoc's own wide-table paragraph columns (`p{...}`, already sized to fit by pandoc), and for crossref tables authored as `::: {#tbl-x}` (produced a duplicated/nested `\begin{table}`). All three cases are now handled correctly.

## Build / CI / Environment (housekeeping)

- Migrated environment management to `renv` + `micromamba`/`uv`/`reticulate` for R/Python; updated to Python 3.13, latest R, refreshed `renv.lock`.
- Resolved several C library compatibility breaks (`libraqm`/`freetype`/`harfbuzz`) by updating `plotly`/`kaleido`.
- Added `matplotlib`/`ipython` dependencies, fixed a stale CI cache, lightened the Chrome/Quarto CI install.
- Miscellaneous cleanup of `.gitignore` and CI setup scripts.
