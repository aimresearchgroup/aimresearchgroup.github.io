---
title: Research
layout: default
permalink: /research/
description: "Research areas, methodologies, and scholarly publications of the AI and Measurement Lab at Clemson University."
nav:
  order: 2
  tooltip: "Research areas and publications"
---

<style>

.aim-research-overview {
  margin: 18px 0 28px;
}

.aim-research-details {
  border-bottom: 1px solid #dddddd;
  margin: 0;
}

.aim-research-details:first-child {
  border-top: 1px solid #dddddd;
}

.aim-research-details summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 0;
  font-size: 18px;
  font-weight: 600;
  color: #111111;
  cursor: pointer;
  list-style: none;
}

.aim-research-details summary::-webkit-details-marker {
  display: none;
}

.aim-research-details summary::after {
  content: "+";
  font-size: 23px;
  font-weight: 400;
  flex-shrink: 0;
}

.aim-research-details[open] summary::after {
  content: "\2212";
}

.aim-research-details summary:hover {
  color: #555555;
}

.aim-research-details summary:focus-visible {
  outline: 2px solid #111111;
  outline-offset: 4px;
}

.aim-research-content {
  padding: 0 0 18px;
}

.aim-research-content p {
  margin: 0 0 12px;
  font-size: 15px;
  line-height: 1.7;
}

.aim-research-content ul {
  margin: 0;
  padding-left: 22px;
}

.aim-research-content li {
  margin-bottom: 8px;
  font-size: 15px;
  line-height: 1.7;
}

.aim-publication-count {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 14px;
}

@media (max-width: 600px) {

  .aim-research-details summary {
    font-size: 16px;
    padding: 14px 0;
  }

}

</style>

# Research

Our research integrates computational intelligence,
measurement science, and learning sciences to investigate
human learning, creativity, cognition, and assessment.

<div class="aim-research-overview">

<details class="aim-research-details">

<summary>Core Research Areas</summary>

<div class="aim-research-content">

<p>
<strong>Machine Learning</strong><br>
Computational approaches to intelligent assessment,
learning analytics, predictive modeling, and understanding
complex patterns in educational and interdisciplinary data.
</p>

<p>
<strong>Game-Based Learning</strong><br>
Investigation of interactive digital environments for
learning, engagement, scientific creativity, and the
assessment of complex competencies.
</p>

<p>
<strong>Creativity</strong><br>
Psychological, psychometric, and computational approaches
to understanding, developing, and assessing creative
thinking and performance.
</p>

<a href="{{ '/projects/' | relative_url }}">
Explore research projects
</a>

</div>

</details>

<details class="aim-research-details">

<summary>Research Methodologies</summary>

<div class="aim-research-content">

<ul>

<li>
<strong>Artificial Intelligence:</strong>
Machine learning, deep learning, and computational modeling.
</li>

<li>
<strong>Psychometrics:</strong>
Statistical and network models of psychological and
educational constructs.
</li>

<li>
<strong>Educational Measurement:</strong>
Assessment design, validation, and measurement precision.
</li>

<li>
<strong>Learning Analytics:</strong>
Data-driven analysis of learner behavior and performance.
</li>

<li>
<strong>Test Bias and Fairness:</strong>
Equity, validity, and fairness in assessment.
</li>

<li>
<strong>Item Response Theory:</strong>
Statistical modeling of assessment responses and latent abilities.
</li>

</ul>

</div>

</details>

</div>

## Publications

Scholarly publications and research contributions by AIM Lab members.

{% assign publication_count = site.data.citations | size %}

<p class="aim-publication-count">
  {{ publication_count }} Scholarly Publications
</p>

{% include search-box.html %}

{% include search-info.html %}

{% include list.html
  data="citations"
  component="citation"
  style="rich"
%}
