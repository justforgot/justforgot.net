---
title: Projects
---
<ul>
{% for f in site.static_files %}{% if f.path contains '/files/' %}
<li><a href="{{ f.path | relative_url }}" download>{{ f.name }}</a></li>
{% endif %}{% endfor %}
</ul>
