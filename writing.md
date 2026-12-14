---
layout: page
title: Writing
description: Everything published here — essays, references, and the notes that did not fit on the front page.
permalink: /writing/
---
<ol class="post-list">
  {%- for post in site.posts %}
  <li>
    <article class="post-preview">
      <time class="post-preview-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
      <div class="post-preview-body">
        <h3 class="post-preview-title">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h3>
        <p class="post-preview-excerpt">
          {{ post.description | default: post.excerpt | strip_html | normalize_whitespace | truncate: 190 }}
        </p>
      </div>
    </article>
  </li>
  {%- endfor %}
</ol>
