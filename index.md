---
title: "Nicole Burke, PhD"
permalink: /
layout: splash
classes: wide
description: "Behavioral scientist (PhD) who combines survey research, causal inference, and data engineering to study how people think and behave."
---

{% assign home_items = site.data.work | where: "home", true %}

<section class="hm-hero">
  <div class="hm-hero__text">
    <h1 class="hm-hero__name">Nicole Burke, PhD</h1>
    <p class="hm-hero__lead">Behavioral scientist who builds the systems to study people at scale.</p>
    <p class="hm-hero__body">
      I use survey research, experimental design, and causal inference to understand how people think and behave. Then I build the pipelines, tools, and data infrastructure that let a team do it faster and with more rigor. I hold a PhD in developmental psychology and have 10+ years of experience across academia, industry, and applied research.
    </p>
    <p class="hm-hero__actions">
      <a class="hm-btn hm-btn--primary" href="{{ '/work/' | relative_url }}">See my work</a>
      <a class="hm-btn" href="{{ '/assets/files/nicole-burke-resume.pdf' | relative_url }}">Download resume</a>
    </p>
  </div>

  {% comment %} Replace with your portrait. Keep the alt text descriptive. {% endcomment %}
  <img class="hm-hero__photo"
       src="{{ '/assets/images/portrait.jpg' | relative_url }}"
       alt="Portrait of Nicole Burke"
       width="320" height="320">
</section>

<section class="hm-section" aria-labelledby="what-i-do">
  <h2 id="what-i-do" class="hm-section__title">What I do</h2>
  <div class="hm-three">
    <div>
      <h3><a href="{{ '/work/?area=research' | relative_url }}">Study behavior</a></h3>
      <p>Survey design, social network analysis, and experimental methods, grounded in a developmental psychology PhD and six peer-reviewed publications.</p>
    </div>
    <div>
      <h3><a href="{{ '/work/?area=analytics' | relative_url }}">Measure what matters</a></h3>
      <p>Causal inference, quasi-experimental design, and NLP and LLM classification that turn messy behavioral and text data into decisions.</p>
    </div>
    <div>
      <h3><a href="{{ '/work/?area=systems' | relative_url }}">Build the infrastructure</a></h3>
      <p>Databases, ETL pipelines, and custom research software that shorten analysis time and keep data trustworthy.</p>
    </div>
  </div>
</section>

<section class="hm-section" aria-labelledby="featured-work">
  <h2 id="featured-work" class="hm-section__title">Featured work</h2>
  <div class="wk-grid">
    {% for project in home_items %}
      {% include work-card.html item=project show_area=true %}
    {% endfor %}
  </div>
  <p class="hm-more"><a href="{{ '/work/' | relative_url }}">See all projects</a></p>
</section>

<section class="hm-facts" aria-label="Background">
  <ul>
    <li>PhD, University of Chicago</li>
    <li>Postdoctoral fellow, NYU</li>
    <li>Engineering Generalist, Child Mind Institute</li>
    <li>Six peer-reviewed publications</li>
  </ul>
</section>

<section class="hm-close">
  <h2>Need someone who can design the study, run the analysis, and build what's missing?</h2>
  <p>
    <a href="mailto:you@yourdomain.com">Email me</a>,
    find me on <a href="https://www.linkedin.com/in/nicole-burke/">LinkedIn</a>,
    or browse my code on <a href="https://github.com/nicoleburke">GitHub</a>.
  </p>
</section>
