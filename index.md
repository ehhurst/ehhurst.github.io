---
layout: default
title: Home
description: Portfolio of Emily Hurst, a software developer focused on secure, thoughtful, and human-centered technology.
---
<section class="hero">
    <div class="hero-content">
        <p class="eyebrow">
            Software Engineer | Former Healthcare Professional |  CS Mentor | Security & Human-Centered Design
        </p>
        <h1>
            Hi, I'm
            <span>Emily Hurst.</span>
        </h1>
        <p class="hero-description">
            I build thoughtful software that combines secure
            engineering, AI, and human-centered design.<br/>
            My path into technology began in healthcare,
            where building software to improve clinical
            workflows inspired me to pursue software
            engineering full time.
        </p>
        <div class="hero-actions">
            <a class="button button-primary"
               href="/projects">
                View My Work
            </a>
            <a class="button button-secondary" href="{{ '/about/' | relative_url }}">
                About me
            </a>
        </div>
    </div>

    <div class="hero-photo">

        <img
            src="/assets/images/headshot.jpg"
            alt="Portrait of Emily Hurst">

    </div>

</section>


<section class="section">
  <div class="section-heading">
    <div>
      <p class="eyebrow">Selected work</p>
      <h2>Featured projects</h2>
    </div>

    <a class="text-link" href="{{ '/projects/' | relative_url }}">
      View all projects →
    </a>
  </div>

  <div class="project-grid">
    {% assign featured_projects = site.projects | where: "featured", true %}

    {% for project in featured_projects %}
      <article class="project-card">
        <div class="project-card-content">
          <p class="project-type">
            {{ project.type | default: "Software project" }}
          </p>

          <h3>
            <a href="{{ project.url | relative_url }}">
              {{ project.title }}
            </a>
          </h3>

          <p>{{ project.summary }}</p>

          {% if project.technologies %}
            <ul class="tag-list" aria-label="Technologies used">
              {% for technology in project.technologies limit: 5 %}
                <li>{{ technology }}</li>
              {% endfor %}
            </ul>
          {% endif %}
        </div>

        <a
          class="project-link"
          href="{{ project.url | relative_url }}"
          aria-label="View {{ project.title }}"
        >
          View project →
        </a>
      </article>
    {% endfor %}
  </div>
</section>

<section class="section story-section">
  <div>
    <p class="eyebrow">A different path into technology</p>

    <h2>From healthcare to software development</h2>
  </div>

  <div class="story-content">
    <p>
      My transition into software began while working in emergency psychiatry,
      where I had opportunities to build tools that improved clinical and
      administrative workflows.
    </p>

    <p>
      Seeing how thoughtful software could make people's work easier led me to
      pursue a Master of Engineering in Computer Science at Virginia Tech.
    </p>

    <a class="text-link" href="{{ '/about/' | relative_url }}">
      Read more about my background →
    </a>
  </div>
</section>