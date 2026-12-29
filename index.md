---
title: Home
layout: default
permalink: /
---

<h1>AI and Measurement Lab</h1>

<p>
  <strong>Advancing Intelligence. Amplifying Learning.</strong>
</p>

<p>
  The AI and Measurement (AIM) Lab at Clemson University
  investigates the intersection of artificial intelligence,
  measurement science, and human learning. Our research
  integrates machine learning, game-based learning, and
  creativity to understand how people learn, think, and create.
</p>

<p>
  Our mission is to develop innovative computational methods,
  measurement approaches, and learning environments that
  encourage and amplify human learning.
</p>

{% include section.html %}

<style>
  .aim-research-heading {
    text-align: center;
    font-size: 30px;
    font-weight: 600;
    margin: 10px 0 15px;
  }

  .aim-research-intro {
    text-align: center;
    max-width: 800px;
    margin: 0 auto 40px;
    line-height: 1.8;
    font-size: 16px;
  }

  .aim-research-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
    max-width: 1200px;
    margin: 0 auto 40px;
  }

  .aim-research-card {
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
    transition: transform 0.3s ease,
                box-shadow 0.3s ease;
  }

  .aim-research-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
  }

  .aim-research-card img {
    display: block;
    width: 100%;
    height: 210px;
    object-fit: cover;
    margin: 0;
  }

  .aim-research-content {
    padding: 24px 20px;
    text-align: center;
  }

  .aim-research-content h3 {
    font-size: 21px;
    font-weight: 600;
    color: #172b45;
    margin: 0 0 15px;
  }

  .aim-research-content p {
    font-size: 14px;
    line-height: 1.8;
    color: #454b54;
    text-align: left;
    margin: 0;
  }

  @media (max-width: 850px) {
    .aim-research-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 600px) {
    .aim-research-grid {
      grid-template-columns: 1fr;
    }

    .aim-research-card img {
      height: 230px;
    }
  }
</style>

<h2 class="aim-research-heading">
  Our Core Research Areas
</h2>

<p class="aim-research-intro">
  Three interconnected research areas.
  One shared purpose: amplifying human learning.
</p>

<div class="aim-research-grid">

  <div class="aim-research-card">

    <img
      src="{{ '/images/machine-learning.jpg' | relative_url }}"
      alt="Machine Learning Research"
    >

    <div class="aim-research-content">

      <h3>Machine Learning</h3>

      <p>
        We develop and apply machine learning,
        artificial intelligence, and computational
        measurement methods to understand learning
        processes, uncover patterns in human behavior,
        and advance intelligent and adaptive
        learning systems.
      </p>

    </div>

  </div>

  <div class="aim-research-card">

    <img
      src="{{ '/images/game-based-learning.jpg' | relative_url }}"
      alt="Game-Based Learning Research"
    >

    <div class="aim-research-content">

      <h3>Game-Based Learning</h3>

      <p>
        We investigate how games and interactive
        environments can enhance learning,
        foster engagement, and provide innovative
        opportunities to assess knowledge, skills,
        and complex cognitive processes.
      </p>

    </div>

  </div>

  <div class="aim-research-card">

    <img
      src="{{ '/images/creativity.jpg' | relative_url }}"
      alt="Creativity Research"
    >

    <div class="aim-research-content">

      <h3>Creativity</h3>

      <p>
        We investigate how creativity emerges,
        develops, and can be measured, while
        exploring how artificial intelligence
        and innovative learning environments
        can foster creative thinking,
        problem-solving, and human potential.
      </p>

    </div>

  </div>

</div>

{% include section.html %}

<h2>Collaborate With Us</h2>

<p>
  We welcome opportunities to collaborate with researchers,
  students, academic institutions, and industry partners
  who share our interest in artificial intelligence,
  measurement science, creativity, and human learning.
</p>

{%
  include button.html
  link="contact"
  text="Get in touch"
  icon="fa-solid fa-envelope"
  style="bare"
%}
