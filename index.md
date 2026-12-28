---
layout: single
author_profile: true
title: "Home"
---

I have a broad set of interests. 

## Recent Notes

{% assign notes = site.posts | where_exp: "post", "post.gallery_only != true" %}
<ul>
  {% for post in notes limit:7 %}
    <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
  {% endfor %}
</ul>

To view older notes, click [here]({{ "/notes/" | relative_url }}).
