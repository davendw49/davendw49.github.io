---
layout: homepage
title: All News
permalink: /news/
---

## All News

<p style="margin:0 0 12px;"><a href="{{ site.baseurl }}/">&larr; Back to homepage</a></p>
{% assign current_year = "" %}
{%- for item in site.data.news -%}
{%- assign y = item.date | slice: 0, 4 -%}
{%- if y != current_year %}

### {{ y }}

{% assign current_year = y -%}
{%- endif %}
- **[{{ item.date }}]** {{ item.text }}
{%- endfor %}
