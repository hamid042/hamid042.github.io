# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal website: a plugin-free Jekyll site with hand-written layouts and CSS (no Jekyll theme; the only JavaScript is the inline light/dark toggle in `_layouts/default.html`). The remote is the `hamid042.github.io` GitHub Pages user-site repo, served from the domain root (`baseurl: ""`). There is no GitHub Actions workflow, so treat a push to `main` as a public deploy.

## Commands

There is no Gemfile, linter or test suite. With Jekyll installed:

```bash
jekyll serve   # local preview at http://localhost:4000
jekyll build   # output to _site/ (gitignored)
```

GitHub Pages' built-in build uses its own pinned Jekyll version and plugin allowlist, so avoid features that need a newer Jekyll or custom plugins.

## Architecture

- `_layouts/default.html` is the shell for every page (head, nav, `<main>`, footer). `_layouts/post.html` nests inside it and renders the post's title and date, so post bodies should not repeat the title as an `h1`. Regular pages do supply their own `h1`.
- The nav is hardcoded in `default.html`, and each link sets `aria-current` by matching `page.url`. A new top-level page needs an explicit `permalink` in its front matter plus a nav entry there. `resume.md` is left out of the nav, and `assets/resume.pdf` is an unlinked placeholder, until the real resume is ready.
- Posts go in `_posts/YYYY-MM-DD-slug.md` with `layout: post`. `_config.yml` sets their URLs to `/writing/:title/`; the Writing nav link depends on that `/writing/` prefix to highlight on posts. `_includes/post-list.html` renders the post list: all posts on `writing.html`, and the latest five on `index.md` once there are at least two.
- Page `description` front matter overrides the site-wide meta description.
- Internal links use the `relative_url` filter.
- `style.css` is a static file, not processed by Jekyll. Colours are custom properties on `:root`, each a `light-dark(light, dark)` pair, plus a light-only fallback block for older browsers; change both blocks together. They follow the system setting unless the toggle sets `data-theme` on `<html>` (saved in `localStorage` as `theme`). The tools list in `resume.md` is a raw HTML `<dl>` because the CSS lays it out as a grid.
- Files in the repo root are published by default. Add non-site files to `exclude` in `_config.yml`, as is done for this one.
