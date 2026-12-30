# ROLAI — Robot Learning and Embodied AI

Website of the ROLAI group at DTU Engineering Technology, Technical University of Denmark.

It's a static site with no build step: `index.html` holds the layout, and all content lives in `data/` and `photos/`.

## Where to edit what

| To change… | Edit |
|---|---|
| Publications | `data/publications.bib` — paste BibTeX (e.g. from Google Scholar) |
| News | `data/news.json` — newest first |
| Team members, M.Sc. students, collaborators, partners | `data/team.json` |
| Alumni | `data/alumni.json` |
| Research topics and projects | `data/research.json` |
| CV page | `data/cv.json` |
| Photos | add a file to `photos/` and set `"photo": "photos/name.jpg"` in `data/team.json` |

### Publications

Optional extra fields in a BibTeX entry:

- `topics = {policies, manipulation, assistive, perception}` shows the paper on those research pages.
- `pubtype = {Journal}` overrides the automatic type (Journal, Conference, Workshop, Preprint or Thesis).
- `doi`, `url` or `eprint` (an arXiv id) adds a link.

Types are detected automatically: `@article` becomes Journal (or Preprint if the venue is arXiv), `@inproceedings` becomes Conference (or Workshop if the venue contains "workshop"), and `@phdthesis`/`@mastersthesis` become Thesis.

### Photos

Square-ish JPG or WebP, about 600×800 px, under 300 KB. Without a photo, a card shows the person's initials.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk will not load the data files.

## Hosting

The site is served by GitHub Pages from the `main` branch (root folder). Every push to `main` goes live automatically within a minute or two.
The `.nojekyll` file tells GitHub Pages to serve the files as they are, without a Jekyll build.
