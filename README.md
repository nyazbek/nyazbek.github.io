# nyazbek.github.io

Academic homepage for Nahuel Agustín Yazbek, built with Jekyll and hosted on GitHub Pages.

## Layout

```
index.html         homepage: bio, publications, current research, talks, and notes index
about/index.md     background, education, tools, contact, and side projects
cv.pdf             curriculum vitae
_layouts/          default.html (site chrome), post.html (note/essay layout)
_posts/            published notes and essays: YYYY-MM-DD-slug.md → /slug
_drafts/           unpublished working drafts
games/             static browser games (not templated by Jekyll)
css/               main.css (site), post.css (post-only styles)
favicon.svg        monogram favicon
feed.xml           Atom feed
```

## Writing a note or essay

Create `_posts/YYYY-MM-DD-slug.md` (or `_drafts/slug.md` while drafting) with front matter:

```yaml
---
title: "Title"
description: "One-line summary (index + meta description)"
date: 2026-01-01
modified: 2026-03-10    # optional
status: draft           # optional: notes · draft · in progress · finished
confidence: likely      # optional
importance: 5           # optional, 0–10
section: Notes          # optional; groups the post on the homepage
tags: [supergravity]    # optional
abstract: "Optional longer abstract shown in a box above the text."
uses_mathjax: true      # optional; enables MathJax v3 ($...$ and $$...$$)
toc: false              # optional; disables the auto-generated Contents box
---
```

## Running locally

```
bundle install
bundle exec jekyll serve
```
