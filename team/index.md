
---
title: Team
layout: default
permalink: /team/
nav:
  order: 3
  tooltip: Meet our researchers
---

<style>
.aim-team-intro {
  text-align: center;
  max-width: 850px;
  margin: 0 auto 40px;
  line-height: 1.9;
}

.aim-team-heading {
  text-align: center;
  font-size: 28px;
  font-weight: 600;
  margin: 35px 0;
}

.aim-team-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 28px;
  max-width: 1100px;
  margin: 0 auto 45px;
}

.aim-director-grid {
  display: flex;
  justify-content: center;
  margin-bottom: 45px;
}

.aim-director-grid .aim-member-card {
  width: 320px;
  max-width: 100%;
}

.aim-member-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.05);
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
  text-align: center;
  padding-bottom: 22px;
}

.aim-member-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.12);
}

.aim-member-photo {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center 25%;
  display: block;
  margin: 0;
}

.aim-member-placeholder {
  width: 100%;
  aspect-ratio: 1 / 1;
  background: #eef1f5;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #9ca8b7;
  font-size: 85px;
}

.aim-member-info {
  padding: 20px 12px 5px;
}

.aim-member-name {
  font-size: 20px;
  font-weight: 600;
  color: #172b45;
  margin: 0 0 8px;
}

.aim-member-name a {
  color: inherit;
  text-decoration: none;
}

.aim-member-role {
  font-size: 14px;
  color: #475569;
  margin: 4px 0;
}

.aim-member-description {
  font-size: 13px;
  color: #64748b;
  margin: 6px 0 12px;
}

.aim-member-links {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: 18px;
  margin: 18px 0 12px;
}

.aim-member-links:empty {
  display: none;
}

.aim-member-links a {
  color: #245b85;
  font-size: 21px;
  text-decoration: none;
  transition: color 0.2s ease,
              transform 0.2s ease;
}

.aim-member-links a:hover {
  color: #0891b2;
  transform: translateY(-3px);
}

.aim-member-email {
  font-size: 12px;
  color: #64748b;
  margin: 12px 0;
  text-align: center;
  overflow-wrap: anywhere;
  line-height: 1.6;
}

.aim-member-email i {
  color: #245b85;
  margin-right: 5px;
}

.aim-profile-link {
  display: inline-block;
  margin-top: 12px;
  font-size: 13px;
  color: #1677a8;
  text-decoration: none;
}

.aim-profile-link:hover {
  color: #0891b2;
}

@media (max-width: 850px) {
  .aim-team-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 550px) {
  .aim-team-grid {
    grid-template-columns: 1fr;
    max-width: 350px;
  }
}
</style>

# Meet Our Team

<p class="aim-team-intro">
The AI and Measurement Lab brings together researchers
from diverse academic and professional backgrounds
with a shared commitment to advancing intelligence,
measurement, creativity, and human learning.
</p>

{% include section.html %}

{% assign directors = site.members | where: "group", "director" | sort: "order" %}
{% assign graduates = site.members | where: "group", "graduate" | sort: "order" %}
{% assign collaborators = site.members | where: "group", "collaborator" | sort: "order" %}

{% assign groups = "director,graduate,collaborator" | split: "," %}

{% for group in groups %}

{% case group %}
  {% when "director" %}
    {% assign members = directors %}
    {% assign heading = "Lab Director" %}
    {% assign grid_class = "aim-director-grid" %}
  {% when "graduate" %}
    {% assign members = graduates %}
    {% assign heading = "Graduate Researchers" %}
    {% assign grid_class = "aim-team-grid" %}
  {% when "collaborator" %}
    {% assign members = collaborators %}
    {% assign heading = "Research Collaborators" %}
    {% assign grid_class = "aim-team-grid" %}
{% endcase %}

{% if members.size > 0 %}

<h2 class="aim-team-heading">{{ heading }}</h2>

<div class="{{ grid_class }}">

{% for member in members %}

<div class="aim-member-card">

<a href="{{ member.url | relative_url }}">

{% if member.image and member.image != "" %}

<img
  class="aim-member-photo"
  src="{{ member.image | relative_url }}"
  alt="{{ member.name | escape }}"
  loading="lazy"
>

{% else %}

<div class="aim-member-placeholder">
  <i class="fa-solid fa-user"></i>
</div>

{% endif %}

</a>

<div class="aim-member-info">

<h3 class="aim-member-name">
  <a href="{{ member.url | relative_url }}">
    {{ member.name }}
  </a>
</h3>

<p class="aim-member-role">

{% if group == "director" %}
Principal Investigator &amp; Lab Director
{% elsif group == "graduate" %}
Graduate Researcher
{% else %}
Research Collaborator
{% endif %}

</p>

{% unless group == "director" %}

<p class="aim-member-description">
  {{ member.description }}
</p>

{% endunless %}

<div class="aim-member-links">
{%- for link in member.links -%}

{% assign key = link[0] %}
{% assign destination = link[1] %}
{% assign icon = "fa-solid fa-link" %}
{% assign label = key %}

{% if destination and destination != "" %}

{% case key %}

{% when "home", "website", "home-page" %}
  {% assign icon = "fa-solid fa-globe" %}
  {% assign label = "Personal website" %}

{% when "linkedin" %}
  {% assign icon = "fa-brands fa-linkedin" %}
  {% assign label = "LinkedIn" %}

{% when "google-scholar", "scholar" %}
  {% assign icon = "fa-solid fa-graduation-cap" %}
  {% assign label = "Google Scholar" %}

{% when "orcid" %}
  {% assign icon = "fa-brands fa-orcid" %}
  {% assign label = "ORCID" %}

{% when "github" %}
  {% assign icon = "fa-brands fa-github" %}
  {% assign label = "GitHub" %}

{% when "researchgate" %}
  {% assign icon = "fa-brands fa-researchgate" %}
  {% assign label = "ResearchGate" %}

{% when "email" %}
  {% assign icon = "fa-solid fa-envelope" %}
  {% assign label = "Email" %}
  {% unless destination contains "mailto:" %}
    {% assign destination = destination | prepend: "mailto:" %}
  {% endunless %}

{% when "cv" %}
  {% assign icon = "fa-solid fa-file-pdf" %}
  {% assign label = "Curriculum Vitae" %}

{% when "university" %}
  {% assign icon = "fa-solid fa-building-columns" %}
  {% assign label = "University profile" %}

{% when "semantic-scholar" %}
  {% assign icon = "fa-solid fa-book-open" %}
  {% assign label = "Semantic Scholar" %}

{% when "osf" %}
  {% assign icon = "fa-solid fa-flask" %}
  {% assign label = "Open Science Framework" %}

{% endcase %}

<a
  href="{{ destination | escape }}"
  title="{{ label | escape }}"
  aria-label="{{ label | escape }}"
  target="_blank"
  rel="noopener noreferrer"
>
  <i class="{{ icon }}"></i>
</a>

{% endif %}

{%- endfor -%}
</div>

{% if member.email_display and member.email_display != "" %}

<p class="aim-member-email">
  <i class="fa-solid fa-envelope"></i>
  {{ member.email_display | escape }}
</p>

{% endif %}

<a
  class="aim-profile-link"
  href="{{ member.url | relative_url }}"
>
  View profile
  <i class="fa-solid fa-arrow-right"></i>
</a>

</div>

</div>

{% endfor %}

</div>

{% endif %}

{% endfor %}

{% include section.html %}

## Join Our Team

We welcome students and researchers interested in
machine learning, game-based learning, creativity,
measurement science, and human learning.

{%
  include button.html
  link="contact"
  text="Connect with AIM Lab"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}
