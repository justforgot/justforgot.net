---
title: Server status
---
{% include servers.html %}

{% assign photos = site.static_files | sort: "path" %}
{% for f in photos %}{% if f.path contains '/server-photos/' %}
<p><a href="{{ f.path }}"><img src="{{ f.path }}" alt="Screenshot: {{ f.basename }}"></a></p>
{% endif %}{% endfor %}
