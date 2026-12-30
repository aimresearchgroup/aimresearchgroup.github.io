---
title: Team
layout: default
permalink: /team/
description: Faculty, graduate researchers, and research collaborators of the AI and Measurement Lab at Clemson University.
nav:
  order: 4
  tooltip: Meet our researchers
---

<style>

.aim-people {
  max-width: 1100px;
  margin: 0 auto;
  color: #111111;
  text-align: left;
}

.aim-people h1 {
  text-align: left !important;
}

.aim-people .people-heading {
  font-size: 24px !important;
  font-weight: 700 !important;
  text-align: left !important;
  margin: 26px 0 18px !important;
  padding-bottom: 8px !important;
  border-bottom: 1px solid #dddddd;
}

.aim-people .people-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 24px;
  margin: 0 0 28px;
}

.aim-people .person {
  min-width: 0;
  text-align: center;
  padding: 0;
}

.aim-people .person-photo {
  width: 100%;
  max-width: 200px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center 25%;
  display: block;
  margin: 0 auto 12px;
  border-radius: 4px;
}

.aim-people .person-placeholder {
  width: 100%;
  max-width: 200px;
  aspect-ratio: 1 / 1;
  margin: 0 auto 12px;
  background: #eeeeee;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #777777;
  font-size: 14px;
  border-radius: 4px;
}

.aim-people .person-name {
  font-size: 17px !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  margin: 0 0 5px !important;
  padding: 0 !important;
  border: none !important;
  text-align: center !important;
}

.aim-people .person-name a {
  color: #111111 !important;
  text-decoration: none;
}

.aim-people .person-name a:hover {
  text-decoration: underline;
}

.aim-people .person-role {
  font-size: 14px !important;
  line-height: 1.5 !important;
  margin: 3px 0 !important;
  text-align: center !important;
}

.aim-people .person-description {
  font-size: 13px !important;
  line-height: 1.5 !important;
  margin: 4px 0 !important;
  text-align: center !important;
  color: #333333 !important;
}

@media (max-width: 850px) {
  .aim-people .people-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .aim-people .people-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
  }
}

</style>

<div class="aim-people">

<h1>Our Team</h1>

<p>
An interdisciplinary community of researchers in
artificial intelligence, measurement science,
creativity, and human learning.
</p>

{% assign groups = "director,graduate,collaborator" | split: "," %}

{% for group in groups %}

{% assign members = site.members | where: "group", group | sort: "order" %}

{% case group %}

{% when "director" %}
  {% assign heading = "Lab Director" %}

{% when "graduate" %}
  {% assign heading = "Graduate Researchers" %}

{% when "collaborator" %}
  {% assign heading = "Research Collaborators" %}

{% endcase %}

{% if members.size > 0 %}

<h2 class="people-heading">{{ heading }}</h2>

<div class="people-grid">

{% for member in members %}

<div class="person">

<a href="{{ member.url | relative_url }}"
   aria-label="Profile of {{ member.name | escape }}">

{% if member.image and member.image != "" %}

<img
  class="person-photo"
  src="{{ member.image | relative_url }}"
  alt="{{ member.name | escape }}"
  loading="lazy"
>

{% else %}

<div class="person-placeholder">
  Photo unavailable
</div>

{% endif %}

</a>

<h3 class="person-name">
  <a href="{{ member.url | relative_url }}">
    {{ member.name | escape }}
  </a>
</h3>

<p class="person-role">

{% if group == "director" %}

Principal Investigator &amp; Lab Director

{% elsif group == "graduate" %}

Graduate Researcher

{% else %}

Research Collaborator

{% endif %}

</p>

{% if member.description %}

<p class="person-description">
  {{ member.description | escape }}
</p>

{% endif %}

</div>

{% endfor %}

</div>

{% endif %}

{% endfor %}

<p>
<a href="{{ '/contact/' | relative_url }}">
Prospective students and research collaborators
</a>
</p>

</div>
