---
layout: page
permalink: /research/
title: Research
#description: Selected work in operations research, operations management, and optimization.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Papers live in _data/papers.yml -->

<div class="research-list">
{% for paper in site.data.papers %}
{% include research_item.liquid paper=paper %}
{% endfor %}
</div>
