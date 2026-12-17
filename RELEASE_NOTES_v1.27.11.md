# v1.27.11 - metadata only

Base: repository state at commit 89f3d55 ("Update maximum edge overlap tags").

## Changes
1. Added an empty `.nojekyll` at the repository root, as documented in the README.
2. `interactive-papers/planted-cliques-rgg/index.html`: added a block of `citation_*` meta tags
   (title, four authors, publication year, journal, DOI, arXiv id, language) between the
   `SEO GENERATED: END` marker and `<title>`. Values come from `assets/publications.json`
   (record `planted-clique`). Nothing else in the page changed.
3. `tools/check_seo.py`: six new checks comparing those tags with `assets/publications.json`.

## Not changed
Design, CSS, JavaScript, interactive content, sitemap, JSON-LD, social images, and every other page.

## Checks
`python3 tools/check_seo.py` -> 130/130 (before: 123/124, failing only on `.nojekyll`).
A deliberately wrong DOI makes the new check fail.

## Notes
- If this page is regenerated from a local source, copy the `CITATION METADATA` block there too,
  otherwise the next regeneration will drop it.
- `citation_publication_date` is the year only; volume, issue and pages are omitted because
  they are not in `publications.json`.
- Not checked: capture in Zotero (manual test after deploy).
