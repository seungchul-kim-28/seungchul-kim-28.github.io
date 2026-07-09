---
layout: archive
title: Home
author_profile: false
---

# Paper Notes and Research Ideas

This site collects paper summaries, implementation notes, and early research ideas.

## Recent Papers

{% assign recent_papers = site.papers | sort: "date" | reverse %}
{% for item in recent_papers limit: 5 %}
- [{{ item.title }}]({{ item.url | relative_url }}){% if item.venue %} - {{ item.venue }}{% endif %}
{% endfor %}

## Recent Ideas

{% assign recent_ideas = site.ideas | sort: "date" | reverse %}
{% for item in recent_ideas limit: 5 %}
- [{{ item.title }}]({{ item.url | relative_url }}){% if item.status %} - {{ item.status }}{% endif %}
{% endfor %}
