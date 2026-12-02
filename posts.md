---
layout: default
---
# Posts
<div class="list" markdown="1">
{% for post in site.post %}
• [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
</div>