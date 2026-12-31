# Personal website: Zacharie Tsala Dimbuene

A bilingual (English/French) Quarto website. English pages are in this folder; French pages are in `fr/`.

## Preview on your computer

```bash
quarto preview            # English site, opens in your browser
quarto render && quarto render fr   # full build of both sites into _site/
```

Always render the English site first, then `fr`: a full English render empties `_site/`.

## Files

| File | What it is |
|:--|:--|
| `_quarto.yml` | Site settings and English menu (social links, site address) |
| `index.qmd`, `research.qmd`, `teaching.qmd`, `consulting.qmd`, `videos.qmd`, `cv.qmd` | English pages |
| `publications.qmd`, `publications.yml`, `_pub.ejs` | Publication page, its list, and its layout |
| `fr/` | French site: `_quarto.yml`, pages, `pubs_fr.yml` (same papers, French theme names) |
| `styles.scss` | Colours, fonts and layout, shared by both sites |
| `images/` | Photo and site icon (a copy is in `fr/images/`) |
| `files/` | Downloads: `publications.bib`, and your CV PDFs once added |
| `.github/workflows/publish.yml` | Publishes the site to GitHub Pages on every push |

## Where each kind of file goes

Everything in this folder is published. Originals and drafts stay in `../working/`.

| Folder | Put here |
|:--|:--|
| `images/` | `profile.jpg` (your photo, under 500 KB), `favicon.svg`, `social-card.png` (1200 × 630, shown when the site is shared) |
| `images/videos/` | YouTube thumbnails |
| `files/cv/` | `CV_Tsala_Dimbuene_EN.pdf`, `CV_Tsala_Dimbuene_FR.pdf` |
| `files/papers/` | Author manuscripts that the journal allows you to post |
| `files/teaching/<course>/` | Syllabus and slides, as PDF |
| `files/consulting/` | One-page capability statement (EN, FR) |
| `teaching/` (create when needed) | One page per course, e.g. `teaching/sampling.qmd` |
| `posts/` (create when needed) | News or blog posts, one folder each: `posts/2027-01-15-title/index.qmd` |
| `fr/` | French pages; `fr/images/` holds only a copy of the photo and icon |

Rules: file names in lowercase with hyphens, no spaces or accents; no file over 100 MB (GitHub refuses it; videos stay on YouTube); never DHS microdata, unpublished results, contracts, invoices or passwords. The empty `.gitkeep` files only keep empty folders in Git; delete one once its folder has a real file.

## Everyday updates

- **New paper**: copy a block in `publications.yml`, edit it, and do the same in `fr/pubs_fr.yml` (translate the theme name). Add a line under *News* on both home pages.
- **New video**: on `videos.qmd` and `fr/videos.qmd`, copy the episode block and paste the video code.
- **Publish**: commit and push. The site updates in about two minutes.

Every place that still needs your input is marked `TODO` (English) or `À FAIRE` (French). Search for these words.
