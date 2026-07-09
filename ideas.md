---
layout: default
title: Ideas
permalink: /ideas/
---

# Ideas

{% assign items = site.ideas | sort: "date" | reverse %}
{% for item in items %}
## [{{ item.title }}]({{ item.url | relative_url }})

{% if item.status %}**Status:** {{ item.status }}{% endif %}
{% if item.tags %}  
**Tags:** {{ item.tags | join: ", " }}{% endif %}

{{ item.excerpt }}
{% endfor %}
