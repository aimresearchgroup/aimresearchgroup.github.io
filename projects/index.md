---
title: Projects
layout: default
permalink: /projects/
nav:
  order: 3
  tooltip: Research projects and scientific innovation
---

<style>
.aim-projects-hero {
  max-width: 950px;
  margin: 20px auto 50px;
  text-align: center;
}

.aim-projects-eyebrow {
  color: #0891b2;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-bottom: 18px;
}

.aim-projects-subtitle {
  color: #245b85;
  font-size: 24px;
  line-height: 1.6;
  margin: 20px auto;
}

.aim-projects-intro {
  max-width: 850px;
  margin: 25px auto;
  color: #475569;
  font-size: 16px;
  line-height: 1.95;
}

.aim-projects-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 30px;
  max-width: 1100px;
  margin: 40px auto 60px;
}

.aim-project-card {
  display: flex;
  flex-direction: column;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 18px rgba(0,0,0,0.05);
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px rgba(0,0,0,0.10);
}

.aim-project-visual {
  position: relative;
  width: 100%;
  height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: #eef4f8;
}

.aim-project-visual img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  margin: 0;
  transition: transform 0.5s ease;
}

.aim-project-card:hover .aim-project-visual img {
  transform: scale(1.04);
}

.aim-project-visual i {
  color: #245b85;
  font-size: 75px;
}

.aim-project-number {
  position: absolute;
  top: 16px;
  left: 16px;
  background: rgba(23,43,69,0.90);
  color: #ffffff;
  padding: 7px 12px;
  border-radius: 4px;
  font-size: 11px;
  letter-spacing: 2px;
}

.aim-project-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding: 28px;
  text-align: left;
}

.aim-project-category {
  color: #0891b2;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

.aim-project-body h3 {
  color: #172b45;
  font-size: 23px;
  font-weight: 600;
  line-height: 1.4;
  text-align: left;
  margin: 12px 0 18px;
}

.aim-project-body p {
  color: #475569;
  font-size: 14px;
  line-height: 1.9;
  margin: 0 0 18px;
}

.aim-project-focus {
  margin: 5px 0 20px;
  padding: 15px;
  border-left: 3px solid #0891b2;
  background: #f5f8fb;
}

.aim-project-focus strong {
  color: #172b45;
  font-size: 13px;
}

.aim-project-focus p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.7;
  margin: 7px 0 0;
}

.aim-project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin: 5px 0 25px;
}

.aim-project-tag {
  background: #eef4f8;
  color: #245b85;
  padding: 6px 10px;
  border-radius: 4px;
  font-size: 11px;
}

.aim-project-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  align-self: flex-start;
  margin-top: auto;
  color: #1677a8;
  font-size: 13px;
  font-weight: 500;
  text-decoration: none;
}

.aim-project-link:hover {
  color: #0891b2;
  text-decoration: underline;
}

.aim-projects-section-intro {
  max-width: 850px;
  margin: 20px auto 35px;
  text-align: center;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-project-process {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 20px;
  max-width: 1050px;
  margin: 40px auto 55px;
}

.aim-process-card {
  padding: 25px 15px;
  text-align: center;
}

.aim-process-icon {
  width: 70px;
  height: 70px;
  margin: 0 auto 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #eef4f8;
  color: #245b85;
  border-radius: 50%;
  font-size: 27px;
}

.aim-process-card h3 {
  color: #172b45;
  font-size: 17px;
  margin: 12px 0;
}

.aim-process-card p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.8;
}

.aim-project-collaboration {
  max-width: 950px;
  margin: 40px auto;
  padding: 45px 25px;
  background: #f3f7fa;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-align: center;
}

.aim-project-collaboration h2 {
  color: #172b45;
  font-size: 27px;
}

.aim-project-collaboration p {
  max-width: 750px;
  margin: 20px auto;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-project-buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 25px;
}

.aim-project-button {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: #245b85;
  color: #ffffff !important;
  padding: 12px 22px;
  border-radius: 5px;
  font-size: 14px;
  text-decoration: none;
  transition: background 0.2s ease;
}

.aim-project-button:hover {
  background: #172b45;
}

.aim-project-button-secondary {
  background: transparent;
  border: 1px solid #245b85;
  color: #245b85 !important;
}

.aim-project-button-secondary:hover {
  background: #e5edf4;
}

@media (max-width: 800px) {

  .aim-projects-grid {
    grid-template-columns: 1fr;
    max-width: 600px;
  }

  .aim-project-process {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .aim-projects-subtitle {
    font-size: 21px;
  }
}

@media (max-width: 500px) {

  .aim-project-body {
    padding: 22px;
  }

  .aim-project-body h3 {
    font-size: 20px;
  }

  .aim-project-visual {
    height: 190px;
  }

  .aim-project-process {
    grid-template-columns: 1fr;
  }

  .aim-projects-eyebrow {
    letter-spacing: 1.5px;
  }
}
</style>

<div class="aim-projects-hero">

<p class="aim-projects-eyebrow">
Research · Discovery · Innovation
</p>

<h1>Research Projects</h1>

<p class="aim-projects-subtitle">
Transforming scientific inquiry into meaningful innovation.
</p>

<p class="aim-projects-intro">
The AI and Measurement (AIM) Lab investigates
interdisciplinary research problems at the intersection
of artificial intelligence, measurement science,
creativity, and human learning.
</p>

<p class="aim-projects-intro">
Our research integrates theoretical inquiry,
computational modeling, empirical investigation,
and methodological innovation to develop new
approaches to understanding complex scientific
and educational challenges.
</p>

</div>

{% include section.html %}

## Research Initiatives

<p class="aim-projects-section-intro">
Explore selected research directions and scientific
investigations represented in the scholarly work
of AIM Lab members.
</p>

<div class="aim-projects-grid">

<div class="aim-project-card">

<div class="aim-project-visual">

<img
  src="{{ 'images/creativity.jpg' | relative_url }}"
  alt="Artificial intelligence and creativity assessment"
  loading="lazy"
>

<span class="aim-project-number">01</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Artificial Intelligence and Creativity
</span>

<h3>AI and Creativity Assessment</h3>

<p>
This research investigates how artificial intelligence
and multimodal computational models can support
the assessment of creativity across artistic and
educational contexts.
</p>

<p>
The research explores computer vision, deep learning,
and vision-language models as tools for understanding
creative characteristics, evaluating artistic
performance, and advancing computational approaches
to creativity measurement.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Multimodal representation learning, artistic creativity,
computational scoring, and automated assessment.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Multimodal AI</span>
  <span class="aim-project-tag">Computer Vision</span>
  <span class="aim-project-tag">Creativity</span>
  <span class="aim-project-tag">Deep Learning</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=creativity"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

<div class="aim-project-card">

<div class="aim-project-visual">

<img
  src="{{ 'images/game-based-learning.jpg' | relative_url }}"
  alt="Scientific creativity in digital game environments"
  loading="lazy"
>

<span class="aim-project-number">02</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Game-Based Learning
</span>

<h3>Scientific Creativity in Digital Games</h3>

<p>
This research examines how digital game environments
can support the development and assessment of
scientific creativity, problem-solving, and
higher-order thinking.
</p>

<p>
By integrating learning theories, creativity research,
and game design principles, this work investigates
how interactive environments can create meaningful
opportunities for scientific exploration and
creative performance.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Scientific creativity frameworks, game design,
game-based assessment, and learner engagement.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Scientific Creativity</span>
  <span class="aim-project-tag">Game Design</span>
  <span class="aim-project-tag">STEM Education</span>
  <span class="aim-project-tag">Digital Learning</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=game-based"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

<div class="aim-project-card">

<div class="aim-project-visual">

<i class="fa-solid fa-brain"></i>

<span class="aim-project-number">03</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Educational Artificial Intelligence
</span>

<h3>Intelligent and Adaptive Learning Systems</h3>

<p>
This research investigates how artificial intelligence
can support personalized learning, adaptive feedback,
and theoretically grounded instructional scaffolding.
</p>

<p>
Research directions include AI as a More Knowledgeable
Other, learner responsiveness, multilingual learning,
and the development of adaptive educational systems
that respond to individual learning needs.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Adaptive scaffolding, intelligent tutoring,
human-AI interaction, learning analytics,
and fairness-aware educational AI.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Adaptive Learning</span>
  <span class="aim-project-tag">AI Tutoring</span>
  <span class="aim-project-tag">MKO 2.0</span>
  <span class="aim-project-tag">Learning Analytics</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=adaptive"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

<div class="aim-project-card">

<div class="aim-project-visual">

<i class="fa-solid fa-chart-line"></i>

<span class="aim-project-number">04</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Measurement Science
</span>

<h3>Psychometric Modeling and Assessment</h3>

<p>
This research advances quantitative and computational
methodologies for measuring psychological and
educational constructs.
</p>

<p>
Research directions include psychometric network
analysis, dimensionality assessment, item response
theory, differential item functioning, and the
evaluation of measurement validity and fairness.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Psychometric network models, latent constructs,
assessment validity, test bias, and measurement
precision.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Psychometrics</span>
  <span class="aim-project-tag">Network Analysis</span>
  <span class="aim-project-tag">Item Response Theory</span>
  <span class="aim-project-tag">Fairness</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=psychometrics"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

<div class="aim-project-card">

<div class="aim-project-visual">

<img
  src="{{ 'images/machine-learning.jpg' | relative_url }}"
  alt="Computational intelligence and machine learning research"
  loading="lazy"
>

<span class="aim-project-number">05</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Computational Intelligence
</span>

<h3>Computational Intelligence and Neuroscience</h3>

<p>
This research investigates computational approaches
to understanding learning, adaptation, cognition,
and complex human behavior.
</p>

<p>
By integrating machine learning, representation
learning, computational neuroscience, and explainable
artificial intelligence, this work explores patterns
within complex behavioral and neurological data.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Learning dynamics, multimodal representation learning,
computational neuroscience, and interpretable
predictive modeling.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Computational Neuroscience</span>
  <span class="aim-project-tag">Representation Learning</span>
  <span class="aim-project-tag">Explainable AI</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=neuroscience"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

<div class="aim-project-card">

<div class="aim-project-visual">

<i class="fa-solid fa-heart-pulse"></i>

<span class="aim-project-number">06</span>

</div>

<div class="aim-project-body">

<span class="aim-project-category">
Interdisciplinary Artificial Intelligence
</span>

<h3>AI for Healthcare and Learning Health Systems</h3>

<p>
This research explores interdisciplinary applications
of artificial intelligence and machine learning
to complex healthcare challenges.
</p>

<p>
Research contributions include disease prediction,
clinical decision-support research, healthcare
organizational networks, and computational
frameworks for understanding and improving
healthcare system performance.
</p>

<div class="aim-project-focus">

<strong>Research Focus</strong>

<p>
Healthcare analytics, predictive modeling,
organizational representation learning,
and learning health systems.
</p>

</div>

<div class="aim-project-tags">
  <span class="aim-project-tag">Healthcare AI</span>
  <span class="aim-project-tag">Predictive Modeling</span>
  <span class="aim-project-tag">Clinical Analytics</span>
  <span class="aim-project-tag">Explainable AI</span>
</div>

<a
  class="aim-project-link"
  href="{{ 'research/' | relative_url }}?search=healthcare"
>
  Related Publications
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>
</div>

</div>

{% include section.html %}

## From Scientific Inquiry to Innovation

<p class="aim-projects-section-intro">
Our interdisciplinary approach connects scientific
questions with theoretical foundations, methodological
innovation, empirical evaluation, and research
dissemination.
</p>

<div class="aim-project-process">

<div class="aim-process-card">

<div class="aim-process-icon">
  <i class="fa-solid fa-lightbulb"></i>
</div>

<h3>Scientific Inquiry</h3>

<p>
Identify meaningful research questions grounded
in theory and scientific evidence.
</p>

</div>

<div class="aim-process-card">

<div class="aim-process-icon">
  <i class="fa-solid fa-diagram-project"></i>
</div>

<h3>Methodological Design</h3>

<p>
Develop computational, quantitative, and
interdisciplinary research frameworks.
</p>

</div>

<div class="aim-process-card">

<div class="aim-process-icon">
  <i class="fa-solid fa-chart-simple"></i>
</div>

<h3>Empirical Evaluation</h3>

<p>
Investigate research questions through systematic
analysis, experimentation, and validation.
</p>

</div>

<div class="aim-process-card">

<div class="aim-process-icon">
  <i class="fa-solid fa-book-open"></i>
</div>

<h3>Scientific Dissemination</h3>

<p>
Communicate findings through scholarly publications,
research resources, and academic collaboration.
</p>

</div>

</div>

{% include section.html %}

<div class="aim-project-collaboration">

<h2>Collaborate on Research and Innovation</h2>

<p>
We welcome opportunities to collaborate with
researchers, students, educators, and institutions
interested in artificial intelligence, measurement
science, creativity, and human learning.
</p>

<p>
Through interdisciplinary collaboration, we seek
to advance scientific understanding and explore
innovative solutions to complex research challenges.
</p>

<div class="aim-project-buttons">

<a
  class="aim-project-button"
  href="{{ 'contact/' | relative_url }}"
>
  <i class="fa-solid fa-handshake"></i>
  Collaborate With Us
</a>

<a
  class="aim-project-button aim-project-button-secondary"
  href="{{ 'research/' | relative_url }}"
>
  <i class="fa-solid fa-book-open"></i>
  Explore Publications
</a>

<a
  class="aim-project-button aim-project-button-secondary"
  href="{{ 'team/' | relative_url }}"
>
  <i class="fa-solid fa-users"></i>
  Meet Our Researchers
</a>

</div>

</div>
