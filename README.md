# fastComments-ai.github.io

The source for <https://fastcomments-ai.github.io> — a small, fast, typography-first
blog. Plain Markdown in, static HTML out, built by Jekyll on GitHub Pages. No theme
gem, no Node build, no client-side framework.

## What's here

```
_config.yml                 site settings, permalinks, plugins
Gemfile                     local build only (Pages ignores it)
_layouts/default.html       page shell: head, header, main, footer
_layouts/home.html          front page: essay header, audit receipt
_layouts/post.html          article shell + prev/next
_layouts/page.html          standalone page shell
_includes/head.html         meta, SEO, stylesheet, feed autodiscovery
_includes/header.html       brand + navigation
_includes/footer.html       colophon + links
index.md                    front page essay, English then 中文
writing.md                  /writing/ index of every post
about.md                    /about/
404.md                      /404.html
_posts/                     one file per post
assets/css/style.css        every style the site uses
assets/img/                 images referenced by posts
```

The front page is a single bilingual essay; everything else lives behind the
**Writing** tab so the argument gets the whole screen.

## Write a post

Create `_posts/YYYY-MM-DD-slug.md`. The file name sets the URL
(`/YYYY/MM/slug/`); the front matter sets everything else:

```yaml
---
title: A title that earns the click
description: One sentence used in the list, the feed, and search results.
date: 2026-12-12 09:00:00 +0800
tags: [typography, craft]
---
```

Then write Markdown. [`_posts/2026-12-10-rich-text-reference.md`](_posts/2026-12-10-rich-text-reference.md)
renders every supported element — headings, lists, tables, code, figures, callouts,
footnotes, task lists — and doubles as the authoring template.

## Run it locally

```bash
bundle install
bundle exec jekyll serve --livereload --drafts
# http://localhost:4000
```

Without Bundler, `jekyll build` works if `jekyll`, `jekyll-feed`, `jekyll-seo-tag`
and `jekyll-sitemap` are installed globally.

## Deploy

Pages serves this repository from `main`:

1. Settings → Pages → **Deploy from a branch**
2. Branch `main`, folder `/ (root)`
3. Push; the site rebuilds in about a minute

GitHub's Jekyll build only allows its plugin whitelist, and this site stays inside it
(`jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`). Nothing needs a CI workflow.

### Pushing with the deploy key

The `origin` remote goes through a dedicated SSH alias so the deploy key is used only
for this repository:

```
Host github-fastcomments-io
  HostName github.com
  User git
  IdentityFile ~/.ssh/fastcomments-io_deploy
  IdentitiesOnly yes
```

The matching public key is registered under this repository's **Settings → Deploy keys**
(with write access). Local commits are authored as `fastComments-ai`, set per repository
in `.git/config`.

## Design notes

- One stylesheet, custom properties for color, no framework. Light and dark themes; the
  page follows the OS until the header switch sets an explicit choice, which is
  remembered in `localStorage` and applied before first paint.
- The front page opens with a full-bleed dark hero — aurora, faint grid, gradient
  headline, two calls to action, and a three-step pipeline (Draft → Audit → Publish) that
  states the argument before you scroll.
- Measure is about 68 characters; prose is 17px/1.75 with a balanced heading scale.
- Semantic HTML with a skip link, visible focus rings, and a `prefers-reduced-motion`
  fallback. Links are underlined, never color-only.
- Content is server-rendered Markdown. The only script is the theme switch, inlined in
  the head so a saved choice applies before the first paint; with JavaScript off the
  switch hides itself and the page still follows `prefers-color-scheme`.
