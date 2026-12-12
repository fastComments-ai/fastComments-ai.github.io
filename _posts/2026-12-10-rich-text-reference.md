---
title: The rich text reference
description: Every element this blog can render, in one place. Copy from here when writing.
date: 2026-12-10 09:00:00 +0800
tags: [reference, template]
---

This page is the template. Everything below is plain Markdown that the site turns into
styled HTML — headings, lists, tables, code, figures, callouts, footnotes. When you start
a new post, copy this file, delete what you do not need, and keep writing.

## Front matter

Posts live in `_posts/` and are named `YYYY-MM-DD-slug.md`. The file name sets the URL.
The block at the top sets everything else:

```yaml
---
title: The rich text reference
description: One sentence for the list, the feed, and search results.
date: 2026-12-10 09:00:00 +0800
tags: [reference, template]
---
```

`title` and `date` are required. `description` is strongly recommended — it is the post's
meta description and the summary on the home page.

## Text

Regular paragraphs are the default. You can write **bold**, *italic*, ***both***,
`inline code`, ~~struck text~~, a [link](https://example.com), and even a line break at the
end of a sentence  
like this one. Keyboard keys look like <kbd>⌘</kbd> <kbd>K</kbd>, and
<mark>a marked phrase</mark> uses the `mark` tag.

Long paragraphs are where the measure matters. This one exists to show the line length:
about sixty-eight characters is comfortable, past ninety the eye starts losing its place on
the return sweep. If a paragraph runs longer than four or five lines, it probably wants to
be two paragraphs.

## Headings

Use `##` for sections and `###` for subsections. The page title is `#` and comes from the
front matter, so a second `#` in the body would break the outline.

### A third-level heading

#### A fourth-level heading

## Lists

Unordered lists for things without order:

- Typography: measure, scale, and rhythm.
- Color: semantic tokens, contrast, and dark mode.
  - Nested items indent and keep their own markers.
  - Keep nesting to two levels.
- Motion: duration, easing, and what should not animate at all.

Ordered lists for steps:

1. Write the draft in Markdown.
2. Preview it locally with `bundle exec jekyll serve`.
3. Commit, push, and let GitHub Pages rebuild.

## Quotes and callouts

A blockquote for someone else's words:

> Perfection is achieved, not when there is nothing more to add, but when there is nothing
> left to take away.
>
> — Antoine de Saint-Exupéry

Callouts are HTML, because Markdown has no opinion about them. Two variants ship with the
stylesheet:

<div class="callout">
  <p class="callout-title">Note</p>
  <p>Use a note to add context that does not belong in the main argument — a caveat, a
  version number, a link to the previous post.</p>
</div>

<div class="callout callout--warn">
  <p class="callout-title">Careful</p>
  <p>Use a warning for the thing that breaks if the reader skips a step. Keep it short;
  a page of warnings is a page nobody reads.</p>
</div>

## Code

Inline code gets a tinted background: call `build()` once, not inside the loop.

Fenced blocks with a language get syntax highlighting:

```js
export function readingTime(text, wordsPerMinute = 200) {
  const words = text.trim().split(/\s+/).filter(Boolean).length;
  return Math.max(1, Math.round(words / wordsPerMinute));
}
```

```css
.prose :where(h2, h3) {
  text-wrap: balance;
  letter-spacing: -0.02em;
}
```

Long lines scroll horizontally instead of wrapping, which keeps indentation readable:

```bash
bundle exec jekyll serve --livereload --drafts --host 0.0.0.0 --port 4000
```

If a snippet contains Liquid syntax, wrap it in a raw block so Jekyll leaves the braces
alone: <code>&#123;% raw %&#125;</code> before the snippet, <code>&#123;% endraw %&#125;</code>
after it.

## Tables

| Token        | Light     | Dark      | Used for              |
| ------------ | --------- | --------- | --------------------- |
| `--fg`       | `#17181a` | `#e9e9e6` | Body text             |
| `--muted`    | `#6d7176` | `#9ba1a6` | Meta, captions        |
| `--rule`     | `#e5e5e0` | `#26292c` | Borders and dividers  |
| `--accent`   | `#2b5bd7` | `#86a7ff` | Links and focus rings |

Right-align numbers when a column is numeric:

| Month    | Posts | Words |
| -------- | ----: | ----: |
| October  |     4 | 5,120 |
| November |     6 | 8,340 |
| December |     3 | 2,900 |

## Figures

Images go in `assets/img/` and are referenced with an absolute path so they survive
permalinks. Wrap them in a `figure` when they need a caption:

<figure>
  <img src="{{ '/assets/img/measure.svg' | relative_url }}" alt="A paragraph column bounded by dashed measure lines, with a type scale ladder on the left." width="960" height="540" loading="lazy">
  <figcaption>The measure is the easy part of typography and the one most often skipped.</figcaption>
</figure>

## Dividers

Three dashes on their own line draw a divider, useful for a change of scene inside a long
post:

---

## Footnotes

Kramdown writes footnotes for you: add a marker[^1] and define it at the bottom of the
file[^long]. They render as a numbered list with backlinks, so a reader can return to the
sentence they came from.

[^1]: The marker goes where the thought interrupts, not where it ends.
[^long]: Definitions can be as long as they need to be. Keep them out of the flow of the argument; that is the whole point.

## Authoring checklist

Before publishing:

- [ ] `title`, `date`, and `description` are set.
- [ ] The first paragraph works as a summary on the home page.
- [ ] Code blocks name their language.
- [ ] Images have real `alt` text and explicit `width`/`height`.
- [ ] Links are absolute or use the `relative_url` filter.
- [ ] The post reads well at 320px wide and at 1440px wide.
