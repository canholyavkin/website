# CLAUDE.md — AI Assistant Guide for canholyavkin/website

## Project Overview

This is a **Hugo static site** — the personal blog and portfolio of Can Holyavkin, a bioinformatics analyst and molecular biologist. It is deployed on Netlify at `canholyavkin.rbind.io`.

- **Framework**: [Hugo](https://gohugo.io/) (static site generator)
- **Theme**: `hugo-theme-cactus-plus` (minimalist, responsive blogging theme)
- **Content language**: Turkish (`languageCode = "tr"`)
- **Deployment**: Netlify (auto-deploys from `master` branch via git push)

---

## Repository Structure

```
/
├── config.toml                  # Main Hugo configuration (site settings, theme, params)
├── content/
│   ├── about/_index.md          # About/CV page (hidden from listing)
│   └── post/                    # Blog post source files
│       ├── *.html               # Posts knitted from R Markdown
│       └── tempfile/            # Scratch/draft directory
├── static/
│   ├── _redirects               # Netlify redirect rules
│   ├── post/                    # Post-specific static assets (images, etc.)
│   └── rmarkdown-libs/          # Auto-generated R Markdown JS/CSS libraries
├── layouts/                     # Custom site-level layout overrides (currently empty)
├── themes/
│   └── hugo-theme-cactus-plus/  # Active theme (do not edit directly)
└── public/                      # Hugo build output — DO NOT edit manually
```

---

## Content Format

### Blog Posts (`content/post/`)

Posts are authored in **R Markdown** (`.Rmd`) and knitted to `.html` before being committed. The raw `.Rmd` sources are **not** tracked in git (excluded via `.gitignore`).

Each HTML post file contains Hugo front matter in YAML format at the top:

```yaml
---
title: Post Title
author: Can Holyavkin
date: '2019-12-15'
slug: post-slug
categories:
  - R
tags:
  - SomeTag
draft: true          # set to false to publish
description: "Short description used as summary."
---
```

Key front matter fields:
- `draft: true` — hides the post from the public site
- `description` — used as the post summary on the listing page (because `useDescriptionReplaceSummary = true` in config)
- `slug` — determines the URL path

### About Page (`content/about/_index.md`)

Written in Markdown. Currently marked `hidden: true`. Contains professional CV, work experience, education, and publications list.

---

## Configuration (`config.toml`)

Important settings to be aware of:

| Key | Value | Notes |
|-----|-------|-------|
| `baseurl` | `/` | Relative base URL |
| `theme` | `hugo-theme-cactus-plus` | Theme directory name |
| `googleAnalytics` | `UA-158175087-1` | GA tracking ID |
| `enableDisqus` | `false` | Comments disabled |
| `enableSummary` | `true` | Shows summaries on homepage |
| `useDescriptionReplaceSummary` | `true` | Uses front matter `description` as summary |
| `showLatestPosts` | `false` | Doesn't show latest posts on single pages |

Social links are configured under `[social]` using Font Awesome icon names as keys.

---

## Development Workflow

### Prerequisites

- [Hugo](https://gohugo.io/installation/) installed (minimum version 0.20, use a recent version)
- R + `rmarkdown` + `knitr` packages (for authoring new posts)

### Local Development

```bash
# Start local dev server with live reload
hugo server -D          # -D includes draft posts

# Build the static site into /public
hugo
```

The site is served at `http://localhost:1313` by default.

### Authoring a New Post

1. Create an `.Rmd` file in `content/post/` (or use the Hugo archetype as a starting point)
2. Knit to HTML using R/RStudio — this generates the `.html` file Hugo renders
3. Place any static assets (images, data files) in `static/post/<slug>/`
4. R Markdown generated JS/CSS libraries are placed in `static/rmarkdown-libs/` automatically
5. Set `draft: false` in front matter when ready to publish

### Deployment

Deployment is automated via **Netlify**:
- Push to the `master` branch → Netlify auto-builds and deploys
- The `static/_redirects` file handles domain redirects (Netlify → rbind.io) and HTTPS enforcement
- The `public/` directory is the Hugo build output and **should not be committed** to git

---

## Theme

The active theme is `hugo-theme-cactus-plus` located at `themes/hugo-theme-cactus-plus/`. **Do not modify theme files directly** — use Hugo's override mechanism instead:

- Place layout overrides in `layouts/` (currently empty, mirrors theme structure)
- Place static asset overrides in `static/`
- Add custom CSS/JS via `customCSS` and `customJS` arrays in `config.toml`

---

## Git Conventions

- **`master`** — production branch, auto-deploys to Netlify
- Feature/task branches follow `claude/<description>` naming
- Commit messages are short and descriptive (e.g., `new article`, `publications updated`)
- `.gitignore` excludes: `.Rproj.user`, `.Rhistory`, `.RData`, `.Rproj`, `*_cache/`, `*_files/` (R artifacts), `.DS_Store`

---

## Important Notes for AI Assistants

- **Never edit `/public/`** — it is auto-generated by Hugo and should not be committed
- **Never edit theme files** in `themes/hugo-theme-cactus-plus/` directly; use `layouts/` overrides
- HTML post files in `content/post/` are generated from R Markdown — editing them directly is fine for small fixes, but be aware the original source is `.Rmd`
- The `tempfile` entry in `content/post/` appears to be a scratch/draft folder — treat with care
- The `about/_index.md` page is marked `hidden: true` which suppresses it from Hugo's list pages but it still renders at `/about/`
- There are no automated tests or linters configured — validate changes by running `hugo server`
