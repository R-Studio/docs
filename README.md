# Knowledge Base

My personal knowledge base, written in Markdown and published with [Zensical](https://zensical.org/) on GitHub Pages: <https://docs.rhermann.ch/>

## Layout

- `docs/`: all notes (this folder is the Obsidian vault). Folders become sections, files become pages, and the first `# Heading` of a note is its title.
- `docs/**/attachments/`: images, stored next to the note that uses them.
- `zensical.toml`: site configuration; `overrides/stylesheets/extra.css` makes the content area wider. `docs/.nav.yml` only pins the homepage first and "Others" last.
- `.github/workflows/docs.yml`: builds and deploys the site on every push to `main`.

## Preview locally

```bash
uv venv .venv && uv pip install --python .venv/bin/python zensical
.venv/bin/zensical serve
```

Then open <http://localhost:8000/>.
