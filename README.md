# navytuner.github.io

Personal website of **Seongjun Hong (navytuner)**.

## Structure

- `_config.yml` — site title, author sidebar, collections, archive settings
- `_data/navigation.yml` — the top nav
- `_pages/home.md` — Home page (`/`): intro
- `_pages/category-archive.html`, `_pages/tag-archive.html` — `/categories/` and `/tags/`
- `_posts/` — blog posts

## Writing a blog post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`:

```yaml
---
title: "My Post Title"
date: 2026-11-22
categories: life        # a single category (drives /categories/)
tags: [project, notes]  # one or more tags (drives /tags/)
excerpt: "One-line summary shown in listings."
---

Post body in Markdown.
```

## Local preview

```bash
bundle install
npm install
npm run build          # minifies JS into assets/js/main.min.js
bundle exec jekyll serve -l   # http://localhost:4000
```

## Profile photo

Replace `images/profile.png` with your own photo (referenced by `author.avatar` in `_config.yml`).

## Deployment

Pushing to `master` triggers `.github/workflows/jekyll.yml`, which builds and deploys to
GitHub Pages.
