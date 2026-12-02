# Lab of Plant Ecological Genomics website

Hugo site for the Lab of Plant Ecological Genomics (Biodiversity Research Center, Academia Sinica),
deployed to GitHub Pages by `.github/workflows/hugo.yaml` on every push to `main` and once a day.

## Where things live

| What | File |
|---|---|
| Lab name, tagline, intro, contact, "We're hiring" banner | `hugo.toml` → `[params]` |
| Top navigation | `hugo.toml` → `[menus]` |
| Research projects (one file each) | `content/research/*.md` |
| Research overview | `content/research/_index.md` |
| People | `data/people.yaml` (+ photos in `static/images/people/`) |
| Recruiting / Join us | `content/join.md` |
| News posts | `content/news/*.md` |
| Publications | synced automatically from [ShengKaiHsu/cv](https://github.com/ShengKaiHsu/cv) by `scripts/sync_cv.py` |
| Colours and layout | `assets/site.css` |
| Logo in the header | `layouts/partials/logo.html` (colours: `--logo-*`, `--biome-*` in `assets/site.css`) |
| Logo files (SVG, 512/192 px PNG) | `static/images/logo/`; browser-tab icon: `static/favicon.svg`, `favicon-32.png` |

Placeholders waiting for real text are marked `TODO(PI)`.

### Adding a research project

Copy one of `content/research/*.md`. Front matter fields:

- `title`, `description`: shown on the card and the page header.
- `icon`: one of `globe`, `dna`, `spark`, `leaf`.
- `weight`: sort order (lower comes first).
- `keywords`: tags shown at the bottom of the page.
- `publications`: DOIs (as in the CV, e.g. `https://doi.org/...`) to list as related papers.

### Linking to a paper in the text

Use `{{< paper doi="10.1111/tpj.70319" text="our rhizosphere study" >}}`. If that DOI is in
the page's `publications` list, the link scrolls down to it under "Related publications" (shown
with a small ↓); otherwise it opens the paper's DOI.

### Adding a news post

Create `content/news/YYYY-short-name.md` with `title`, `date` and an optional `description`.

## Chinese (Traditional, Taiwan) version

The site is bilingual: English at the root, 中文 under `/zh-tw/`, with a language switch in the
top bar that goes to the same page in the other language.

- **Pages:** each page has a Chinese twin with `.zh-tw` before `.md` (e.g. `join.md` →
  `join.zh-tw.md`). A page without a twin simply has no Chinese version.
- **Interface text** (buttons, headings, labels): `i18n/en.toml` and `i18n/zh-tw.toml`.
- **Lab name, tagline, intro, banner text, menu:** under `[languages.en]` / `[languages.zh-tw]`
  in `hugo.toml`.
- **People:** optional `name_zh`, `role_zh`, `bio_zh`, `now_zh`, `label_zh` in `data/people.yaml`.
- **Publications** stay in English (titles, authors, journals), as is usual for academic sites.
- Use Taiwanese usage: 臺灣、基因體、定序、萃取、資料、軟體、人工智慧、品質、生態區位、保育.

## Local preview

```bash
python3 scripts/sync_cv.py
hugo server
```

## Logo

A rounded phylogeny over three plants from different biomes (grassland grass, desert cactus,
forest tree) rooted in a DNA double helix. The tree shows the real relationships: the grass
(a monocot) branches off first, and the cactus and tree (eudicots) are sisters.
`static/images/logo/logo-512.png` is sized for the GitHub organization avatar.
For institute listings: `thumbnail-960-logo.png` and `thumbnail-960-name.png` (960×960) and
`banner-2400x900.png` (2400×900).
For the BRCAS lab page header: `center-banner-2400x900.png` (no text; the center's template adds
the lab name at the bottom right and its wave along the bottom), with the vector source in
`center-banner.svg`.
