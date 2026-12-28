# gzuo.me

My personal site, built with Jekyll. GitHub Pages builds and publishes it from `master`, so there is nothing to deploy by hand.

## Run it locally

You need Ruby 3.4. The `github-pages` gem does not install on Ruby 4 yet.

```bash
brew install ruby@3.4
./start
```

Then open http://localhost:4000. The page reloads when you save a file.

## Add a post

Create `_posts/YYYY-MM-DD-some-title.md`. Its address becomes `/blog/some-title/`.

```yaml
---
title: Some title
description: One sentence. It appears in post lists, search results and link previews.
date: 2026-12-26
categories: [blog]
tags: [AI]
toc: true # leave out for short posts
---
```

Put images in `assets/images/some-title/`. A line of `*italic text*` right under an image becomes its caption.

The home page shows the three newest posts. To keep one off it, add `on_home: false`.

## Add a project

Copy a file in `_portfolio/` and change its fields. `order` sets its position, and the home page shows the first four.
