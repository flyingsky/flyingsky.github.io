---
layout: page
title: Archive
permalink: /archive/
---

<input
  type="text"
  id="archive-search"
  placeholder="Search posts (English or 中文)..."
  style="width: 100%; box-sizing: border-box; padding: 0.6rem 0.8rem; margin-bottom: 1.5rem; border: 1px solid #d0d7de; border-radius: 4px; font-size: 1rem;"
/>

<div id="archive-list">
  {% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
  {% for year in postsByYear %}
    <section class="archive-year" style="margin-bottom: 2rem;">
      <h2 style="margin-bottom: 0.75rem; border-bottom: 1px solid #eee; padding-bottom: 0.25rem;">
        {{ year.name }}
      </h2>
      <ul style="list-style: none; padding-left: 0; margin-top: 0;">
        {% for post in year.items %}
          <li class="archive-item" style="margin-bottom: 0.6rem;">
            <span style="color: #7a7a7a; font-size: 0.85em; margin-right: 0.6rem; display: inline-block; width: 3.8rem;">
              {{ post.date | date: "%b %d" }}
            </span>
            <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            {% if post.categories contains 'chinese' %}
              <span style="font-size: 0.75em; background: #f2f2f2; color: #555; padding: 2px 6px; border-radius: 3px; margin-left: 6px;">中文</span>
            {% endif %}
          </li>
        {% endfor %}
      </ul>
    </section>
  {% endfor %}
</div>

<script>
  document.getElementById('archive-search').addEventListener('input', function () {
    const query = this.value.toLowerCase().trim();
    const sections = document.querySelectorAll('.archive-year');

    sections.forEach(function (section) {
      let visibleCount = 0;
      const items = section.querySelectorAll('.archive-item');

      items.forEach(function (item) {
        const text = item.textContent.toLowerCase();
        if (text.includes(query)) {
          item.style.display = '';
          visibleCount++;
        } else {
          item.style.display = 'none';
        }
      });

      section.style.display = visibleCount > 0 ? '' : 'none';
    });
  });
</script>
