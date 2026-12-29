---
layout: page
title: 'All Posts'
permalink: /posts
nav: true
---

<ul class="rows" role="list">
  {% assign all_notes = site.notes | sort: "date" | reverse %}
  {% for note in all_notes %}
    {% include post-row.html %}
  {% endfor %}
</ul>
