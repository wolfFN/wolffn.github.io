# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docusaurus 3 site (deployed to https://wolffn.github.io) containing technical articles, blog posts, and notes on web development, databases, algorithms, tools, photography, and books. Most content is written in Chinese. The main sections are:

1. **Articles (Blog)**: Personal articles and tutorials under `/blog`
2. **Docs**: Technical documentation organized by topic under `/docs`
3. **Books**: Reading notes under `/docs/books`, one sidebar per book category

## Development Commands

This project uses **pnpm** as its package manager (see `pnpm-lock.yaml`). CI uses Node 22 and pnpm 10.

```bash
pnpm install       # install dependencies
pnpm dev           # (or pnpm start) local dev server with live reload
pnpm build         # build static site into ./build — run this to validate changes (broken links/MDX errors fail the build)
pnpm clear         # clear Docusaurus cache (.docusaurus) if the dev server behaves oddly
```

### Deployment

Deployment is automatic: `.github/workflows/gh-pages.yml` builds on every push to `master` and publishes `./build` to the `gh-pages` branch. Pull requests against `master` only run a test build.

A manual deploy is also possible with `pnpm run deploy`. Note: plain `pnpm deploy` does **not** run the package.json script — it invokes pnpm's built-in workspace `deploy` command.

## Codebase Architecture

### Directory Structure
- `/blog` - Blog posts (`YYYY-MM-DD-title.md`)
- `/docs` - Documentation organized by topic directories
- `/src` - Homepage (`src/pages/index.js`) and global styles (`src/css/custom.css`)
- `/static` - Static assets: `static/img/{blog,docs,site}`, `static/fonts`
- `/plans` - Historical plans/logs (e.g. the 2025-09 Docusaurus v2→v3 + yarn→pnpm migration); not part of the site
- `sidebars.js` - All docs sidebars
- `docusaurus.config.js` - Site config, navbar, footer, Algolia search

### Navbar ↔ Sidebars

The navbar (in `docusaurus.config.js`) groups the sidebars defined in `sidebars.js`:

| Navbar item | Sidebar(s) in `sidebars.js` | Docs directory |
|---|---|---|
| Web ▾ | `General`, `JavaScript`, `TypeScript`, `CSS`, `Library` | `docs/general`, `docs/javascript`, `docs/typescript`, `docs/css`, `docs/library` |
| Data ▾ | `Database`, `Python` | `docs/data/db`, `docs/data/python` |
| Algorithm | `algorithm` | `docs/algorithm` |
| Tools | `tools` | `docs/tools` |
| Photography | none (single page, no sidebar) | `docs/photography` |
| Books ▾ | `booksParenting`, `booksHealth`, … (14 total) | `docs/books/<category>` |
| Articles | blog | `blog` |

### Adding Content

**Technical docs (non-book)**: sidebars are hand-written lists of doc IDs. After creating `docs/<topic>/<name>.md`, add `'<topic>/<name>'` to the matching sidebar in `sidebars.js`, otherwise it won't appear in the sidebar.

**Books**: each category is its own sidebar built by the `bookCategory(label, dir)` helper in `sidebars.js`, which autogenerates items from `docs/books/<dir>/`.
- *New book*: just drop the `.md` file into the right `docs/books/<category>/` directory — no sidebar edit needed. Items sort by filename unless overridden.
- *Ordering / short label*: use frontmatter, e.g. `sidebar_position: 1` and `sidebar_label: 干眼自救` (see `docs/books/health/干眼自救.md`).
- *New category*: create `docs/books/<dir>/` with at least one doc (an empty category sidebar breaks the build), add `books<Name>: bookCategory('<中文名>', '<dir>')` in `sidebars.js`, **and** add a matching `{ type: 'docSidebar', sidebarId: 'books<Name>', label: '<中文名>' }` entry to the Books dropdown in `docusaurus.config.js`.

**Blog posts**: name the file `blog/YYYY-MM-DD-title.md` (`.mdx` if it needs JSX). Frontmatter usually has `title` and `tags`; put `<!--truncate-->` after the intro to set the list-page excerpt.

**Images**: put them under `static/img/docs/...` or `static/img/blog/...`. In MDX they can be imported as modules (see `docs/photography/lightroom-config.md`).

### Content Format
- Markdown, with MDX supported (Docusaurus 3 uses MDX v3 parsing, so stray `{`, `<` in `.md` files can break the build)
- Mermaid diagrams are enabled (` ```mermaid ` code blocks)
- Docs frontmatter typically sets `title`; book docs may also set `sidebar_label` / `sidebar_position`

## Key Dependencies
- Docusaurus 3 (`@docusaurus/core`, `preset-classic`)
- React 18
- Prism (`prism-react-renderer`) for syntax highlighting (github / dracula themes)
- Mermaid (`@docusaurus/theme-mermaid`) for diagrams
- Algolia DocSearch for search (configured in `themeConfig.algolia`)
- LXGW WenKai web font, loaded from jsDelivr via `stylesheets`
