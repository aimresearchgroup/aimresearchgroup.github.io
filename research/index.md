---
title: Research
layout: default
permalink: /research/
description: Research areas, methodologies, and scholarly publications of the AI and Measurement Lab.
nav:
  order: 2
  tooltip: Research areas and publications
---

# Research

Our research integrates computational intelligence, measurement science, and learning sciences to investigate human learning, creativity, cognition, and assessment.

## Core Research Areas

**Machine Learning**

Computational approaches to intelligent assessment, learning analytics, predictive modeling, and understanding complex patterns in educational and interdisciplinary data.

**Game-Based Learning**

Investigation of interactive digital environments for learning, engagement, scientific creativity, and the assessment of complex competencies.

**Creativity**

Psychological, psychometric, and computational approaches to understanding, developing, and assessing creative thinking and performance.

## Research Methodologies

- **Artificial Intelligence:** Machine learning, deep learning, and computational modeling.
- **Psychometrics:** Statistical and network models of psychological and educational constructs.
- **Educational Measurement:** Assessment design, validation, and measurement precision.
- **Learning Analytics:** Data-driven analysis of learner behavior and performance.
- **Test Bias and Fairness:** Equity, validity, and fairness in assessment.
- **Item Response Theory:** Statistical modeling of assessment responses and latent abilities.

[Explore Research Projects]({{ '/projects/' | relative_url }})

{% include section.html %}

## Publications

Scholarly publications and research contributions by AIM Lab members.

{% assign publication_count = site.data.citations | size %}

**{{ publication_count }} Scholarly Publications**

{% include search-box.html %}

{% include search-info.html %}

{% include list.html
  data="citations"
  component="citation"
  style="rich"
%}
