---
title: News
layout: default
permalink: /news/
description: Research highlights, academic achievements, and news from the AI and Measurement Lab at Clemson University.
nav:
  order: 5
  tooltip: Lab news and academic achievements
---

<style>

.aim-news-feed {
  max-width: 1050px;
  margin: 0 auto;
  font-family: "Inter", Arial, sans-serif;
  color: #111111;
  text-align: left;
}

.aim-news-feed h1 {
  font-size: 36px !important;
  font-weight: 700 !important;
  color: #111111 !important;
  margin: 0 0 12px !important;
}

.aim-news-feed .news-introduction {
  font-size: 16px !important;
  line-height: 1.7 !important;
  margin: 0 0 24px !important;
  color: #222222 !important;
}

.aim-news-feed .news-year {
  font-size: 23px !important;
  font-weight: 700 !important;
  color: #111111 !important;
  margin: 24px 0 12px !important;
  padding: 0 0 8px !important;
  border-bottom: 1px solid #e5e5e5 !important;
}

.aim-news-feed .news-list {
  list-style-type: disc;
  padding-left: 22px;
  margin: 0;
}

.aim-news-feed .news-item {
  font-size: 16px !important;
  line-height: 1.7 !important;
  color: #222222 !important;
  text-align: left !important;
  margin: 0 0 12px !important;
  padding-left: 3px;
  overflow-wrap: break-word;
}

.aim-news-feed .news-item p {
  display: inline;
  margin: 0 !important;
  padding: 0 !important;
  font-size: inherit !important;
  line-height: inherit !important;
}

.aim-news-feed strong {
  color: #111111 !important;
  font-weight: 700 !important;
}

.aim-news-feed a {
  color: #111111 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px;
}

.aim-news-feed a:hover {
  color: #555555 !important;
}

.aim-news-feed .news-bottom {
  border-top: 1px solid #e5e5e5;
  margin-top: 24px;
  padding-top: 16px;
  font-size: 14px;
}

@media (max-width: 600px) {

  .aim-news-feed h1 {
    font-size: 28px !important;
  }

  .aim-news-feed .news-year {
    font-size: 21px !important;
  }

  .aim-news-feed .news-item {
    font-size: 15px !important;
    line-height: 1.7 !important;
  }

  .aim-news-feed .news-list {
    padding-left: 18px;
  }

}

</style>

<div class="aim-news-feed">

  <h1>News</h1>

  <p class="news-introduction">
    Research highlights, academic achievements,
    and updates from the AI and Measurement Lab.
  </p>

  {% assign news_groups = site.data.news | group_by: "year" | sort: "name" | reverse %}

  {% for group in news_groups %}

    <h2 class="news-year">
      {{ group.name }}
    </h2>

    <ul class="news-list">

      {% for item in group.items %}

        <li class="news-item">
          {{ item.text | markdownify }}
        </li>

      {% endfor %}

    </ul>

  {% else %}

    <p>News and academic updates will appear here.</p>

  {% endfor %}

  <div class="news-bottom">

    <a href="{{ '/research/' | relative_url }}">
      Research and Publications
    </a>

    &nbsp;&middot;&nbsp;

    <a href="{{ '/team/' | relative_url }}">
      Our Research Team
    </a>

  </div>

</div>
