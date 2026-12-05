---
layout: page
title: Archive
permalink: /blog/archive/
description: "Older blog posts by Martin Klein, kept for reference."
---

<h1>Archive</h1>

<p>Older posts, kept here for reference.</p>

<ul>
  {% for post in site.posts %}
    {% if post.archived %}
    <li>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      <p>{{ post.date | date: "%B %Y" }}</p>
    </li>
    {% endif %}
  {% endfor %}
</ul>

<p><a href="{{ "/blog/" | relative_url }}">Back to the blog</a></p>
