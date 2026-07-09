---
layout: default
title: Papers
permalink: /papers/
---

# Papers

{% assign items = site.papers | sort: "date" | reverse %}
{% for item in items %}
## [{{ item.title }}]({{ item.url | relative_url }})

{% if item.authors %}**Authors:** {{ item.authors }}{% endif %}
{% if item.venue %}  
**Venue:** {{ item.venue }}{% endif %}
{% if item.tags %}  
**Tags:** {{ item.tags | join: ", " }}{% endif %}

{{ item.excerpt }}
{% endfor %}
