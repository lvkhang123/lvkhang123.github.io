---
layout: page
title: Projects
permalink: /projects/
description: Research and coding projects.
nav: true
nav_order: 1
---

<div class="projects">
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
</div>
