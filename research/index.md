---
title: Research
layout: default
permalink: /research/
nav:
  order: 1
  tooltip: Explore our research
---

<style>
.aim-research-intro {
  max-width: 900px;
  margin: 0 auto 45px;
  text-align: center;
  font-size: 17px;
  line-height: 1.9;
  color: #475569;
}

.aim-research-area {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 45px;
  max-width: 1100px;
  margin: 50px auto;
}

.aim-research-image {
  width: 100%;
  aspect-ratio: 16 / 10;
  object-fit: cover;
  border-radius: 10px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.08);
}

.aim-research-content {
  text-align: left;
}

.aim-research-number {
  color: #0891b2;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.aim-research-content h2 {
  color: #172b45;
  font-size: 29px;
  font-weight: 600;
  text-align: left;
  margin: 12px 0 20px;
}

.aim-research-content p {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 20px;
}

.aim-research-tag {
  background: #f0f5f9;
  color: #245b85;
  padding: 7px 12px;
  border-radius: 5px;
  font-size: 12px;
}

.aim-research-reverse .aim-research-image {
  grid-column: 2;
  grid-row: 1;
}

.aim-research-reverse .aim-research-content {
  grid-column: 1;
  grid-row: 1;
}

.aim-methods-intro {
  max-width: 800px;
  margin: 0 auto 35px;
  text-align: center;
  line-height: 1.8;
  color: #475569;
}

.aim-methods-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
  max-width: 1050px;
  margin: 35px auto 50px;
}

.aim-method-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 30px 18px;
  text-align: center;
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-method-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.07);
}

.aim-method-card i {
  font-size: 32px;
  color: #245b85;
  margin-bottom: 15px;
}

.aim-method-card h3 {
  color: #172b45;
  font-size: 17px;
  font-weight: 600;
  margin: 10px 0;
}

.aim-method-card p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.7;
  margin: 0;
}

.aim-publications-intro {
  max-width: 850px;
  margin: 0 auto 30px;
  text-align: center;
  line-height: 1.9;
  color: #475569;
}

.aim-publication-summary {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 35px;
  max-width: 850px;
  margin: 30px auto 40px;
  padding: 25px 15px;
  border-top: 1px solid #e5e7eb;
  border-bottom: 1px solid #e5e7eb;
}

.aim-publication-stat {
  min-width: 130px;
  text-align: center;
}

.aim-publication-stat-number {
  display: block;
  font-size: 32px;
  font-weight: 600;
  color: #245b85;
  line-height: 1.4;
}

.aim-publication-stat-label {
  display: block;
  font-size: 13px;
  color: #64748b;
  margin-top: 5px;
}

@media (max-width: 800px) {

  .aim-research-area {
    grid-template-columns: 1fr;
    gap: 22px;
    margin: 35px auto;
  }

  .aim-research-reverse .aim-research-image {
    grid-column: 1;
    grid-row: 1;
  }

  .aim-research-reverse .aim-research-content {
    grid-column: 1;
    grid-row: 2;
  }

  .aim-methods-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 500px) {

  .aim-methods-grid {
    grid-template-columns: 1fr;
  }

  .aim-research-content h2 {
    font-size: 24px;
  }

  .aim-publication-summary {
    gap: 20px;
  }

  .aim-publication-stat-number {
    font-size: 26px;
  }
}
</style>

# Research

<p class="aim-research-intro">
The AI and Measurement (AIM) Lab at Clemson University
investigates the intersection of artificial intelligence,
educational measurement, creativity, and human learning.
Our interdisciplinary research integrates computational
methods, psychometric modeling, and learning sciences
to advance innovative approaches to understanding,
assessing, and supporting learning.
</p>

{% include section.html %}

## Core Research Areas

<div class="aim-research-area">

<img
  class="aim-research-image"
  src="{{ 'images/machine-learning.jpg' | relative_url }}"
  alt="Machine learning research"
  loading="lazy"
>

<div class="aim-research-content">

<span class="aim-research-number">
Research Area 01
</span>

<h2>Machine Learning</h2>

<p>
We investigate how machine learning and artificial
intelligence can advance educational measurement,
learning analytics, and intelligent assessment.
Our research explores computational approaches to
identifying patterns in complex data, modeling learning
processes, and developing innovative methods for
understanding human performance.
</p>

<div class="aim-research-tags">
  <span class="aim-research-tag">Artificial Intelligence</span>
  <span class="aim-research-tag">Machine Learning</span>
  <span class="aim-research-tag">Learning Analytics</span>
  <span class="aim-research-tag">Computational Modeling</span>
</div>

</div>
</div>

<div class="aim-research-area aim-research-reverse">

<img
  class="aim-research-image"
  src="{{ 'images/game-based-learning.jpg' | relative_url }}"
  alt="Game-based learning research"
  loading="lazy"
>

<div class="aim-research-content">

<span class="aim-research-number">
Research Area 02
</span>

<h2>Game-Based Learning</h2>

<p>
We explore the potential of games and interactive
digital environments to support learning, engagement,
and assessment. By examining learner behavior and
performance within game-based environments, we seek
to develop innovative approaches to understanding
learning processes and measuring complex skills.
</p>

<div class="aim-research-tags">
  <span class="aim-research-tag">Game-Based Assessment</span>
  <span class="aim-research-tag">Digital Learning</span>
  <span class="aim-research-tag">Learner Engagement</span>
  <span class="aim-research-tag">Behavioral Analytics</span>
</div>

</div>
</div>

<div class="aim-research-area">

<img
  class="aim-research-image"
  src="{{ 'images/creativity.jpg' | relative_url }}"
  alt="Creativity research"
  loading="lazy"
>

<div class="aim-research-content">

<span class="aim-research-number">
Research Area 03
</span>

<h2>Creativity</h2>

<p>
We investigate the nature, development, and assessment
of creativity across educational and interdisciplinary
contexts. Our research integrates psychological,
psychometric, and computational perspectives to
advance the measurement of creative thinking,
creative performance, and human innovation.
</p>

<div class="aim-research-tags">
  <span class="aim-research-tag">Creativity Assessment</span>
  <span class="aim-research-tag">Creative Thinking</span>
  <span class="aim-research-tag">Artistic Creativity</span>
  <span class="aim-research-tag">Computational Assessment</span>
</div>

</div>
</div>

{% include section.html %}

## Research Methodologies

<p class="aim-methods-intro">
Our research draws upon complementary theoretical,
computational, and quantitative methodologies to
address complex questions about intelligence,
measurement, and learning.
</p>

<div class="aim-methods-grid">

<div class="aim-method-card">
  <i class="fa-solid fa-brain"></i>
  <h3>Artificial Intelligence</h3>
  <p>
    Computational approaches to intelligent systems,
    learning, and assessment.
  </p>
</div>

<div class="aim-method-card">
  <i class="fa-solid fa-chart-line"></i>
  <h3>Psychometrics</h3>
  <p>
    Statistical models for understanding and
    measuring psychological and educational constructs.
  </p>
</div>

<div class="aim-method-card">
  <i class="fa-solid fa-ruler-combined"></i>
  <h3>Educational Measurement</h3>
  <p>
    Innovative approaches to assessing knowledge,
    skills, and learning outcomes.
  </p>
</div>

<div class="aim-method-card">
  <i class="fa-solid fa-database"></i>
  <h3>Learning Analytics</h3>
  <p>
    Data-driven investigation of learner behavior,
    performance, and learning processes.
  </p>
</div>

<div class="aim-method-card">
  <i class="fa-solid fa-scale-balanced"></i>
  <h3>Test Bias and Fairness</h3>
  <p>
    Investigating equity, validity, and fairness
    in educational assessment.
  </p>
</div>

<div class="aim-method-card">
  <i class="fa-solid fa-calculator"></i>
  <h3>Item Response Theory</h3>
  <p>
    Statistical modeling of assessment responses
    and underlying latent abilities.
  </p>
</div>

</div>

{% include section.html %}

## Publications by Lab Members

<p class="aim-publications-intro">
Explore scholarly publications and research contributions
from members of the AI and Measurement (AIM) Lab.
Our publications span artificial intelligence,
educational measurement, learning sciences,
computational neuroscience, and healthcare analytics.
</p>

{% assign publication_count = site.data.citations | size %}

{% assign journal_names = "" | split: "," %}

{% for citation in site.data.citations %}
  {% assign citation_id = citation.id | downcase %}
  {% unless citation_id contains "10.1109/icipw" %}
    {% if citation.publisher and citation.publisher != "" %}
      {% assign journal_names = journal_names | push: citation.publisher %}
    {% endif %}
  {% endunless %}
{% endfor %}

{% assign journal_count = journal_names | uniq | size %}

<div class="aim-publication-summary">

<div class="aim-publication-stat">
  <span class="aim-publication-stat-number">
    {{ publication_count }}
  </span>
  <span class="aim-publication-stat-label">
    Scholarly Publications
  </span>
</div>

<div class="aim-publication-stat">
  <span class="aim-publication-stat-number">
    {{ journal_count }}
  </span>
  <span class="aim-publication-stat-label">
    Academic Journals
  </span>
</div>

</div>

{% include search-box.html %}

{% include search-info.html %}

{% include list.html
  data="citations"
  component="citation"
  style="rich"
%}

{% include section.html %}

## Research Collaboration

We welcome opportunities to collaborate with researchers,
educators, institutions, and interdisciplinary teams
interested in artificial intelligence, educational
measurement, creativity, and human learning.

{%
  include button.html
  link="contact"
  text="Collaborate with AIM Lab"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}
