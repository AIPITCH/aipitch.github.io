---
layout: default
title: Publications
description: Public EU project deliverables, academic papers and preprints from the AIPITCH consortium.
permalink: /publications/
---
<header class="page-hero">
  <div class="container">
    <p class="eyebrow light">AIPITCH research</p>
    <h1>Publications</h1>
    <p>Explore public EU project deliverables, academic papers and preprints from the AIPITCH consortium.</p>
  </div>
</header>
<section class="section publication-list"><div class="container">
  <h2 id="deliverables">EU project deliverables</h2>
  {% for report in site.data.deliverables %}
  <article class="publication-card deliverable">
    <div class="publication-card-main">
      <div class="publication-badges"><span>{{ report.number }}</span><span>Public report</span></div>
      <h3>{{ report.title }}</h3>
      <p>{{ report.summary }}</p>
    </div>
    <div class="publication-card-meta">
      <a class="source-link" href="{{ report.file | prepend: '/assets/deliverables/' | relative_url }}">View {{ report.number }} (PDF) <span aria-hidden="true">→</span></a>
    </div>
  </article>
  {% endfor %}
  <h2 id="research">Academic papers and preprints</h2>
  {% assign publications = site.publications | sort: "date" | reverse %}
  {% for publication in publications %}
  <article class="publication-card">
    <div class="publication-card-main">
      <div class="publication-badges"><span>{{ publication.kind | default: "Publication" }}</span>{% if publication.status %}<span>{{ publication.status }}</span>{% endif %}</div>
      <h3><a href="{{ publication.url | relative_url }}">{{ publication.title }}</a></h3>
      <p class="publication-authors">{{ publication.authors | join: ", " }}</p>
      <p>{{ publication.summary }}</p>
    </div>
    <div class="publication-card-meta">
      {% if publication.date %}<div><span>Published</span><strong>{{ publication.date | date: "%B %Y" }}</strong></div>{% endif %}
      {% if publication.doi %}<div><span>DOI</span><a href="https://doi.org/{{ publication.doi }}" rel="noopener" target="_blank">{{ publication.doi }} ↗</a></div>{% endif %}
      <a class="source-link" href="{{ publication.url | relative_url }}">Publication details <span>→</span></a>
    </div>
  </article>
  {% endfor %}
</div></section>
