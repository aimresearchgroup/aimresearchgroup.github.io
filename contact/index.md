---
title: Contact
layout: default
permalink: /contact/
description: Contact the AI and Measurement Lab at Clemson University for research collaboration and academic inquiries.
nav:
  order: 6
  tooltip: Contact and research collaboration
---

<style>

.aim-contact {
  --contact-heading: #172b45;
  --contact-text: #334155;
  --contact-link: #236b8e;
  --contact-border: #e2e8f0;

  max-width: 1100px;
  margin: 0 auto;
  font-family: inherit;
  font-size: 16px;
  line-height: 1.65;
  color: var(--contact-text);
  text-align: left;
}

.aim-contact *,
.aim-contact *::before,
.aim-contact *::after {
  box-sizing: border-box;
}

.aim-contact h1,
.aim-contact h2,
.aim-contact h3 {
  font-family: inherit;
  color: var(--contact-heading);
  text-align: left;
  letter-spacing: -0.02em;
  line-height: 1.3;
  font-weight: 600;
}

.aim-contact h1 {
  font-size: clamp(28px, 4vw, 36px);
  margin: 0 0 12px;
}

.aim-contact h2 {
  font-size: 24px;
  margin: 0 0 16px;
}

.aim-contact h3 {
  font-size: 18px;
  margin: 0 0 8px;
}

.aim-contact p {
  font-size: 15px;
  line-height: 1.7;
  margin: 0 0 12px;
  text-align: left;
  color: var(--contact-text);
}

.aim-contact a {
  color: var(--contact-link);
  text-decoration: none;
  overflow-wrap: anywhere;
}

.aim-contact a:hover {
  text-decoration: underline;
}

.aim-contact a:focus-visible {
  outline: 2px solid var(--contact-link);
  outline-offset: 4px;
}

.aim-contact-heading {
  margin: 0 0 24px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--contact-border);
}

.aim-contact-heading p {
  max-width: 800px;
  margin: 0;
}

.aim-contact-grid {
  display: grid;
  grid-template-columns:
    minmax(0, 1fr)
    minmax(0, 1.15fr);
  gap: 36px;
  align-items: start;
  margin: 0;
}

.aim-contact-information,
.aim-contact-visual {
  min-width: 0;
}

.aim-contact-information h2 {
  margin-bottom: 12px;
}

.aim-contact-name {
  font-size: 19px !important;
  font-weight: 600;
  color: var(--contact-heading) !important;
  margin-bottom: 4px !important;
}

.aim-contact-position {
  font-size: 14px !important;
  color: #475569 !important;
}

.aim-contact-links {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px 16px;
  margin: 12px 0 0;
  font-size: 14px;
}

.aim-contact-location {
  border-top: 1px solid var(--contact-border);
  margin-top: 24px;
  padding-top: 20px;
}

.aim-contact-location address {
  font-style: normal;
  font-size: 15px;
  line-height: 1.75;
  margin-bottom: 12px;
}

.aim-contact-visual figure {
  display: block;
  width: 100%;
  margin: 0;
  padding: 0;
}

.aim-contact-visual img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  max-height: 440px;
  object-fit: contain;
  border-radius: 4px;
  margin: 0;
}

.aim-contact-visual figcaption {
  color: #64748b;
  font-size: 12px;
  line-height: 1.5;
  margin: 8px 0 0;
  text-align: left;
}

.aim-contact-block {
  border-top: 1px solid var(--contact-border);
  margin-top: 28px;
  padding-top: 24px;
}

.aim-contact-inquiries {
  display: grid;
  grid-template-columns:
    repeat(2, minmax(0, 1fr));
  column-gap: 32px;
  row-gap: 22px;
  margin-top: 18px;
}

.aim-contact-inquiry {
  min-width: 0;
}

.aim-contact-inquiry p {
  margin: 0 0 8px;
}

.aim-contact-inquiry a {
  font-size: 14px;
  font-weight: 500;
}

.aim-contact-resources {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px 24px;
  font-size: 14px;
}

@media (max-width: 760px) {

  .aim-contact-grid {
    grid-template-columns: minmax(0, 1fr);
    gap: 24px;
  }

  .aim-contact-inquiries {
    grid-template-columns: minmax(0, 1fr);
    row-gap: 20px;
  }

  .aim-contact h2 {
    font-size: 22px;
  }

  .aim-contact-block {
    margin-top: 24px;
    padding-top: 20px;
  }

  .aim-contact-visual img {
    max-height: none;
  }
}

@media (max-width: 480px) {

  .aim-contact h1 {
    font-size: 28px;
  }

  .aim-contact-heading {
    margin-bottom: 20px;
    padding-bottom: 16px;
  }

  .aim-contact p {
    font-size: 15px;
  }

  .aim-contact-resources {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }
}

</style>

<div class="aim-contact">

  <div class="aim-contact-heading">

    <h1>Contact</h1>

    <p>
      Connect with the AI and Measurement (AIM) Lab
      at Clemson University for research collaboration,
      academic inquiries, and interdisciplinary partnerships.
    </p>

  </div>

  <div class="aim-contact-grid">

    <div class="aim-contact-information">

      <h2>Lab Director</h2>

      <p class="aim-contact-name">
        Meihua Qian, Ph.D.
      </p>

      <p class="aim-contact-position">
        Associate Professor of Educational Psychology
        and Inquiry Methodology
      </p>

      <p>
        <strong>Email:</strong>
        <a href="mailto:mqian@clemson.edu">
          mqian@clemson.edu
        </a>
      </p>

      <div class="aim-contact-links">

        <a href="{{ 'members/meihua-qian.html' | relative_url }}">
          Lab Profile
        </a>

        <a
          href="https://scholar.google.com/citations?user=R1cipOgAAAAJ&amp;hl=en"
          target="_blank"
          rel="noopener noreferrer"
        >
          Google Scholar
        </a>

      </div>

      <div class="aim-contact-location">

        <h2>Location</h2>

        <address>
          AI and Measurement Lab<br>
          College of Education<br>
          Clemson University<br>
          Clemson, SC 29634<br>
          United States
        </address>

        <a
          href="https://www.google.com/maps/search/?api=1&amp;query=Clemson+University+South+Carolina"
          target="_blank"
          rel="noopener noreferrer"
        >
          View campus directions &rarr;
        </a>

      </div>

    </div>

    <div class="aim-contact-visual">

      <figure>

        <img
          src="{{ 'images/coe.jpeg' | relative_url }}"
          alt="Clemson University College of Education"
          loading="lazy"
          decoding="async"
        >

        <figcaption>
          Clemson University · College of Education
        </figcaption>

      </figure>

    </div>

  </div>

  <div class="aim-contact-block">

    <h2>Research and Academic Inquiries</h2>

    <div class="aim-contact-inquiries">

      <div class="aim-contact-inquiry">

        <h3>Research Collaboration</h3>

        <p>
          We welcome interdisciplinary research
          collaborations in artificial intelligence,
          measurement science, creativity, and human learning.
        </p>

        <a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20Research%20Collaboration">
          Discuss collaboration &rarr;
        </a>

      </div>

      <div class="aim-contact-inquiry">

        <h3>Prospective Students</h3>

        <p>
          Prospective graduate students are encouraged
          to explore our research and contact the lab
          director regarding research interests and
          potential opportunities.
        </p>

        <a href="{{ 'research/' | relative_url }}">
          Explore our research &rarr;
        </a>

      </div>

      <div class="aim-contact-inquiry">

        <h3>Institutional Partnerships</h3>

        <p>
          We welcome inquiries from universities,
          research institutions, and educational
          organizations interested in scientific
          and methodological collaboration.
        </p>

        <a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20Institutional%20Partnership">
          Discuss partnerships &rarr;
        </a>

      </div>

      <div class="aim-contact-inquiry">

        <h3>General Inquiries</h3>

        <p>
          Contact us for questions concerning
          publications, academic activities,
          research resources, or the AIM Lab website.
        </p>

        <a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20General%20Inquiry">
          Send an inquiry &rarr;
        </a>

      </div>

    </div>

  </div>

  <div class="aim-contact-block">

    <h2>Institutional Resources</h2>

    <div class="aim-contact-resources">

      <a
        href="https://www.clemson.edu/"
        target="_blank"
        rel="noopener noreferrer"
      >
        Clemson University &nearr;
      </a>

      <a
        href="https://www.clemson.edu/education/"
        target="_blank"
        rel="noopener noreferrer"
      >
        College of Education &nearr;
      </a>

      <a
        href="https://github.com/aimresearchgroup"
        target="_blank"
        rel="noopener noreferrer"
      >
        AIM Lab GitHub &nearr;
      </a>

    </div>

  </div>

</div>
