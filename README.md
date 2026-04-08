# Chronoblogical — Static Site Generator

A Python static site generator for maker/hacker project sharing. Each project is a single page that accumulates chronological updates, rather than separate posts per update.

## How it works

- `build.py` scans `content/`, renders Markdown to HTML via Jinja2 templates, writes output to `output/`
- Run with `uv run python build.py`
- Preview output with `cd output && python -m http.server 8000`

## Content structure

```
content/
  YYYYMMDD Project Name/   ← folder name = date + title
    README.md              ← initial project post (required)
    YYYYMMDD.md            ← update entries, displayed chronologically
    image.jpg              ← images, referenced in Markdown as normal
```

- Folder date format: `YYYYMMDD` (e.g. `20260114`)
- Update file format: `YYYYMMDD.md` (e.g. `20260120.md`)
- Images are copied to `output/images/<slug>/` and paths are rewritten automatically

## Output structure

```
output/
  index.html                        ← project listing, sorted by latest activity
  project/<slug>.html               ← one page per project
  images/<slug>/<filename>          ← copied images
```

Slugs are derived from the project folder title (lowercased, spaces to hyphens).

## Templates

Jinja2 templates in `templates/`. All three files are required:

- `base.html` — HTML skeleton, nav, footer, CSS (dark mode, sans-serif, clean/modern technical aesthetic)
- `index.html` — extends base, renders project list
- `project.html` — extends base, renders single project with updates

## Dependencies

Managed by `uv`. Defined in `pyproject.toml`:

- `jinja2` — templating
- `markdown` — Markdown to HTML
- `pymdown-extensions` — fenced code blocks, tables, TOC, smart quotes

## Notes

- Build always does a clean wipe of `output/` before rebuilding
- Duplicate slugs (two projects resolving to the same slug) cause a build error
- Projects sorted on index by effective date = `max(creation date, latest update date)`
- All HTML links are relative — works on any deploy path and via `file://`
- CSS is fully inline in `base.html` — no external stylesheets

## TODO

- Todo item
