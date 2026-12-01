---
layout: default
title: Research
subtitle: "Computational music generation, NIME, and statistical learning."
permalink: /projects/
custom_css: projects
---

{% if page.custom_css %}
  <link rel="stylesheet" href="{{ '/assets/css/' | append: page.custom_css | append: '.css' | relative_url }}">
{% endif %}

<div class="research-list reveal-card">
  {% assign sorted_projects = site.projects | sort: "order" %}
  {% for project in sorted_projects %}
    <div class="card research-card">
      <div class="card-pad">
        
        <h3 class="research-title">
          <a href="{{ project.url | relative_url }}" class="card-stretched-link">
            {{ project.title }}
          </a>
        </h3>

        <div class="research-meta">
          {% if project.venue %}{{ project.venue }} · {% endif %}{{ project.year }}
        </div>

        <div class="research-links">
          {% if project.pdf and project.pdf != "" %}
            <a href="{{ project.pdf | relative_url }}" class="action-pill" target="_blank" rel="noopener">
              <i class="fa-solid fa-file-pdf"></i> PDF
            </a>
          {% endif %}
          {% if project.code and project.code != "" %}
            <a href="{{ project.code }}" class="action-pill" target="_blank" rel="noopener">
              <i class="fa-solid fa-code"></i> Code
            </a>
          {% endif %}
          <a href="{{ project.url | relative_url }}" class="action-pill details-pill">
            Details <i class="fa-solid fa-arrow-right"></i>
          </a>
        </div>

        <p class="research-abstract">{{ project.summary }}</p>
      </div>
    </div>
  {% endfor %}
</div>