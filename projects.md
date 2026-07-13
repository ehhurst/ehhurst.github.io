---
layout: default
title: Projects
description: Software development, AI, security, data, and human-centered design projects by Emily Hurst.
---

<section class="page-header">
  <p class="eyebrow">My work</p>
  <h1>Projects</h1>

  <p>
    A selection of client, academic, and personal projects spanning full-stack
    development, AI systems, security, data visualization, and user-centered
    design.
  </p>
</section>

<section class="project-grid project-grid-all">
  {% for project in site.projects %}
    <article class="project-card">
      <div class="project-card-content">
        <p class="project-type">
          {{ project.type | default: "Software project" }}
        </p>

        <h2>
          <a href="{{ project.url | relative_url }}">
            {{ project.title }}
          </a>
        </h2>

        <p>{{ project.summary }}</p>

        {% if project.technologies %}
          <ul class="tag-list">
            {% for technology in project.technologies limit: 5 %}
              <li>{{ technology }}</li>
            {% endfor %}
          </ul>
        {% endif %}
      </div>

      <a class="project-link" href="{{ project.url | relative_url }}">
        View project →
      </a>
    </article>
  {% endfor %}
</section>