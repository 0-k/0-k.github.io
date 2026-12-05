---
layout: page
title: BLOG
permalink: /blog/
description: "Blog posts by Martin Klein on energy systems, batteries in Germany, Python, data and the web."
---

<h1>Latest Posts</h1>

<ul>
  {% for post in site.posts %}
    {% unless post.archived %}
    <li>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      {{ post.excerpt }}
    </li>
    {% endunless %}
  {% endfor %}
</ul>

<p><a href="{{ "/blog/archive/" | relative_url }}">Older posts in the archive</a></p>
