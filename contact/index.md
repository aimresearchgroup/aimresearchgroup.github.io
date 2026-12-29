---
title: Contact
layout: default
permalink: /contact/
nav:
  order: 6
  tooltip: Contact, collaboration, and research opportunities
---

<style>
.aim-contact-hero {
  max-width: 950px;
  margin: 20px auto 50px;
  text-align: center;
}

.aim-contact-eyebrow {
  color: #0891b2;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  margin-bottom: 18px;
}

.aim-contact-subtitle {
  color: #245b85;
  font-size: 24px;
  line-height: 1.6;
  margin: 20px auto;
}

.aim-contact-intro {
  max-width: 850px;
  margin: 25px auto;
  color: #475569;
  font-size: 16px;
  line-height: 1.95;
}

.aim-contact-main {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  max-width: 1050px;
  margin: 40px auto 55px;
}

.aim-contact-panel {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-top: 3px solid #245b85;
  border-radius: 8px;
  padding: 35px 28px;
  text-align: left;
  box-shadow: 0 4px 18px rgba(0,0,0,0.05);
}

.aim-contact-panel h2 {
  color: #172b45;
  font-size: 25px;
  text-align: left;
  margin: 10px 0 22px;
}

.aim-contact-panel h3 {
  color: #172b45;
  font-size: 21px;
  text-align: left;
  margin: 15px 0 8px;
}

.aim-contact-panel p {
  color: #475569;
  font-size: 14px;
  line-height: 1.9;
}

.aim-contact-panel-icon {
  color: #245b85;
  font-size: 35px;
  margin-bottom: 15px;
}

.aim-contact-role {
  color: #0891b2 !important;
  font-size: 13px !important;
  font-weight: 500;
}

.aim-contact-detail {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 18px 0;
  border-bottom: 1px solid #e5e7eb;
}

.aim-contact-detail:last-child {
  border-bottom: none;
}

.aim-contact-detail i {
  color: #245b85;
  font-size: 18px;
  min-width: 22px;
  margin-top: 4px;
}

.aim-contact-detail strong {
  color: #172b45;
  font-size: 14px;
}

.aim-contact-detail p {
  margin: 5px 0 0;
  color: #475569;
  font-size: 14px;
  line-height: 1.8;
}

.aim-contact-detail a {
  color: #1677a8;
  text-decoration: none;
  overflow-wrap: anywhere;
}

.aim-contact-detail a:hover {
  text-decoration: underline;
}

.aim-contact-section-intro {
  max-width: 850px;
  margin: 20px auto 35px;
  color: #475569;
  text-align: center;
  font-size: 15px;
  line-height: 1.9;
}

.aim-inquiry-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 25px;
  max-width: 1050px;
  margin: 35px auto 55px;
}

.aim-inquiry-card {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 30px;
  text-align: left;
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

.aim-inquiry-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.07);
}

.aim-inquiry-card i {
  color: #245b85;
  font-size: 32px;
  margin-bottom: 15px;
}

.aim-inquiry-card h3 {
  color: #172b45;
  font-size: 20px;
  text-align: left;
  margin: 12px 0;
}

.aim-inquiry-card p {
  color: #475569;
  font-size: 14px;
  line-height: 1.9;
  margin-bottom: 20px;
}

.aim-inquiry-card a {
  color: #1677a8;
  font-size: 13px;
  font-weight: 500;
  text-decoration: none;
  margin-top: auto;
}

.aim-inquiry-card a i {
  color: inherit;
  font-size: 12px;
  margin-left: 6px;
  margin-bottom: 0;
}

.aim-contact-map {
  max-width: 1050px;
  margin: 35px auto;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  overflow: hidden;
  background: #f3f7fa;
}

.aim-contact-map iframe {
  display: block;
  width: 100%;
  height: 380px;
  border: 0;
}

.aim-map-caption {
  padding: 20px;
  text-align: center;
  color: #475569;
  font-size: 13px;
  line-height: 1.8;
}

.aim-contact-resources {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
  max-width: 1050px;
  margin: 35px auto 50px;
}

.aim-resource-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 28px 20px;
  text-align: center;
}

.aim-resource-card i {
  color: #245b85;
  font-size: 30px;
  margin-bottom: 15px;
}

.aim-resource-card h3 {
  color: #172b45;
  font-size: 17px;
  margin: 12px 0;
}

.aim-resource-card p {
  color: #64748b;
  font-size: 13px;
  line-height: 1.8;
}

.aim-resource-card a {
  color: #1677a8;
  font-size: 13px;
  text-decoration: none;
}

.aim-contact-closing {
  max-width: 950px;
  margin: 40px auto;
  padding: 45px 25px;
  background: #f3f7fa;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  text-align: center;
}

.aim-contact-closing h2 {
  color: #172b45;
  font-size: 27px;
}

.aim-contact-closing p {
  max-width: 750px;
  margin: 20px auto;
  color: #475569;
  font-size: 15px;
  line-height: 1.9;
}

.aim-contact-buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 25px;
}

.aim-contact-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 12px 22px;
  border-radius: 5px;
  background: #245b85;
  color: #ffffff !important;
  font-size: 14px;
  text-decoration: none;
  transition: background 0.2s ease;
}

.aim-contact-button:hover {
  background: #172b45;
}

.aim-contact-button-secondary {
  background: transparent;
  border: 1px solid #245b85;
  color: #245b85 !important;
}

.aim-contact-button-secondary:hover {
  background: #e5edf4;
}

@media (max-width: 800px) {

  .aim-contact-main,
  .aim-inquiry-grid {
    grid-template-columns: 1fr;
  }

  .aim-contact-resources {
    grid-template-columns: 1fr;
  }

  .aim-contact-subtitle {
    font-size: 21px;
  }
}

@media (max-width: 500px) {

  .aim-contact-panel,
  .aim-inquiry-card {
    padding: 25px 20px;
  }

  .aim-contact-eyebrow {
    letter-spacing: 1.5px;
  }

  .aim-contact-map iframe {
    height: 280px;
  }
}
</style>

<div class="aim-contact-hero">

<p class="aim-contact-eyebrow">
Connect · Collaborate · Innovate
</p>

<h1>Connect With AIM Lab</h1>

<p class="aim-contact-subtitle">
Advancing scientific discovery through
meaningful collaboration.
</p>

<p class="aim-contact-intro">
The AI and Measurement (AIM) Lab at Clemson University
welcomes inquiries from researchers, prospective students,
educators, academic institutions, and organizations
interested in artificial intelligence, measurement
science, creativity, and human learning.
</p>

<p class="aim-contact-intro">
We value interdisciplinary dialogue and opportunities
to develop meaningful research collaborations that
advance scientific understanding and responsible
technological innovation.
</p>

</div>

{% include section.html %}

<div class="aim-contact-main">

<div class="aim-contact-panel">

<i class="fa-solid fa-address-card aim-contact-panel-icon"></i>

<h2>Lab Director</h2>

<h3>Dr. Meihua Qian</h3>

<p class="aim-contact-role">
Associate Professor of Educational Psychology
</p>

<p>
AI and Measurement Lab<br>
College of Education<br>
Clemson University
</p>

<div class="aim-contact-detail">

<i class="fa-solid fa-envelope"></i>

<div>

<strong>Email</strong>

<p>
<a href="mailto:mqian@clemson.edu">
mqian@clemson.edu
</a>
</p>

</div>
</div>

<div class="aim-contact-detail">

<i class="fa-solid fa-phone"></i>

<div>

<strong>Department Telephone</strong>

<p>
<a href="tel:+18646567645">
+1 (864) 656-7645
</a>
</p>

</div>
</div>

<div class="aim-contact-detail">

<i class="fa-solid fa-globe"></i>

<div>

<strong>Faculty Profile</strong>

<p>
<a
  href="https://www.clemson.edu/education/about/directory/profile.html?userid=mqian"
  target="_blank"
  rel="noopener noreferrer"
>
Clemson University Faculty Directory
</a>
</p>

</div>
</div>

<div class="aim-contact-detail">

<i class="fa-solid fa-graduation-cap"></i>

<div>

<strong>Google Scholar</strong>

<p>
<a
  href="https://scholar.google.com/citations?user=R1cipOgAAAAJ&amp;hl=en"
  target="_blank"
  rel="noopener noreferrer"
>
View Research Profile
</a>
</p>

</div>
</div>

</div>

<div class="aim-contact-panel">

<i class="fa-solid fa-building-columns aim-contact-panel-icon"></i>

<h2>Our Location</h2>

<h3>Clemson University</h3>

<p class="aim-contact-role">
College of Education
</p>

<p>
The AIM Lab is part of the academic research
community at Clemson University in
South Carolina, United States.
</p>

<div class="aim-contact-detail">

<i class="fa-solid fa-location-dot"></i>

<div>

<strong>Lab Director's Office</strong>

<p>
410 Gantt Circle<br>
Clemson University<br>
Clemson, SC 29634<br>
United States
</p>

</div>
</div>

<div class="aim-contact-detail">

<i class="fa-solid fa-map"></i>

<div>

<strong>Campus Directions</strong>

<p>
<a
  href="https://www.google.com/maps/search/?api=1&amp;query=Clemson+University+South+Carolina"
  target="_blank"
  rel="noopener noreferrer"
>
View Clemson University on Google Maps
</a>
</p>

</div>
</div>

<div class="aim-contact-detail">

<i class="fa-solid fa-calendar-days"></i>

<div>

<strong>Academic Visits</strong>

<p>
Please contact the lab director in advance
to discuss research meetings and academic visits.
</p>

</div>
</div>

</div>

</div>

{% include section.html %}

## How Can We Connect?

<p class="aim-contact-section-intro">
Explore opportunities to engage with our
interdisciplinary research community.
</p>

<div class="aim-inquiry-grid">

<div class="aim-inquiry-card">

<i class="fa-solid fa-handshake"></i>

<h3>Research Collaboration</h3>

<p>
We welcome inquiries from researchers interested
in collaborative scientific investigations,
interdisciplinary research, methodological
innovation, and scholarly partnerships.
</p>

<p>
Please include a brief description of your
research interests and proposed areas
of collaboration.
</p>

<a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20Research%20Collaboration">
Discuss Research Collaboration
<i class="fa-solid fa-arrow-right"></i>
</a>

</div>

<div class="aim-inquiry-card">

<i class="fa-solid fa-graduation-cap"></i>

<h3>Prospective Graduate Students</h3>

<p>
Students interested in artificial intelligence,
learning sciences, educational measurement,
creativity, and interdisciplinary research
are encouraged to explore our scholarly work.
</p>

<p>
Prospective students may contact the lab director
to discuss research alignment and inquire
about potential opportunities.
</p>

<a
  href="https://www.clemson.edu/degrees/grad.html?slug=learning-sciences-grad"
  target="_blank"
  rel="noopener noreferrer"
>
Explore the Learning Sciences Program
<i class="fa-solid fa-arrow-right"></i>
</a>

</div>

<div class="aim-inquiry-card">

<i class="fa-solid fa-building-columns"></i>

<h3>Institutional Partnerships</h3>

<p>
We welcome opportunities to connect with
universities, research institutes, educational
organizations, and other institutions interested
in advancing interdisciplinary scientific research.
</p>

<p>
Potential areas of engagement include research
partnerships, knowledge exchange, and
methodological development.
</p>

<a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20Institutional%20Partnership">
Discuss Institutional Partnerships
<i class="fa-solid fa-arrow-right"></i>
</a>

</div>

<div class="aim-inquiry-card">

<i class="fa-solid fa-comments"></i>

<h3>General and Academic Inquiries</h3>

<p>
For questions about our research, publications,
academic activities, scientific resources,
or the AIM Lab website, please contact us.
</p>

<p>
We appreciate opportunities for academic
dialogue and engagement with the broader
scientific community.
</p>

<a href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20General%20Inquiry">
Send an Inquiry
<i class="fa-solid fa-arrow-right"></i>
</a>

</div>

</div>

{% include section.html %}

## Find Us at Clemson University

<p class="aim-contact-section-intro">
Located in Clemson, South Carolina, our research
community is part of Clemson University's
academic and scientific environment.
</p>

<div class="aim-contact-map">

<iframe
  title="Map of Clemson University"
  src="https://maps.google.com/maps?q=Clemson%20University%20South%20Carolina&amp;t=&amp;z=15&amp;ie=UTF8&amp;iwloc=&amp;output=embed"
  loading="lazy"
  allowfullscreen
  referrerpolicy="no-referrer-when-downgrade"
></iframe>

<div class="aim-map-caption">

<strong>Clemson University</strong><br>
Clemson, South Carolina, United States

</div>

</div>

<div class="aim-contact-buttons">

<a
  class="aim-contact-button"
  href="https://www.google.com/maps/search/?api=1&amp;query=Clemson+University+South+Carolina"
  target="_blank"
  rel="noopener noreferrer"
>
<i class="fa-solid fa-location-arrow"></i>
Get Directions
</a>

</div>

{% include section.html %}

## Academic and Research Resources

<p class="aim-contact-section-intro">
Connect with our university, academic programs,
and open research community.
</p>

<div class="aim-contact-resources">

<div class="aim-resource-card">

<i class="fa-solid fa-building-columns"></i>

<h3>Clemson University</h3>

<p>
Explore the university's academic
and research community.
</p>

<a
  href="https://www.clemson.edu/"
  target="_blank"
  rel="noopener noreferrer"
>
Visit University Website
</a>

</div>

<div class="aim-resource-card">

<i class="fa-solid fa-graduation-cap"></i>

<h3>College of Education</h3>

<p>
Discover academic programs,
research, and educational innovation.
</p>

<a
  href="https://www.clemson.edu/education/"
  target="_blank"
  rel="noopener noreferrer"
>
Visit College Website
</a>

</div>

<div class="aim-resource-card">

<i class="fa-brands fa-github"></i>

<h3>AIM Lab GitHub</h3>

<p>
Connect with our online research
and development presence.
</p>

<a
  href="https://github.com/aimresearchgroup"
  target="_blank"
  rel="noopener noreferrer"
>
Explore GitHub
</a>

</div>

</div>

{% include section.html %}

<div class="aim-contact-closing">

<h2>Advancing Science Together</h2>

<p>
Meaningful scientific progress emerges through
curiosity, collaboration, and the exchange
of knowledge across disciplines.
</p>

<p>
We welcome opportunities to connect with
individuals and institutions who share
our interest in advancing artificial
intelligence, measurement science,
creativity, and human learning.
</p>

<div class="aim-contact-buttons">

<a
  class="aim-contact-button"
  href="mailto:mqian@clemson.edu?subject=AIM%20Lab%20Inquiry"
>
<i class="fa-solid fa-envelope"></i>
Contact AIM Lab
</a>

<a
  class="aim-contact-button aim-contact-button-secondary"
  href="{{ 'team/' | relative_url }}"
>
<i class="fa-solid fa-users"></i>
Meet Our Team
</a>

<a
  class="aim-contact-button aim-contact-button-secondary"
  href="{{ 'research/' | relative_url }}"
>
<i class="fa-solid fa-microscope"></i>
Explore Our Research
</a>

</div>

</div>
