# Obsidian Web Clipper Templates for Scientific Articles

[![Release](https://img.shields.io/github/v/release/js-c137/obsidian-web-clipper-templates)](https://github.com/js-c137/obsidian-web-clipper-templates/releases/latest)
[![License: MIT](https://img.shields.io/github/license/js-c137/obsidian-web-clipper-templates)](LICENSE)
[![Stars](https://img.shields.io/github/stars/js-c137/obsidian-web-clipper-templates?style=social)](https://github.com/js-c137/obsidian-web-clipper-templates/stargazers)

Clip a journal article into Obsidian with one click and get a clean literature note: the article's metadata as properties, the full text with equations as LaTeX, the reference list, and space for your own notes.

17 templates for the [Obsidian Web Clipper](https://obsidian.md/clipper) cover 16 publishers. Each one is matched to its site automatically, and every note gets the same properties in the same order, so Dataview queries and Bases work across your whole library.

## What a clipped note looks like

From [Dou et al. (2016)](https://ieeexplore.ieee.org/document/7445183), IEEE Geoscience and Remote Sensing Letters, saved as `Dou et al. (2016).md` (shortened):

```markdown
---
title: "An Aeromagnetic Compensation Coefficient-Estimating Method Robust to Geomagnetic Gradient"
authors: ["Zhenjia Dou", "Qi Han", "Xiamu Niu", "Xiang Peng", "Hong Guo"]
journal: "IEEE Geoscience and Remote Sensing Letters"
volume: "13"
issue: "5"
pages: "611-615"
published: 2016-05-01
doi: "10.1109/LGRS.2015.2512927"
keywords: ["Aeromagnetic compensation", "coefficient estimation", "geomagnetic field", "geomagnetic gradient"]
status: "unread"
tags: ["literature/ieee"]
---
## Calibration Flight and Analysis

... the aircraft is supposed to perform a set of maneuvers including $\pm 10^{\circ}\ \text{rolls}$,
$\pm 5^{\circ}\ \text{pitches}$, and $\pm 5^{\circ}\ \text{yaws}$ in four cardinal headings ...

$$
H_{E}=H_{E0}+n_{x}\cos\alpha+n_{y}\cos\beta+n_{z}\cos\gamma\tag{5}
$$

## References

1. W. E. Tolles and J. D. Lawson, "Magnetic compensation of MAD equipped aircraft", 1950.
```

## Supported publishers

| Publisher | Site | Notes |
|---|---|---|
| Elsevier | sciencedirect.com | plus a manual-only alternate template for awkward pages |
| AGU / Wiley | onlinelibrary.wiley.com | current and early-2000s papers |
| Springer Nature | link.springer.com | |
| Taylor & Francis | tandfonline.com | |
| Oxford Academic | academic.oup.com | |
| GeoScienceWorld | pubs.geoscienceworld.org | |
| AIP Publishing | pubs.aip.org | RSI, AIP Advances, JAP, ASA journals |
| IEEE Xplore | ieeexplore.ieee.org | needs `ieee-prep.user.js` |
| IOPscience | iopscience.iop.org | needs `iop-prep.user.js` |
| arXiv | arxiv.org/html | HTML view; needs `arxiv-prep.user.js` |
| MDPI | mdpi.com | |
| Copernicus / EGU | *.copernicus.org, EGUsphere | |
| Frontiers | frontiersin.org | |
| PNAS | pnas.org | |
| Science | science.org | |
| ESS Open Archive | essopenarchive.org | preprints |

Full text needs open access or a subscription. On an abstract-only page you still get the metadata, abstract and references, and the note links the PDF.

## Quick start

1. Install the [Obsidian Web Clipper](https://obsidian.md/clipper) in your browser.
2. Download the zip from the [latest release](https://github.com/js-c137/obsidian-web-clipper-templates/releases/latest) and unzip it.
3. In the Web Clipper: **Settings → Templates → Import**, and choose the `.json` files for the publishers you read.

Open an article and clip it. The matching template is picked from the page address.

**IEEE, IOP and arXiv** also need a small userscript, because those sites keep equations, keywords or references where the clipper cannot read them. Install [Tampermonkey](https://www.tampermonkey.net/), add the matching `*-prep.user.js` file, and in Chrome turn on **Allow User Scripts** for Tampermonkey (`chrome://extensions` → Tampermonkey → Details). Reload the article before clipping; the Tampermonkey icon shows a red **1** when the script is active.

Notes are saved to `Research/Literature`. To use another folder, change **Note location** in each template's settings.

---

## Frontmatter schema

Every template writes the same properties in the same order, so all notes in `Research/Literature` look alike in Obsidian and share one type per property name. A field the publisher does not provide is left empty rather than omitted.

| # | Property | Type | Notes |
|---|---|---|---|
| 1 | `title` | text | |
| 2 | `authors` | multitext | |
| 3 | `journal` | text | `arXiv` / `ESS Open Archive (preprint)` for preprints |
| 4 | `volume` | text | |
| 5 | `issue` | text | |
| 6 | `pages` | text | page range |
| 7 | `article_number` | text | e-locator / article number (AGU, IOP, MDPI, PNAS, Springer) |
| 8 | `published` | date | `YYYY-MM-DD` via `\|date:"YYYY-MM-DD"`; month-only sources become day 01; unparseable text is kept as-is |
| 9 | `doi` | text | |
| 10 | `source_url` | text | |
| 11 | `pdf_url` | text | `citation_pdf_url` where the page has it |
| 12 | `abstract` | text | |
| 13 | `keywords` | multitext | |
| | *publisher extras* | | arXiv: `arxiv_id`, `version`, `primary_category`, `categories`, `journal_ref`, `journal_doi`, `comments`. IEEE: `published_online`, `ieee_article_number`, `ieee_keywords` |
| 14 | `clipped_date` | date | |
| 15 | `status` | text | `unread` |
| 16 | `tags` | multitext | `literature/<publisher>` |

Names changed in Oct 2026: `date` → `published` (GSW, OUP, ScienceDirect, Frontiers, IEEE, T&F); `volume_issue` → `volume` + `issue` (AGU, Copernicus, Science.org). Notes clipped before then keep the old names.

---

## Templates

The property tables below cover the first eight templates. Notes on the others (AIP, IEEE, IOP, arXiv, Copernicus, Frontiers, ESSOAr, Taylor & Francis) are in [CLAUDE.md](CLAUDE.md#publisher-notes).

### 1. `ScienceDirect Article`
**Trigger:** `/^https?:\/\/(www\.)?sciencedirect\.com\/science\/article\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `.author-group .react-xocs-alternative-link` | Handles `<button>` and `<a>` author types |
| `journal` | `.publication-volume .anchor-text\|first` | First anchor-text in header |
| `volume` | `.publication-volume .text-xs\|split:", "\|first` | First segment of combined field |
| `published` | `meta:name:citation_publication_date\|split:"/"\|join:"-"\|date` | Reformatted to YYYY-MM-DD |
| `pages` | `.publication-volume .text-xs\|split:", "\|last` | Last segment of combined field |
| `doi` | `.doi` | CSS selector on visible DOI element |
| `abstract` | `.abstract.author` with `remove_html:h2` | Full text, not meta truncation |
| `keywords` | `.keywords-section .keyword span` | Returns array |

**Body sections:** Abstract → Highlights → Article Content (`.Body` with `remove_html:figure` and `remove_html:svg`) → Figure Captions (`.Body .figure.text-xs` with `remove_html:ol`) → References (`ol.references li`)

**Filename format:** `Watson et al. (2017).md`

---

### 2. `AGU Article`
**Trigger:** `/^https?:\/\/([a-z0-9-]+\.)?onlinelibrary\.wiley\.com\/doi\//` (regex)

One template covers both current AGU papers and early-2000s papers: Wiley serves both on the same page layout (checked Oct 2026 on GRL 29(1), 2002, and GRL 52(1), 2025). Paragraph numbers on older papers (`[2] `, `span.paraNumber`) are removed from Article Content.

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `.loa-authors-trunc .author-name.accordion-tabbed__control` | Scoped to deduplicate DOM copies |
| `journal` | `meta:name:citation_journal_title` | Meta tag — stable across Wiley journals |
| `volume` / `issue` | `.volume-issue\|first`, split on `Volume ` / `Issue ` | from e.g. `"Volume 20, Issue 1"` |
| `published` | `.epub-date` | e.g. `"21 December 2018"` |
| `doi` | `meta:name:citation_doi` | Clean DOI without URL prefix |
| `abstract` | `.article-section__abstract .article-section__content\|first` | Scoped to exclude Plain Language Summary |
| `keywords` | `.keywords .rlist--inline .badge-type` | Grandparent-scoped to avoid DOM duplicates |

**Body sections:** Abstract → Plain Language Summary *(conditional — omitted if absent)* → Article Content (`.article-section__full .article-section__content` joined, with `remove_html:figure` to strip inline figures) → Figure Captions (`.figure figcaption` with `remove_html:a` to strip junk links) → References (`.article-section__references ul` with `remove_html:div` to strip ADS/WoS/Scholar junk links)

**Author count detection:** Uses `|slice:2,3` to test for a third author — if the slice returns a value, `et al.` is used. Uses `|slice:1,2|first` to extract the second author's last name for the two-author format.

**Filename format:** `Searle et al. (2018).md`

---

### 3. `Springer Article`
**Trigger:** `/^https?:\/\/([a-z0-9-]+\.)?springer\.com\/article\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `selector:.c-article-title` | DOM selector — avoids journal name suffix appended by `{{title}}` preset |
| `authors` | `.c-article-author-list__item > a` | Direct `<a>` child — strips ORCID and affiliation number siblings |
| `journal` | `meta:name:citation_journal_title` | Meta tag — clean and stable |
| `volume` | `meta:name:citation_volume` | Separate meta tag |
| `issue` | `meta:name:citation_issue` | Separate meta tag |
| `article_number` | `meta:name:citation_firstpage` | Springer uses article numbers, not page ranges |
| `published` | `meta:name:dc.date` | Online publication date (= "Published" on the page) |
| `doi` | `meta:name:citation_doi` | Clean DOI without URL prefix |
| `abstract` | `#Abs1-section .c-article-section__content` with `remove_html:figure` | Strips graphical abstract image and AI alt-text block |

**Body sections:** Abstract → Article Content (`.main-content` with `remove_html:figure` and `strip_attr:title`) → Figure Captions (`.c-article-section__figure[id^="figure-"]` joined, with `remove_html:span`, `remove_html:svg`, `remove_html:a`) → References (`.c-article-references__text` joined)

**Citation handling:** Springer encodes full reference text as `title` attributes on inline citation `<a>` tags. These contain newlines which break markdown link syntax in Obsidian. `strip_attr:title` removes the broken tooltips while preserving citation author-year text and keeping the reference list intact with DOI links.

**Figure captions note:** Figure captions include label and description text. Images and full-size links are excluded from the caption list due to parser limitations with URL-injection in filter chains. The figures appear inline within Article Content at their natural reading positions.

**Filename format:** `Fujii et al. (2018).md`

---

### 4. `Science.org Article`
**Trigger:** `/^https?:\/\/(www\.)?science\.org\/doi\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `article header a[href^="#con"]` | Anchor links to contributor sections — ordered and deduplicated |
| `journal` | `meta:name:citation_journal_title` | Meta tag |
| `volume` / `issue` / `pages` | `.core-self-citation [property="volumeNumber"]`, `issueNumber`, `pageStart`-`pageEnd` | Tagged elements in the header citation (checked Oct 2026) |
| `published` | `article header .core-date-published` | e.g. `"3 January 2020"` |
| `doi` | `article header a[href^="https://doi.org/10."]\|first\|split:"DOI: "\|last` | Extracted from visible DOI link |

**Body sections:** Abstract (`#abstract` with heading tags removed) → Article Content (`.core-container:has([role="doc-acknowledgments"])` with `remove_html:figure` — conditional fallback to `{{content}}` preset for simpler article layouts) → References (`#bibliography .label` and `.citation-content` joined)

**Author count detection:** Checks for `article header a[href="#con3"]` (3rd contributor link) then `a[href="#con2"]` — each contributor has a sequential anchor `#con1`, `#con2`, etc.

**Filename format:** `Smith et al. (2020).md`

---

### 5. `PNAS Article`
**Trigger:** `/^https?:\/\/(www\.)?pnas\.org\/doi\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `article header a[href^="#con"]` | Anchor links to contributor sections — same Highwire pattern as Science.org |
| `journal` | `meta:name:citation_journal_title` | Meta tag |
| `volume` | `meta:name:citation_volume` | Meta tag |
| `issue` | `meta:name:citation_issue` | Meta tag |
| `article_number` | `meta:name:citation_firstpage` | PNAS uses article numbers (e.g. `e2401440121`) stored in firstpage |
| `published` | `article header .core-date-published` | e.g. `"June 25, 2024"` |
| `doi` | `meta:name:citation_doi` | Meta tag |
| `abstract` | `#abstract` with `remove_html:h2` | Full abstract text, heading stripped |

**Body sections:** Significance (`#significance` with `remove_html:h2` — PNAS-specific plain-language significance statement) → Abstract → Article Content (`.core-container:has([role="doc-acknowledgments"])` with `remove_html:figure`) → References (`#bibliography .citation-content` joined)

**Platform:** Highwire Press — same underlying platform as Science.org. Author anchors follow the `#con1`, `#con2`, `#con3` sequential pattern; `.core-date-published`, `.core-container`, `#bibliography`, and `#abstract` CSS identifiers are shared across both platforms.

**Author count detection:** Same as Science.org — checks for `article header a[href="#con3"]` (3rd contributor anchor) then `a[href="#con2"]` for 1/2/3+ author branching.

**Filename format:** `Smith et al. (2024).md`

---

### 6. `GeoScienceWorld Article`
**Trigger:** `/^https?:\/\/pubs\.geoscienceworld\.org\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `.al-author-name .linked-name` | Author name links in header |
| `journal` | `meta:name:citation_journal_title` | Meta tag |
| `volume` | `meta:name:citation_volume` | Meta tag |
| `issue` | `meta:name:citation_issue` | Meta tag |
| `pages` | `.ww-citation-primary\|split:": "\|last\|split:"."\|first` | Extracted from citation string — splits after colon, strips trailing period |
| `doi` | `meta:name:citation_doi` | Meta tag |
| `abstract` | `section.abstract` with `remove_html:h2` | Strips "Abstract" heading, keeps full text |
| `published` | `meta:name:citation_publication_date\|split:"/"\|join:"-"\|date` | Reformatted to YYYY-MM-DD |

**Body sections:** Abstract → Article Content (`.article-body` with `remove_html:figure`) → References (`.ref-list .ref-content` joined)

**Author count detection:** Uses `|slice:2,3` to test for a third author — if the slice returns a value, `et al.` is used.

**Filename format:** `Chen et al. (2023).md`

---

### 7. `Oxford Academic (OUP) Article`
**Trigger:** `/^https?:\/\/academic\.oup\.com\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `{{title}}` | Preset variable |
| `authors` | `.al-author-name .linked-name` | Same class as GeoScienceWorld — both use Silverchair platform |
| `journal` | `meta:name:citation_journal_title` | Meta tag |
| `volume` | `meta:name:citation_volume` | Meta tag |
| `issue` | `meta:name:citation_issue` | Meta tag |
| `pages` | `.ww-citation-primary\|split:"Pages "\|last\|split:","\|first` | Extracted from citation string |
| `doi` | `meta:name:citation_doi` | Meta tag |
| `abstract` | `section.abstract` with `remove_html:h2` | Strips "Abstract" heading |
| `keywords` | `.kwd-group .kwd-main` | Returns array |
| `published` | `meta:name:citation_publication_date\|split:"/"\|join:"-"\|date` | Reformatted to YYYY-MM-DD |

**Body sections:** Abstract → Article Content (`{{content}}` preset — OUP article body is cleanly extractable without CSS targeting) → References (`.ref-list .mixed-citation` joined)

**Author count detection:** Uses `:nth-child(3)` and `:nth-child(2)` on `.al-authors-list` to test for 3rd and 2nd authors respectively.

**Filename format:** `Tivey et al. (2021).md`

---

### 8. `MDPI Article`
**Trigger:** `/^https?:\/\/(www\.)?mdpi\.com\/\d{4}-\d{3}[\dX]\//` (regex)

| Property | Source | Notes |
|---|---|---|
| `title` | `selector:h1` | DOM selector — `{{title}}` appends journal name on MDPI |
| `authors` | `span[itemprop="author"] span[itemprop="name"]` | Schema.org name spans scoped to author context |
| `journal` | `meta:name:citation_journal_title` | Meta tag |
| `volume` | `meta:name:citation_volume` | Meta tag |
| `issue` | `meta:name:citation_issue` | Meta tag |
| `article_number` | `{{url\|split:"/"\|last}}` | Last URL segment — MDPI has no `citation_firstpage` meta tag |
| `published` | `meta:name:citation_publication_date` | Format `YYYY-MM-DD` |
| `doi` | `meta:name:citation_doi` | Meta tag |
| `abstract` | `#html-abstract .html-p` | Paragraph div inside abstract section |
| `keywords` | `#html-keywords .html-keywords-link` | Keyword anchor elements |

**Body sections:** Abstract → Keywords → Article Content (`#article-contents` — MDPI renders the complete article on the abstract page, including inline figures with full HTTPS image URLs, captions, and a numbered reference list)

**Author count detection:** Uses CSS adjacent sibling selector on `<head>` meta tags — `meta[name="citation_author"] + meta[name="citation_author"] + meta[name="citation_author"]` reliably detects 3+ authors because MDPI groups all citation_author meta tags consecutively.

**Image notes:** MDPI figure images use full HTTPS CDN URLs (`mdpi-res.com`) and load directly in Obsidian without any URL fixing. Figures appear inline within Article Content at their reading positions.

**Filename format:** `Zhao et al. (2025).md`

---

## Template Comparison

| Feature | ScienceDirect | AGU/Wiley | Springer | Science.org | PNAS | GSW | OUP | MDPI |
|---|---|---|---|---|---|---|---|---|
| Title | ✅ preset | ✅ preset | ✅ DOM selector | ✅ preset | ✅ preset | ✅ preset | ✅ preset | ✅ DOM selector |
| Authors (ordered) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Journal | ✅ | ✅ meta | ✅ meta | ✅ meta | ✅ meta | ✅ meta | ✅ meta | ✅ meta |
| Volume/Issue | ✅ split | ✅ combined | ✅ separate | ✅ combined | ✅ separate | ✅ separate | ✅ separate | ✅ separate |
| Published date | ✅ meta | ✅ DOM | ✅ DOM positional | ✅ DOM | ✅ DOM | ✅ meta | ✅ meta | ✅ meta |
| DOI | ✅ DOM | ✅ meta | ✅ meta | ✅ DOM split | ✅ meta | ✅ meta | ✅ meta | ✅ meta |
| Abstract (full) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Keywords | ✅ | ✅ | ❌ not in HTML | ❌ | ❌ | ❌ | ✅ | ✅ |
| Highlights | ✅ | — | — | — | — | — | — | — |
| Significance Statement | — | — | — | — | ✅ PNAS-specific | — | — | — |
| Plain Language Summary | — | ✅ conditional | — | — | — | — | — | — |
| Article Content | ✅ sections | ✅ sections | ✅ clean text | ✅ conditional | ✅ conditional | ✅ body | ✅ preset | ✅ full page |
| Inline figures | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ HTTPS |
| Separate figure list | ✅ | — | ✅ labels only | — | — | — | — | — |
| References | ✅ | ✅ no junk links | ✅ with DOI | ✅ | ✅ | ✅ | ✅ | ✅ numbered |
| Filename format | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` | `Surname (Year)` |

---

## Installation

1. Install the [Obsidian Web Clipper](https://obsidian.md/clipper) browser extension
2. Open the extension → **gear icon** → **Templates** → **New Template**
3. Click the **`...`** menu → **Import** (or paste JSON directly if your version supports it)
4. Paste the contents of the relevant `.json` template file
5. Navigate to a supported article page. The matching template is selected automatically from the page address (see below)

### Automatic template selection

Each template has a `triggers` list. The Web Clipper treats a plain-text trigger as a prefix of the full URL (it must start with `https://`), and a trigger wrapped in `/.../` as a regular expression. All templates here use regex triggers so that `www.` and journal subdomains (for example `se.copernicus.org`) match.

- Plain-text triggers are checked first, then regex triggers in the order of your template list. If nothing matches, the template at the top of the list is used.
- `sciencedirect-alternate.json` has no trigger: pick it by hand when the standard ScienceDirect template fails on a page.
- After changing a trigger in a `.json` file, re-import the template (or edit the trigger in the extension settings). The extension keeps its own copy and does not read these files.

---

## Requirements

| Requirement | Details |
|---|---|
| Obsidian Web Clipper | v1.0.0 or later (for conditional logic support) |
| Obsidian | v1.7.2 or later |
| Browser | Chrome, Firefox, Safari, Edge, Brave, Arc |
| Access | Full-text institutional or open-access required for article body |

---

## Known Limitations

- **ScienceDirect CSS selectors** — `.Body`, `.figure.text-xs`, `.Bibliography` etc. may break if Elsevier updates their HTML structure. Re-inspect and update the affected class name in the template editor if a field stops populating.

- **AGU author count** — the `.loa-authors-trunc` container may truncate very large author lists. If authors are missing, inspect the full author list container and update the parent selector.

- **AGU Plain Language Summary** — rendered conditionally using `{% if %}` logic. Requires Web Clipper ≥ v1.0.0.

- **AGU figure images** — Wiley serves figure images at relative `/cms/asset/...` paths. The Web Clipper template system has no filter to prepend a base domain to relative URLs inside captured HTML, so embedded figure images cannot be made to load in Obsidian. The Figure Captions section captures the "Figure N" label and full caption text; the images themselves are excluded. This is the same fundamental limitation as Springer figure images.

- **Springer citation links** — inline citation `<a>` tags carry multiline `title` attributes containing the full reference text, which break markdown link syntax. `strip_attr:title` removes all title attributes from the article content, which cleans up the links but also removes any other title-based tooltips.

- **Springer figure images** — figure images are not rendered in the Figure Captions section due to parser limitations (injecting `https:` into `//`-prefixed protocol-relative URLs requires `split/join` after `|markdown`, a chain that causes empty output). Figures do appear inline in Article Content. As a workaround, add a CSS snippet to your vault to constrain figure image widths: `.markdown-preview-view img { max-width: 600px; }`.

- **Springer pages vs article number** — `citation_firstpage` holds the first page for paginated articles and the article number otherwise. `pages` is filled only when `citation_lastpage` exists; `article_number` only when it does not.

- **Springer keywords** — Springer Nature does not expose keywords in the HTML. This field is absent from the Springer template.

- **Science.org article body** — uses a `has([role="doc-acknowledgments"])` CSS selector to target the main content container. If the article lacks an acknowledgments section, the template falls back to the `{{content}}` preset, which may include navigation and sidebar content.

- **PNAS article body** — uses the same `.core-container:has([role="doc-acknowledgments"])` selector as Science.org, since both run on the Highwire Press platform. Articles without an acknowledgments section will produce an empty Article Content section — in that case, switch to the `{{content}}` preset as a fallback.

- **PNAS Significance section** — most PNAS research articles include a Significance statement (`#significance`), but Brief Reports, Letters, and some other article types do not. If the Significance section is empty in the note, the `#significance` selector simply returns nothing; no error occurs.

- **GeoScienceWorld / OUP pages** — extracted from the visible `.ww-citation-primary` citation string using `split/join` chaining. If the citation format changes (e.g. for Advance Articles without page numbers), the field may return an unexpected value.

- **OUP article body** — uses the `{{content}}` preset, which works cleanly for most Oxford Academic articles. For articles with complex supplementary layouts, some peripheral content may be included.

- **MDPI article content** — `#article-contents` includes the full article from abstract through references on a single page. The abstract and keywords therefore appear both in their dedicated frontmatter sections at the top of the note and again inline within Article Content. This is intentional — the dedicated sections provide clean frontmatter while the article content provides the full reading experience.

- **MDPI trigger** matches article pages only (`mdpi.com/<ISSN>/...`), so journal homepages, author pages and search results no longer select the MDPI template.

---

## File Structure

```
obsidian-web-clipper-templates/
├── README.md
├── CLAUDE.md                        ← maintainer notes: selectors and quirks per publisher
├── LICENSE
├── sciencedirect-article.json       ← Elsevier / ScienceDirect
├── sciencedirect-alternate.json     ← ScienceDirect, manual fallback (no trigger)
├── agu-article.json                 ← AGU / Wiley Online Library
├── springer-article.json            ← Springer Nature
├── tandf-article.json               ← Taylor & Francis Online
├── oup-article.json                 ← Oxford Academic
├── gsw-article.json                 ← GeoScienceWorld
├── aip-article.json                 ← AIP Publishing
├── ieee-article.json                ← IEEE Xplore (with ieee-prep.user.js)
├── iop-article.json                 ← IOPscience (with iop-prep.user.js)
├── arxiv-article.json               ← arXiv HTML view (with arxiv-prep.user.js)
├── mdpi-article.json                ← MDPI
├── copernicus-egu-article.json      ← Copernicus / EGU journals and EGUsphere
├── frontiers-article.json           ← Frontiers
├── pnas-article.json                ← PNAS
├── science-org-article.json         ← Science
├── essoar-article.json              ← ESS Open Archive preprints
├── ieee-prep.user.js                ← userscripts (Tampermonkey)
├── iop-prep.user.js
├── arxiv-prep.user.js
├── mathml-to-latex.user.js          ← optional: MathML to LaTeX on other sites
└── fix_math.py                      ← optional: fix MathML left in existing notes (needs pandoc)
```

---

## Vault Integration

All templates save to `Research/Literature` and are designed for use with:

- **Dataview** — all frontmatter fields are typed correctly (`text`, `multitext`, `date`) for querying
- **Zotero / Citations plugin** — `doi` field enables citekey linking; filename format `Surname (Year)` matches common citekey conventions
- **Status tracking** — `status: unread` field supports reading pipeline queries

Example Dataview query to list unread papers by journal:

```dataview
TABLE authors, journal, published, doi
FROM "Research/Literature"
WHERE status = "unread"
SORT published DESC
```

---

## Development Notes

These templates were built by iterative live DOM inspection on real article pages using browser DevTools console queries. Each selector was verified against multiple articles before inclusion. The approach prioritizes CSS selector variables over preset variables (`{{author}}`, `{{description}}`) wherever the preset variables were found to truncate or fail on these specific platforms.

Key techniques used:

- `selectorHtml` + `|markdown|trim` for full HTML-to-Markdown conversion of rich content blocks
- `|join:"\n\n"` to collapse multi-element arrays before markdown conversion (avoids `["...", "..."]` array notation in output)
- `remove_html:div` on reference list containers to strip database link blocks (ADS, Web of Science, Google Scholar) while preserving citation text and DOI links (AGU)
- `remove_html:figure` to strip inline figure containers from article body text, keeping body text clean (ScienceDirect, Springer, GSW, Science.org)
- `remove_html:h2` to strip section headings from abstract containers that include them
- `strip_attr:title` to remove tooltip text from citation links where `title` attributes contain newlines that break markdown link syntax (Springer)
- `|split:", "|slice:N,M|join` chaining to extract individual components from combined volume/date/pages strings
- Direct child combinator `selector:.parent > .child` to target specific elements while excluding adjacent siblings (Springer author list)
- `|slice:N,M` to detect whether an Nth author exists — used for 1/2/3+ author branching in GeoScienceWorld
- `meta[name="citation_author"] + meta[name="citation_author"] + meta[name="citation_author"]` — CSS adjacent sibling selector on consecutive meta tags to count authors without DOM traversal (MDPI); confirmed reliable because MDPI groups all citation_author meta tags consecutively in `<head>`
- `span[itemprop="author"] span[itemprop="name"]` — Schema.org microdata selectors as an alternative to class-based author selectors where classes are dynamically generated (MDPI)
- `{{url|split:"/"|last}}` — URL decomposition to extract the article number from the URL path when no `citation_firstpage` meta tag is available (MDPI)
- `{% if selectorHtml:X %}...{% endif %}` conditional blocks to suppress empty optional sections (AGU Plain Language Summary, Science.org body selector fallback)
- `meta:name:citation_*` tags as preferred source over DOM selectors wherever available — more stable across site redesigns

---

## Tested on

| Template | Journals | When | How |
|---|---|---|---|
| ScienceDirect, AGU, PNAS, MDPI | Marine Geology, G-Cubed, Geophysical Research Letters, Journal of Geophysical Research, Earth and Planetary Science Letters, Journal of Marine Science and Engineering, PNAS | May 2026 | clipped in Obsidian |
| IEEE Xplore | IEEE Geoscience and Remote Sensing Letters | Nov 2026 | clipped in Obsidian |
| IEEE Xplore | IEEE Sensors Journal | Oct 2026 | live page checked |
| AGU / Wiley | Geophysical Research Letters (2002 and 2025 papers) | Oct 2026 | live page checked |
| Springer | Marine Geophysical Research (2016 and 2026 papers) | Oct 2026 | live page checked |
| IOPscience | Measurement Science and Technology | Oct 2026 | live page checked |
| arXiv | arXiv HTML (cs.RO) | Oct 2026 | live page checked |
| MDPI | Sensors | Oct 2026 | live page checked |
| Science.org | Science | Nov 2026 | live page checked |
| Copernicus / EGU | Geoscientific Instrumentation, Methods and Data Systems; Ocean Science | Nov 2026 | live page checked |
| Frontiers | Frontiers in Marine Science | Nov 2026 | live page checked |
| Taylor & Francis | Marine Georesources & Geotechnology | Nov 2026 | live page checked |
| AIP Publishing | Review of Scientific Instruments; AIP Advances | Nov 2026 | live page checked |

"Live page checked" means the selectors were inspected on a real article page (for Springer, Copernicus, Frontiers and AIP the whole template was also run through the Web Clipper's own template engine and Markdown converter), but the template has not yet been clipped in Obsidian. GeoScienceWorld, Oxford Academic and ESS Open Archive have not been re-checked since their templates were written. If a template fails on your article, please [open an issue](https://github.com/js-c137/obsidian-web-clipper-templates/issues) with the link.
