# webpage-icsa2020-bc-network-anatomy

Public landing page for the ICSA 2020 paper "Anatomy, Concept, and Design Space of Blockchain Networks" (Tran & Babar, ICSA 2020, pp. 125–134).

Hosted via GitHub Pages at: `https://nguyentran0212.github.io/webpage-icsa2020-bc-network-anatomy/`

## Layout

- `index.md` — page content (Markdown, processed by Jekyll)
- `_layouts/default.html` — base HTML template
- `assets/css/style.css` — single stylesheet
- `assets/pdf/blockchain_design_space.pdf` — downloadable copy of the paper
- `assets/figures/*.png` — 5 PNGs converted from the paper's figures via `pdftoppm`
- `_config.yml` — site config (`baseurl` set to `/webpage-icsa2020-bc-network-anatomy`)
- `Gemfile` — Jekyll dependency pinned to `~> 4.3`

## Local preview

Requires Ruby + Bundler.

```bash
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4007
# → http://127.0.0.1:4007/webpage-icsa2020-bc-network-anatomy/
```

## Editing content

The page is one Markdown file. Sections (in order):
Hero → TL;DR → At a glance → Research method → Main conceptual contribution → The design space → Case study → Limitations → Abstract → Cite.

`baseurl` in `_config.yml` is set to `/webpage-icsa2020-bc-network-anatomy`. If you ever move this to a custom domain or root, set `baseurl: ""` and `url: "https://yourdomain.com"`.
