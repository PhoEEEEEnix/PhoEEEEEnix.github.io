---
layout: page
title: Projects
permalink: /projects/
---

Here is an overview of my engineering projects.

{% assign sorted_projects = site.projects | sort: "order" 	| reverse %}
{% for project in sorted_projects %}
<div style="display: flex; align-items: center; gap: 1.5rem; flex-wrap: wrap; padding: 1.25rem 0; border-bottom: 1px solid #e8e8e8;">
  {% if project.image %}
  <div style="flex: 0 0 180px;">
    <a href="{{ project.url | relative_url }}">
      <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" style="width: 180px; height: 120px; object-fit: cover; border-radius: 8px; display: block;">
    </a>
  </div>
  {% endif %}
  <div style="flex: 1 1 260px;">
    <h3 style="margin-bottom: 0.4rem;">
      <a href="{{ project.url | relative_url }}" style="text-decoration: none;">{{ project.title }}</a>
    </h3>
    <p style="margin-bottom: 0.5rem;">{{ project.summary }}</p>
    <a href="{{ project.url | relative_url }}" style="font-weight: 600;">Read more &rarr;</a>
  </div>
</div>
{% endfor %}