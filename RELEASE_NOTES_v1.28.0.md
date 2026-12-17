# v1.28.0

Base: repository at commit 89f3d55. This package is cumulative: it includes v1.27.11
(`.nojekyll`, `citation_*` meta tags, extended `check_seo.py`), so it replaces that patch.

## 1. New preprint
- Added "From random intersection to spatial graphs: a unified asymptotic framework"
  (A. Bianchi, A. De Nicolò, R. Michielan; arXiv:2611.33423) to `assets/publications.json`
  (version 1.14, last_reviewed 2026-12-17).
- Tags: Network Modeling, Subgraphs & Motifs, Network Geometry (editorial choice, change freely).
- Keywords: the paper's own five plus "random intersection graphs".
- `sort_date` is 2026-11-15: approximate (the exact posting date was not checked). Edit if you want it exact.
- `verified_source_url` points to the arXiv PDF that was read; title/authors/abstract come from it.

## 2. Static publication list repaired
`publications.html` (SEO fallback list, JSON-LD ItemList, count text) was missing
"Maximum edge overlap between independent random regular graphs", which was already in the JSON.
Both preprints are now in the static list and JSON-LD; count 12 -> 14.
`check_seo.py` now fails if the static list, the count or the JSON-LD drift from `publications.json`.

## 3. Interactive Papers hidden (files kept)
- Removed: sidebar link on every page, "Interactive Papers" card on the homepage (section subtitle
  and meta descriptions reworded), interactive badges in the publications list and homepage,
  both sitemap entries, and the mention in the homepage WebSite description.
- Kept in the repository but unlinked: `interactive-papers.html`,
  `interactive-papers/planted-cliques-rgg/index.html`, `src/pages/interactive-papers.html`,
  all with `<meta name="robots" content="noindex, nofollow">`.
- `publications.json`: `interactive_url` renamed to `interactive_url_hidden` (the page script ignores it).
- To restore later: rename the key back, restore the nav link, homepage card, badges and sitemap entries,
  and set robots back to `index, follow, max-image-preview:large`.
- The two hidden pages remain reachable to anyone who has the direct URL.
- `check_seo.py` now checks that the section stays unlinked, out of the sitemap and noindex.

## Checks
`python3 tools/check_seo.py` -> 112/112 (6 public pages, 3 hidden pages).
Tested negatively: dropping a record from the static list, relinking the hidden section,
making a hidden page indexable and a wrong JSON-LD count each make it fail.

## Not checked / to look at
- Visual rendering: the homepage "Featured initiatives" grid now has one card (PAiNe) in a two-column grid.
- Your 306 static checks and Chromium tests were not run.
- `assets/Riccardo_Michielan_CV.pdf` is not touched (see message).
