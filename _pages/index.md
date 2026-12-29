---
layout: default
title: Home
id: home
permalink: /
nav: false
links:
  -
    title: Vision Baptist Church
    url: https://www.visionbaptist.com
  -
    title: 41 + Elm Photography
    url: https://beaucarpenter.pixieset.com/booking/
  -
    title: Unsplash
    url: https://unsplash.com/btcarpenter
  - 
    title: Facebook
    url: https://www.facebook.com/beautcarpenter/
  - 
    title: Twitter/X
    url: https://twitter.com/btcarpenter
  - 
    title: Email Me
    url: mailto:beaucarpenter@hey.com
---

# 👋 Hey!

I'm Beau, and you've arrived at my website. Take a look around, read a [post](/posts), or find me other places online 👇

<ul class="rows" role="list" aria-label="Elsewhere online">
{% for link in page.links %}
  <li><a href="{{ link.url }}"><span>{{ link.title }} <span aria-hidden="true">↗</span></span></a></li>
{% endfor %}
</ul>

## ✨ Latest Writing

<ul class="rows" role="list">
  {% assign recent_notes = site.notes | sort: "date" | reverse %}
  {% for note in recent_notes limit: 5 %}
    {% include post-row.html %}
  {% endfor %}
</ul>

## 📬 Email Newsletter

I'm fascinated by local church ministry, the Christian life, writing, media, and note-taking. When I post something new, I'll be sure to send you a quick email. Often, I include related links and other tidbits.

{% include subscribe.html %}
