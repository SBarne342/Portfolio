---
title: "Projects"
permalink: /projects/
---

<section class="page-header">
  <h1>Engineering Projects</h1>
  <p>End-to-end systems spanning autonomous navigation, computer vision, robotic manipulation, and embedded hardware.</p>
</section>

<!-- Dynamic Tag Filter Bar -->
<div class="filter-bar" id="filter-bar">
  <button class="filter-btn active" data-filter="all">All</button>
  {% assign all_tags = "" | split: "" %}
  {% for project in site.projects %}
    {% for tag in project.tags %}
      {% unless all_tags contains tag %}
        {% assign all_tags = all_tags | push: tag %}
      {% endunless %}
    {% endfor %}
  {% endfor %}
  {% assign sorted_tags = all_tags | sort %}
  {% for tag in sorted_tags %}
    <button class="filter-btn" data-filter="{{ tag | slugify }}">{{ tag }}</button>
  {% endfor %}
</div>

<!-- Complete Project Grid -->
<div class="project-grid" id="project-grid">
  {% assign sorted_projects = site.projects | sort: "order" | reverse %}
  {% for project in sorted_projects %}
    {% capture tag_slugs %}{% for tag in project.tags %}{{ tag | slugify }} {% endfor %}{% endcapture %}
    <div class="card project-item" data-tags="{{ tag_slugs | strip }}">
      {% if project.hero_image %}
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.hero_image | relative_url }}" alt="{{ project.title }}">
        </a>
      {% endif %}
      <div class="card-content">
        <span class="card-date">{{ project.date_range }}</span>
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

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const buttons = document.querySelectorAll(".filter-btn");
    const items = document.querySelectorAll(".project-item");

    buttons.forEach(btn => {
      btn.addEventListener("click", () => {
        buttons.forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        const filter = btn.getAttribute("data-filter");

        items.forEach(item => {
          const tags = item.getAttribute("data-tags").split(" ");
          if (filter === "all" || tags.includes(filter)) {
            item.style.display = "flex";
          } else {
            item.style.display = "none";
          }
        });
      });
    });
  });
</script>
