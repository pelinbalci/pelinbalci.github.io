# Updating the CV

Everything on `cv.html` comes from the files in this folder. You never edit `cv.html` itself.

**After any change, run:**

```bash
python generate-cv-data.py --cv-only
```

Then commit and push as usual.

## Where things live

| On the page | File |
|---|---|
| Name, title, summary, links | `profile.md` |
| Overview → Selected work (4 cards) | `featured.md` |
| Overview → Focus areas | `focus.md` |
| Experience tab | `experience/*.md` — one file per role |
| CV project summaries + main Projects page details | `projects.md` |
| Public work tab | `public-work/*.md` — one file per item |
| Education tab | `education.md` |
| Photos | `images/` |

## Adding a talk, PR, video or post

1. Copy `public-work/_TEMPLATE.md` and rename it, e.g. `2026-10-pydata-talk.md`.
2. Fill in the lines at the top. Set `draft: false` when it's ready.
3. Run `python generate-cv-data.py`.

## Adding a role

Copy one file in `experience/`. Older roles get `earlier: true` and show as a single line.

## Updating projects in one place

Edit `projects.md`; do not edit the generated catalog in `projects.html`.

```markdown
## Project name
id: permanent-project-link
summary: A few words describing the project
group: Applications & tools
kind: Personal project
stack: Python · Tools used
link: Open app
url: https://example.com/

Write the full project description here. Add paragraphs, lists and links as needed.
```

- The CV shows the title, short `summary`, and a Details link to `projects.html#permanent-project-link`.
- The main Projects page shows the full description, technologies and external link.
- Keep `id` unchanged when renaming a project so existing links keep working.
- Use `cv: false` to show a project or notebook only on the main Projects page.
- Use `group` to organize the main page. Entries retain their Markdown order within each group.
- Leave `url` empty for projects without a public demo or repository; their descriptions remain accessible.
- Run `python generate-cv-data.py --cv-only` to update both pages. Without `--cv-only`, the script also rebuilds notes.

## Placeholders and preview

Anything in square brackets like `[outcome]` is a reminder to fill in.

- On the live site, placeholders and `draft: true` items are **hidden**.
- Open `cv.html?preview` to see them highlighted in yellow.

## PDF

The "Download PDF" button opens the browser's print dialog with a clean, all-sections layout. Choose "Save as PDF".
