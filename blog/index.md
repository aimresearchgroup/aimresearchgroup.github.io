---
title: Blog
layout: default
permalink: /blog/
nav:
  order: 5
  tooltip: Research insights, scientific perspectives, and lab news
---

<style>
.aim-blog-hero {
  max-width: 950px;
  margin: 20px auto 50px;
  text-align: center;
}

.aim-blog-eyebrow {
  color: #0891b2;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-bottom: 18px;
}

.aim-blog-subtitle {
  color: #245b85;
  font-size: 24px;
  line-height: 1.6;
  margin: 20px auto;
}

.aim-blog-intro {
  max-width: 850px;
  margin: 25px auto;
  color: #475569;
  font-size: 16px;
  line-height: 1.95;
}

.aim-blog-categories {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 22px;
  max-width: 1100px;
  margin: 35px auto 50px;
}

.aim-blog-category {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 30px 18px;
  text-align: center;
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-blog-category:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.07);
}

.aim-blog-category i {
  font-size: 32px;
  color: #245b85;
  margin-bottom: 15px;
}

.aim-blog-category h3 {
  color: #172b45;
  font-size: 18px;
  margin: 12px 0;
}

.aim-blog-category p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.8;
  margin: 0;
}

.aim-blog-section-intro {
  max-width: 800px;
  margin: 20px auto 35px;
  text-align: center;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-blog-empty {
  max-width: 900px;
  margin: 35px auto;
  padding: 55px 25px;
  border: 1px dashed #cbd5e1;
  border-radius: 10px;
  background: #f8fafc;
  text-align: center;
}

.aim-blog-empty i {
  color: #245b85;
  font-size: 45px;
  margin-bottom: 20px;
}

.aim-blog-empty h3 {
  color: #172b45;
  font-size: 22px;
  margin: 15px 0;
}

.aim-blog-empty p {
  max-width: 650px;
  margin: 15px auto;
  color: #64748b;
  font-size: 15px;
  line-height: 1.9;
}

.aim-blog-count {
  text-align: center;
  color: #64748b;
  font-size: 13px;
  margin: 20px auto;
}

.aim-blog-connect {
  max-width: 950px;
  margin: 40px auto;
  padding: 45px 25px;
  background: #f3f7fa;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-align: center;
}

.aim-blog-connect h2 {
  color: #172b45;
  font-size: 27px;
}

.aim-blog-connect p {
  max-width: 750px;
  margin: 20px auto;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-blog-buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 25px;
}

.aim-blog-button {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 12px 22px;
  border-radius: 5px;
  background: #245b85;
  color: #ffffff !important;
  text-decoration: none;
  font-size: 14px;
  transition: background 0.2s ease;
}

.aim-blog-button:hover {
  background: #172b45;
}

.aim-blog-button-secondary {
  background: transparent;
  border: 1px solid #245b85;
  color: #245b85 !important;
}

.aim-blog-button-secondary:hover {
  background: #e5edf4;
}

@media (max-width: 900px) {

  .aim-blog-categories {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .aim-blog-subtitle {
    font-size: 21px;
  }
}

@media (max-width: 500px) {

  .aim-blog-categories {
    grid-template-columns: 1fr;
  }

  .aim-blog-eyebrow {
    letter-spacing: 1.5px;
  }

  .aim-blog-empty {
    padding: 35px 20px;
  }
}
</style>

<div class="aim-blog-hero">

<p class="aim-blog-eyebrow">
Discovery · Perspectives · Scientific Communication
</p>

<h1>AIM Lab Insights</h1>

<p class="aim-blog-subtitle">
Exploring ideas, sharing discoveries,
and advancing scientific conversations.
</p>

<p class="aim-blog-intro">
AIM Lab Insights is a platform for sharing research
developments, scientific perspectives, academic
activities, and discoveries from the AI and
Measurement Lab at Clemson University.
</p>

<p class="aim-blog-intro">
Through accessible scientific communication,
we aim to connect researchers, educators, students,
and broader communities with emerging ideas
at the intersection of artificial intelligence,
measurement science, creativity, and human learning.
</p>

</div>

{% include section.html %}

## Explore Our Insights

<p class="aim-blog-section-intro">
Discover perspectives, research contributions,
and academic developments across our
interdisciplinary research community.
</p>

<div class="aim-blog-categories">

<div class="aim-blog-category">

<i class="fa-solid fa-newspaper"></i>

<h3>Lab News</h3>

<p>
Announcements, research milestones,
lab developments, and achievements
from our research community.
</p>

</div>

<div class="aim-blog-category">

<i class="fa-solid fa-book-open"></i>

<h3>Research Highlights</h3>

<p>
Exploring recent publications,
scientific findings, methodological
advances, and research contributions.
</p>

</div>

<div class="aim-blog-category">

<i class="fa-solid fa-lightbulb"></i>

<h3>Research Perspectives</h3>

<p>
Scientific reflections and emerging
ideas in artificial intelligence,
measurement, creativity, and learning.
</p>

</div>

<div class="aim-blog-category">

<i class="fa-solid fa-graduation-cap"></i>

<h3>Academic Activities</h3>

<p>
Conference presentations, workshops,
seminars, academic engagement,
and research collaboration.
</p>

</div>

</div>

{% include section.html %}

## Latest Articles and Updates

<p class="aim-blog-section-intro">
Explore research insights, scientific perspectives,
and updates from members of the AIM Lab.
</p>

{% assign post_count = site.posts | size %}

{% if post_count > 0 %}

<p class="aim-blog-count">
{{ post_count }} published
{% if post_count == 1 %}
article
{% else %}
articles
{% endif %}
</p>

{% include search-box.html %}

{% include tags.html tags=site.tags %}

{% include search-info.html %}

{% include list.html data="posts" component="post-excerpt" %}

{% else %}

<div class="aim-blog-empty">

<i class="fa-solid fa-pen-nib"></i>

<h3>New Insights Coming Soon</h3>

<p>
We look forward to sharing scientific perspectives,
research highlights, academic developments,
and stories from our interdisciplinary
research community.
</p>

<p>
In the meantime, explore our research areas
and scholarly publications to learn more
about the work of the AIM Lab.
</p>

<div class="aim-blog-buttons">

<a
  class="aim-blog-button"
  href="{{ 'research/' | relative_url }}"
>
  <i class="fa-solid fa-book-open"></i>
  Explore Our Research
</a>

</div>

</div>

{% endif %}

{% include section.html %}

<div class="aim-blog-connect">

<h2>Connecting Science and Community</h2>

<p>
Scientific discovery extends beyond scholarly
publications. Through research communication,
interdisciplinary dialogue, and academic engagement,
we seek to make scientific ideas accessible
and encourage meaningful conversations.
</p>

<p>
Connect with the AIM Lab to explore our research,
learn about our team, and discover opportunities
for interdisciplinary collaboration.
</p>

<div class="aim-blog-buttons">

<a
  class="aim-blog-button"
  href="{{ 'contact/' | relative_url }}"
>
  <i class="fa-solid fa-envelope"></i>
  Connect With Us
</a>

<a
  class="aim-blog-button aim-blog-button-secondary"
  href="{{ 'team/' | relative_url }}"
>
  <i class="fa-solid fa-users"></i>
  Meet Our Researchers
</a>

<a
  class="aim-blog-button aim-blog-button-secondary"
  href="{{ 'projects/' | relative_url }}"
>
  <i class="fa-solid fa-microscope"></i>
  Explore Our Projects
</a>

</div>

</div>
