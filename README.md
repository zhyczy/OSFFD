# OSFFD project page

Project page for **"Open Set Face Forgery Detection via Dual-Level Evidence Collection"** (DLED).

- Paper: <https://arxiv.org/abs/2512.04331>
- Code: <https://github.com/zhyczy/DLED>

The page uses the same template as [3DSPMR_web](../3DSPMR_web/) (Tailwind + Chart.js, both loaded from CDN — no build step).

## Layout

```
OSFFD/
├── index.html         # single-page site
├── static/
│   ├── images/        # webpage.gif (teaser), category.jpg, forgery.jpg,
│   │                  # FS_vis.jpg, FE_vis.jpg, visualization1.jpg, visualization2.jpg, icon.jpg
│   ├── videos/        # banner_video.mp4 (currently unused)
│   ├── pdfs/          # sample.pdf (currently unused)
│   ├── css/, js/      # legacy Bulma assets — no longer referenced (safe to delete)
└── .nojekyll          # tells GitHub Pages to serve files as-is
```

## Sections

| anchor             | content                                                                |
|--------------------|------------------------------------------------------------------------|
| `header`           | Title, authors, affiliations, Paper / arXiv / Code buttons             |
| `#teaser`          | `static/images/webpage.gif`                                            |
| `#abstract`        | 3-paragraph abstract                                                   |
| `#setup`           | Tabs: "Fake Categories" (category.jpg) / "Forgeries within Seen" (forgery.jpg) |
| `#method`          | Pipeline figure placeholder + 3-step DLED overview cards                |
| `#visualization`   | Tabs: spatial / frequency evidence + 2 attention maps                  |
| `#results`         | Open-set detection result table (numbers TODO)                         |
| `#ablation`        | Chart.js bar charts (data TODO)                                        |
| `#citation`        | BibTeX block with copy button                                          |

## Things to fill in

- **Result numbers** — replace `–` placeholders in the `<table>` in `#results`.
- **Ablation data** — `[0, 0, 0, 0, 0]` arrays in the `Chart` constructors at the bottom of `<script>`.
- **Pipeline figure** — `#method` currently re-uses `forgery.jpg` as a placeholder; drop the real pipeline figure into `static/images/` and update the `<img src="…">`.
- **Visualization image assignments** — the tabs map to `FS_vis.jpg` (spatial), `FE_vis.jpg` (frequency), `visualization1.jpg`, `visualization2.jpg`. If the spatial/frequency labels are reversed in the actual figures, just swap the two `<img src="…">` paths in the `#viz-spatial` / `#viz-freq` blocks.

## Preview locally

```bash
cd OSFFD
python -m http.server 8000
# open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this directory to a repo (or to the `gh-pages` branch of an existing one).
2. In repo Settings → Pages, set source to the branch/folder where `index.html` lives.
3. The `.nojekyll` file ensures underscore-prefixed paths aren't filtered.

## Credits

Layout adapted from the [HiSpatial](https://microsoft.github.io/HiSpatial/) project page (Tailwind CSS + Chart.js).
The previous version of this page used the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template) (Nerfies / Bulma); the old Bulma assets under `static/css/` and `static/js/` are no longer referenced and can be deleted.
