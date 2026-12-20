# Knowledge Base

My personal knowledge base, written in Markdown with [Obsidian](https://obsidian.md/) and published with [Zensical](https://zensical.org/) on GitHub Pages: <https://r-studio.github.io/docs/>

## Layout

- `docs/`: all notes (this folder is the Obsidian vault). Folders become sections, files become pages, and the first `# Heading` of a note is its title.
- `docs/**/attachments/`: images, stored next to the note that uses them.
- `zensical.toml`: site configuration. `docs/.nav.yml` only pins the homepage first and "Others" last.
- `.github/workflows/docs.yml`: builds and deploys the site on every push to `main`.

## Preview locally

```bash
uv venv .venv && uv pip install --python .venv/bin/python zensical
.venv/bin/zensical serve
```

Then open <http://localhost:8000/docs/>.
