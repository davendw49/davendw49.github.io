## News [<a href="{{ site.baseurl }}/news/">All News</a>]

{% for item in site.data.news limit:10 -%}
- **[{{ item.date }}]** {{ item.text }}
{% endfor %}
