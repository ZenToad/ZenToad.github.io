---
layout: default
title: Home
---

# Indie Game Programming

Welcome.

This site is where I write about:
- Engine development
- Game mechanics
- Rendering experiments
- Prototypes

## Articles

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }})
{% endfor %}
