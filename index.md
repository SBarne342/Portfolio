---
title: "Home"
---

<section class="hero">
  <h1>Robotics & Autonomous Systems Engineer</h1>
  <p>Building perception pipelines, autonomous navigation stacks, and mechatronic hardware from simulation to deployment.</p>
  <div class="hero-actions">
    <a href="{{ '/projects/' | relative_url }}" class="btn">View All Projects</a>
    <a href="https://github.com/yourusername" class="btn btn-secondary">GitHub</a>
  </div>
</section>

## Featured Engineering Projects

<div class="project-grid">
  {% assign featured_projects = site.projects | where: "featured", true | sort: "order" %}
  {% for project in featured_projects %}
    <div class="card">
      <img src="{{ project.hero_image | relative_url }}" alt="{{ project.title }}">
      <div class="card-content">
        <h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
        <p>{{ project.summary }}</p>
        <div class="tags">
          {% for tag in project.tags %}
            <span class="tag">{{ tag }}</span>
          {% endfor %}
        </div>
      </div>
    </div>
  {% endfor %}
</div>
