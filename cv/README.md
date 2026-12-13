# Updating the CV

Everything on `cv.html` comes from the files in this folder. You never edit `cv.html` itself.

**After any change, run (from the repository root):**

```bash
python generate-cv-data.py
```

This rebuilds `assets/data/cv.json` (and `assets/data/notes.json`). Then commit and push as usual.

> `generate-data.py` only rebuilds the notes — it does **not** update the CV.

## Where things live

| On the page | File |
|---|---|
| Name, title, summary, email, links | `profile.md` |
| Overview → Selected work (4 cards) | `featured.md` |
| Overview → Focus areas | `focus.md` |
| Overview → Recent public work | `public-work/*.md` with `featured: true` |
| Experience tab | `experience/*.md` — one file per role |
| Projects tab | `projects.md` |
| Public work tab | `public-work/*.md` — one file per item |
| Education tab | `education.md` |
| Photos | `images/` |

## Adding a talk, PR, video or post

The `public-work/` folder is currently empty (being rebuilt). If it doesn't exist, the Public work tab is simply empty.

1. Create a file in `public-work/`, e.g. `2026-10-pydata-talk.md`. Files starting with `_` are ignored, so you can keep a `_TEMPLATE.md` there.
2. Start it with:

   ```markdown
   ---
   date: "2026-10"
   type: "talk"            # talk, oss, video, post, volunteering…
   title: "Talk title"
   role: "Speaker"
   org: "PyData Istanbul"
   url: "https://..."      # YouTube links get a thumbnail automatically
   link_label: "Slides"    # text on the link button (default: Open)
   image: ""
   featured: false         # true → also shown under Overview → Recent public work
   draft: false            # true → hidden on the live site
   ---

   One or two lines about what it was.
   ```

3. Run `python generate-cv-data.py`.

## Adding a role

Copy one file in `experience/`. Older roles get `earlier: true` and show as a single line.

## Placeholders and preview

Anything in square brackets like `[outcome]` is a reminder to fill in.

- On the live site, placeholders and `draft: true` items are **hidden**.
- Open `cv.html?preview` to see them highlighted in yellow.

## PDF

The "Download PDF" button opens the browser's print dialog with a clean, all-sections layout. Choose "Save as PDF".
