---
title: News
layout: default
permalink: /news/
description: Latest research publications, academic achievements, announcements, and activities from the AI and Measurement Lab at Clemson University.
nav:
  order: 5
  tooltip: Latest research news and academic activities
---

<style>

.aim-news {
  max-width: 1120px;
  margin: 0 auto;
  color: #111111;
  font-family: "Inter", Arial, sans-serif;
  text-align: left;
}

.aim-news *,
.aim-news *::before,
.aim-news *::after {
  box-sizing: border-box;
}

.aim-news-header {
  margin: 0 0 24px;
}

.aim-news-header h1 {
  font-size: 36px;
  font-weight: 700;
  line-height: 1.3;
  margin: 0 0 12px;
  color: #111111;
}

.aim-news-header p {
  max-width: 850px;
  font-size: 16px;
  line-height: 1.7;
  color: #222222;
  margin: 0;
}

.aim-news-filters {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  padding: 18px 0;
  margin: 0 0 8px;
  border-top: 1px solid #e5e5e5;
  border-bottom: 1px solid #e5e5e5;
}

.aim-news-filter {
  appearance: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #ffffff;
  color: #111111;
  border: 1px solid #d4d4d4;
  border-radius: 4px;
  padding: 8px 14px;
  font-family: inherit;
  font-size: 13px;
  font-weight: 500;
  line-height: 1.5;
  cursor: pointer;
}

.aim-news-filter:hover {
  background: #f5f5f5;
}

.aim-news-filter[aria-pressed="true"] {
  background: #111111;
  color: #ffffff;
  border-color: #111111;
}

.aim-news-filter:focus-visible {
  outline: 2px solid #111111;
  outline-offset: 3px;
}

.aim-news-list {
  margin: 0;
}

.aim-news-article {
  display: block;
  padding: 24px 0;
  margin: 0;
  border-bottom: 1px solid #e5e5e5;
}

.aim-news-article[hidden] {
  display: none !important;
}

.aim-news-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 14px;
  font-size: 13px;
  line-height: 1.6;
  color: #444444;
  margin-bottom: 8px;
}

.aim-news-label {
  font-weight: 600;
  color: #111111;
}

.aim-news-article h2 {
  font-size: 23px !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  border: none !important;
}

.aim-news-article h2 a {
  color: #111111 !important;
  text-decoration: none !important;
}

.aim-news-article h2 a:hover {
  text-decoration: underline !important;
}

.aim-news-article p {
  max-width: 850px;
  font-size: 16px;
  line-height: 1.7;
  margin: 0 0 10px;
  color: #222222;
}

.aim-news-read {
  display: inline-block;
  margin-top: 5px;
  color: #111111 !important;
  font-size: 14px;
  font-weight: 600;
  text-decoration: underline;
  text-underline-offset: 3px;
}

.aim-news-empty {
  padding: 24px 0;
  margin: 0;
}

.aim-news-empty[hidden] {
  display: none !important;
}

.aim-news-empty h2 {
  font-size: 22px !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 0 12px !important;
}

.aim-news-empty p {
  max-width: 750px;
  margin: 0 0 12px;
  color: #222222;
  font-size: 16px;
  line-height: 1.7;
}

.aim-news-count {
  font-size: 13px;
  color: #444444;
  padding: 12px 0 0;
}

.aim-news-related {
  border-top: 1px solid #e5e5e5;
  margin-top: 24px;
  padding-top: 18px;
  display: flex;
  flex-wrap: wrap;
  gap: 12px 24px;
}

.aim-news-related a {
  color: #111111 !important;
  font-size: 14px;
  font-weight: 500;
  text-decoration: underline;
}

@media (max-width: 600px) {

  .aim-news-header h1 {
    font-size: 28px;
  }

  .aim-news-filter {
    padding: 7px 11px;
    font-size: 12px;
  }

  .aim-news-article {
    padding: 20px 0;
  }

  .aim-news-article h2 {
    font-size: 20px !important;
  }

  .aim-news-related {
    flex-direction: column;
    gap: 10px;
  }

}

</style>

<div class="aim-news">

  <div class="aim-news-header">

    <h1>News &amp; Updates</h1>

    <p>
      The latest research developments, publications,
      academic achievements, and activities from the
      AI and Measurement Lab at Clemson University.
    </p>

  </div>

  <div class="aim-news-filters"
       role="group"
       aria-label="Filter news articles">

    <button
      type="button"
      class="aim-news-filter"
      data-filter="all"
      aria-pressed="true">
      All News
    </button>

    <button
      type="button"
      class="aim-news-filter"
      data-filter="publications"
      aria-pressed="false">
      Publications
    </button>

    <button
      type="button"
      class="aim-news-filter"
      data-filter="lab-news"
      aria-pressed="false">
      Lab News
    </button>

    <button
      type="button"
      class="aim-news-filter"
      data-filter="conferences"
      aria-pressed="false">
      Conferences
    </button>

    <button
      type="button"
      class="aim-news-filter"
      data-filter="achievements"
      aria-pressed="false">
      Achievements
    </button>

    <button
      type="button"
      class="aim-news-filter"
      data-filter="research-insights"
      aria-pressed="false">
      Research Insights
    </button>

  </div>

  {% assign post_count = site.posts | size %}

  <div
    class="aim-news-count"
    id="aim-news-count"
    aria-live="polite">
    {{ post_count }} published updates
  </div>

  <div class="aim-news-list">

    {% for post in site.posts %}

      {% assign news_category = post.news_category | default: post.categories.first | default: "Lab News" %}
      {% assign category_slug = news_category | slugify %}

      <article
        class="aim-news-article"
        data-category="{{ category_slug | escape }}">

        <div class="aim-news-meta">

          <span class="aim-news-label">
            {{ news_category | escape }}
          </span>

          <time datetime="{{ post.date | date_to_xmlschema }}">
            {{ post.date | date: "%B %d, %Y" }}
          </time>

          {% if post.author %}

          <span>
            {{ post.author | escape }}
          </span>

          {% endif %}

        </div>

        <h2>

          <a href="{{ post.url | relative_url }}">
            {{ post.title | escape }}
          </a>

        </h2>

        <p>
          {{ post.description
             | default: post.excerpt
             | strip_html
             | truncatewords: 45
             | escape }}
        </p>

        <a
          class="aim-news-read"
          href="{{ post.url | relative_url }}"
          aria-label="Read more about {{ post.title | escape }}">
          Read more &rarr;
        </a>

      </article>

    {% endfor %}

  </div>

  <div
    class="aim-news-empty"
    id="aim-news-empty"
    {% if post_count > 0 %}hidden{% endif %}>

    <h2 id="aim-news-empty-title">
      News and Updates Coming Soon
    </h2>

    <p id="aim-news-empty-message">
      Research announcements, publication highlights,
      conference activities, and academic achievements
      will be shared here as they become available.
    </p>

    <a href="{{ 'research/' | relative_url }}">
      Explore our research and publications &rarr;
    </a>

  </div>

  <div class="aim-news-related">

    <a href="{{ 'research/' | relative_url }}">
      Research and Publications
    </a>

    <a href="{{ 'team/' | relative_url }}">
      Meet Our Team
    </a>

    <a href="{{ 'contact/' | relative_url }}">
      Contact AIM Lab
    </a>

  </div>

</div>

<script>
(function () {

  const newsPage = document.querySelector(".aim-news");

  if (!newsPage) return;

  const filters = newsPage.querySelectorAll(
    ".aim-news-filter"
  );

  const articles = newsPage.querySelectorAll(
    ".aim-news-article"
  );

  const emptyState = document.getElementById(
    "aim-news-empty"
  );

  const emptyTitle = document.getElementById(
    "aim-news-empty-title"
  );

  const emptyMessage = document.getElementById(
    "aim-news-empty-message"
  );

  const countLabel = document.getElementById(
    "aim-news-count"
  );

  function filterNews(category) {

    let visibleCount = 0;

    filters.forEach(function (button) {

      button.setAttribute(
        "aria-pressed",
        String(button.dataset.filter === category)
      );

    });

    articles.forEach(function (article) {

      const show =
        category === "all" ||
        article.dataset.category === category;

      article.hidden = !show;

      if (show) visibleCount++;

    });

    countLabel.textContent =
      visibleCount +
      (visibleCount === 1
        ? " published update"
        : " published updates");

    emptyState.hidden = visibleCount !== 0;

    if (visibleCount === 0) {

      if (category === "all") {

        emptyTitle.textContent =
          "News and Updates Coming Soon";

        emptyMessage.textContent =
          "Research announcements, publication highlights, conference activities, and academic achievements will be shared here as they become available.";

      } else {

        emptyTitle.textContent =
          "No Updates in This Category Yet";

        emptyMessage.textContent =
          "New updates will appear here when they are published.";

      }

    }

  }

  filters.forEach(function (button) {

    button.addEventListener("click", function () {

      filterNews(button.dataset.filter);

    });

  });

  filterNews("all");

})();
</script>
