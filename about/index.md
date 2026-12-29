---
title: About
layout: default
nav:
  order: 2
  tooltip: Our mission, vision, and objectives
permalink: /about/
---

<style>
.aim-about-hero {
  max-width: 950px;
  margin: 20px auto 50px;
  text-align: center;
}

.aim-about-eyebrow {
  color: #0891b2;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-bottom: 18px;
}

.aim-about-subtitle {
  font-size: 25px;
  font-weight: 400;
  color: #245b85;
  line-height: 1.6;
  margin: 20px auto;
}

.aim-about-intro {
  max-width: 850px;
  margin: 25px auto;
  font-size: 16px;
  line-height: 1.95;
  color: #475569;
}

.aim-about-mission-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 30px;
  max-width: 1050px;
  margin: 40px auto;
}

.aim-about-mission-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-top: 3px solid #245b85;
  border-radius: 8px;
  padding: 40px 30px;
  text-align: left;
  box-shadow: 0 4px 15px rgba(0,0,0,0.04);
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-about-mission-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
}

.aim-about-mission-card i {
  font-size: 36px;
  color: #245b85;
  margin-bottom: 15px;
}

.aim-about-mission-card h2 {
  color: #172b45;
  font-size: 25px;
  text-align: left;
  margin: 12px 0 18px;
}

.aim-about-mission-card p {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-about-section-intro {
  max-width: 850px;
  margin: 20px auto 35px;
  text-align: center;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-philosophy-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 45px;
  max-width: 1050px;
  margin: 40px auto;
}

.aim-philosophy-diagram {
  width: 100%;
  max-width: 460px;
  margin: auto;
}

.aim-philosophy-content {
  text-align: left;
}

.aim-philosophy-content p {
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-objectives {
  max-width: 950px;
  margin: 35px auto;
}

.aim-objective {
  display: flex;
  align-items: flex-start;
  gap: 22px;
  padding: 25px 10px;
  border-bottom: 1px solid #e5e7eb;
}

.aim-objective-number {
  flex-shrink: 0;
  color: #0891b2;
  font-size: 26px;
  font-weight: 600;
  min-width: 45px;
}

.aim-objective-content h3 {
  color: #172b45;
  font-size: 19px;
  text-align: left;
  margin: 0 0 10px;
}

.aim-objective-content p {
  color: #475569;
  font-size: 14px;
  line-height: 1.8;
  margin: 0;
  text-align: left;
}

.aim-values-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  max-width: 1050px;
  margin: 35px auto 50px;
}

.aim-value-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 32px 20px;
  text-align: center;
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-value-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.07);
}

.aim-value-card i {
  color: #245b85;
  font-size: 32px;
  margin-bottom: 15px;
}

.aim-value-card h3 {
  color: #172b45;
  font-size: 18px;
  margin: 12px 0;
}

.aim-value-card p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.8;
  margin: 0;
}

.aim-about-collaboration {
  max-width: 950px;
  margin: 40px auto;
  padding: 45px 25px;
  background: #f3f7fa;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-align: center;
}

.aim-about-collaboration h2 {
  color: #172b45;
  font-size: 27px;
  margin-bottom: 20px;
}

.aim-about-collaboration p {
  max-width: 750px;
  margin: 20px auto;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-about-buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 28px;
}

.aim-about-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 12px 22px;
  border-radius: 5px;
  background: #245b85;
  color: #ffffff !important;
  text-decoration: none;
  font-size: 14px;
  transition: background 0.2s ease;
}

.aim-about-button:hover {
  background: #172b45;
}

.aim-about-button-secondary {
  background: transparent;
  border: 1px solid #245b85;
  color: #245b85 !important;
}

.aim-about-button-secondary:hover {
  background: #e5edf4;
}

@media (max-width: 800px) {

  .aim-about-mission-grid,
  .aim-philosophy-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .aim-values-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .aim-about-subtitle {
    font-size: 21px;
  }
}

@media (max-width: 500px) {

  .aim-values-grid {
    grid-template-columns: 1fr;
  }

  .aim-about-mission-card {
    padding: 28px 22px;
  }

  .aim-objective {
    gap: 12px;
  }

  .aim-objective-number {
    font-size: 22px;
    min-width: 32px;
  }

  .aim-about-eyebrow {
    letter-spacing: 1.5px;
  }
}
</style>

<div class="aim-about-hero">

<p class="aim-about-eyebrow">
AI and Measurement Lab · Clemson University
</p>

<h1>About AIM Lab</h1>

<p class="aim-about-subtitle">
Advancing the science of intelligence,
measurement, and human learning.
</p>

<p class="aim-about-intro">
The AI and Measurement (AIM) Lab at Clemson University
is an interdisciplinary research group dedicated to
investigating the intersection of artificial intelligence,
educational measurement, creativity, and human learning.
</p>

<p class="aim-about-intro">
Under the leadership of Dr. Meihua Qian, our research
brings together perspectives from learning sciences,
educational psychology, psychometrics, computer science,
and artificial intelligence to address fundamental
questions about how people learn, how learning can be
measured, and how intelligent technologies can support
human development.
</p>

</div>

{% include section.html %}

<div class="aim-about-mission-grid">

<div class="aim-about-mission-card">

<i class="fa-solid fa-bullseye"></i>

<h2>Our Mission</h2>

<p>
Our mission is to advance scientific understanding
of intelligence, creativity, and human learning
through rigorous interdisciplinary research.
</p>

<p>
By integrating artificial intelligence, computational
modeling, psychometric methods, and educational
research, we seek to develop innovative approaches
to measurement, assessment, and learning that
contribute to both scientific knowledge and
meaningful real-world applications.
</p>

</div>

<div class="aim-about-mission-card">

<i class="fa-solid fa-binoculars"></i>

<h2>Our Vision</h2>

<p>
Our vision is to contribute to a future in which
artificial intelligence and measurement science
work together to deepen our understanding of
human potential.
</p>

<p>
We aspire to advance intelligent, equitable,
and evidence-based approaches to learning and
assessment while fostering interdisciplinary
collaboration, scientific discovery, and
responsible technological innovation.
</p>

</div>

</div>

{% include section.html %}

## Our Research Philosophy

<p class="aim-about-section-intro">
We approach intelligence, measurement, and learning
as interconnected scientific domains rather than
isolated areas of investigation.
</p>

<div class="aim-philosophy-grid">

<div class="aim-philosophy-diagram">

<svg
  viewBox="0 0 460 350"
  xmlns="http://www.w3.org/2000/svg"
  role="img"
  aria-label="Intersection of artificial intelligence, measurement science, and human learning"
>

<circle
  cx="230" cy="115" r="105"
  fill="#245b85"
  fill-opacity="0.13"
  stroke="#245b85"
  stroke-width="1.5"
/>

<circle
  cx="150" cy="225" r="105"
  fill="#0891b2"
  fill-opacity="0.13"
  stroke="#0891b2"
  stroke-width="1.5"
/>

<circle
  cx="310" cy="225" r="105"
  fill="#64748b"
  fill-opacity="0.13"
  stroke="#64748b"
  stroke-width="1.5"
/>

<g
  font-family="Arial, sans-serif"
  text-anchor="middle"
  fill="#172b45"
  font-size="16"
  font-weight="500"
>

<text x="230" y="65">Artificial</text>
<text x="230" y="85">Intelligence</text>

<text x="115" y="235">Measurement</text>
<text x="115" y="255">Science</text>

<text x="345" y="235">Human</text>
<text x="345" y="255">Learning</text>

</g>

<g
  font-family="Arial, sans-serif"
  text-anchor="middle"
  fill="#245b85"
  font-weight="bold"
>

<text x="230" y="174" font-size="25">AIM</text>
<text x="230" y="193" font-size="13">LAB</text>

</g>

</svg>

</div>

<div class="aim-philosophy-content">

<p>
We believe that meaningful scientific advances emerge
when theoretical understanding, methodological rigor,
and computational innovation inform one another.
</p>

<p>
Artificial intelligence provides powerful tools for
identifying patterns, modeling complex processes,
and developing adaptive systems. Measurement science
provides frameworks for evaluating the validity,
reliability, and fairness of scientific inferences.
Learning sciences provide theoretical foundations
for understanding human cognition, behavior,
and development.
</p>

<p>
By bringing these perspectives together, we seek
to develop research that is theoretically grounded,
methodologically sound, computationally innovative,
and responsive to human needs.
</p>

</div>

</div>

{% include section.html %}

## Our Research Objectives

<div class="aim-objectives">

<div class="aim-objective">

<div class="aim-objective-number">01</div>

<div class="aim-objective-content">

<h3>Advance Artificial Intelligence Research</h3>

<p>
Investigate computational and machine learning
approaches to understanding complex patterns,
learning processes, and intelligent behavior
across educational and interdisciplinary contexts.
</p>

</div>
</div>

<div class="aim-objective">

<div class="aim-objective-number">02</div>

<div class="aim-objective-content">

<h3>Innovate Educational Measurement</h3>

<p>
Develop and evaluate innovative assessment methods,
psychometric models, and computational approaches
for measuring knowledge, skills, creativity,
and learning outcomes.
</p>

</div>
</div>

<div class="aim-objective">

<div class="aim-objective-number">03</div>

<div class="aim-objective-content">

<h3>Understand Creativity and Human Potential</h3>

<p>
Investigate the nature, development, and assessment
of creativity through psychological, educational,
and computational perspectives.
</p>

</div>
</div>

<div class="aim-objective">

<div class="aim-objective-number">04</div>

<div class="aim-objective-content">

<h3>Advance Game-Based Learning and Assessment</h3>

<p>
Explore how games and interactive digital
environments can support learning, engagement,
creative thinking, and the assessment of
complex competencies.
</p>

</div>
</div>

<div class="aim-objective">

<div class="aim-objective-number">05</div>

<div class="aim-objective-content">

<h3>Promote Responsible and Equitable Innovation</h3>

<p>
Investigate fairness, validity, interpretability,
and responsible applications of artificial
intelligence and measurement technologies.
</p>

</div>
</div>

<div class="aim-objective">

<div class="aim-objective-number">06</div>

<div class="aim-objective-content">

<h3>Foster Interdisciplinary Scientific Collaboration</h3>

<p>
Build connections across academic disciplines
and research communities to address complex
scientific challenges and translate research
findings into meaningful applications.
</p>

</div>
</div>

</div>

{% include section.html %}

## Our Core Values

<p class="aim-about-section-intro">
The following principles guide our approach to
scientific inquiry, collaboration, and innovation.
</p>

<div class="aim-values-grid">

<div class="aim-value-card">

<i class="fa-solid fa-microscope"></i>

<h3>Scientific Rigor</h3>

<p>
Commitment to systematic inquiry, methodological
quality, evidence-based reasoning, and
reproducible research.
</p>

</div>

<div class="aim-value-card">

<i class="fa-solid fa-lightbulb"></i>

<h3>Innovation</h3>

<p>
Exploring new ideas, computational methods,
and interdisciplinary approaches to
complex scientific problems.
</p>

</div>

<div class="aim-value-card">

<i class="fa-solid fa-scale-balanced"></i>

<h3>Fairness and Equity</h3>

<p>
Promoting responsible, inclusive, and equitable
approaches to artificial intelligence,
learning, and assessment.
</p>

</div>

<div class="aim-value-card">

<i class="fa-solid fa-users"></i>

<h3>Collaboration</h3>

<p>
Encouraging the exchange of knowledge and
perspectives across disciplines, institutions,
and research communities.
</p>

</div>

<div class="aim-value-card">

<i class="fa-solid fa-shield-halved"></i>

<h3>Research Integrity</h3>

<p>
Upholding ethical research practices,
transparency, intellectual honesty,
and scientific responsibility.
</p>

</div>

<div class="aim-value-card">

<i class="fa-solid fa-globe"></i>

<h3>Meaningful Impact</h3>

<p>
Connecting scientific discovery with
practical challenges in education,
technology, and human development.
</p>

</div>

</div>

{% include section.html %}

<div class="aim-about-collaboration">

<h2>Building the Future of Learning Together</h2>

<p>
The AIM Lab brings together researchers with
diverse expertise and a shared interest in
advancing scientific understanding of
intelligence, measurement, creativity,
and human learning.
</p>

<p>
We welcome opportunities to connect with
students, researchers, educators, and
institutions interested in interdisciplinary
research and responsible innovation.
</p>

<div class="aim-about-buttons">

<a
  class="aim-about-button"
  href="{{ 'team/' | relative_url }}"
>
  <i class="fa-solid fa-users"></i>
  Meet Our Team
</a>

<a
  class="aim-about-button aim-about-button-secondary"
  href="{{ 'research/' | relative_url }}"
>
  <i class="fa-solid fa-microscope"></i>
  Explore Our Research
</a>

<a
  class="aim-about-button aim-about-button-secondary"
  href="{{ 'contact/' | relative_url }}"
>
  <i class="fa-solid fa-envelope"></i>
  Contact Us
</a>

</div>

</div>
