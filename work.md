---
title: "Work"
permalink: /work/
layout: splash
classes: wide
description: "Selected projects in behavioral research, causal analytics, data systems, and applied AI."
---

{% assign featured = site.data.work | where: "tier", "featured" %}
{% assign additional = site.data.work | where: "tier", "additional" %}
{% assign tools = site.data.work | where: "tier", "tools" %}

<div class="wk-page">

  <p class="wk-intro">
    Selected projects in behavioral research, causal analytics, data systems, and applied AI. Filter by focus area, or start with the featured projects.
  </p>

  <div class="wk-filters" role="group" aria-label="Filter projects by focus area">
    <button type="button" class="wk-chip" data-filter="all" aria-pressed="true">All</button>
    <button type="button" class="wk-chip" data-filter="research" aria-pressed="false">Research and measurement</button>
    <button type="button" class="wk-chip" data-filter="analytics" aria-pressed="false">Analytics and causal inference</button>
    <button type="button" class="wk-chip" data-filter="systems" aria-pressed="false">Data systems</button>
    <button type="button" class="wk-chip" data-filter="ai" aria-pressed="false">Applied AI</button>
  </div>

  <p class="wk-empty" id="wk-empty" hidden>No projects in this area yet.</p>

  <section class="wk-tier" data-tier="featured" aria-labelledby="tier-featured">
    <h2 id="tier-featured" class="wk-tier__title">Featured projects</h2>
    <div class="wk-grid">
      {% for project in featured %}
        {% include work-card.html item=project show_area=true %}
      {% endfor %}
    </div>
  </section>

  <section class="wk-tier" data-tier="additional" aria-labelledby="tier-additional">
    <h2 id="tier-additional" class="wk-tier__title">More projects</h2>
    <div class="wk-grid wk-grid--compact">
      {% for project in additional %}
        {% include work-card.html item=project show_area=true %}
      {% endfor %}
    </div>
  </section>

  {% comment %} Tools are not filtered by area. They stay visible under "All" only. {% endcomment %}
  <section class="wk-tier" data-tier="tools" aria-labelledby="tier-tools">
    <h2 id="tier-tools" class="wk-tier__title">Tools and open source</h2>
    <ul class="wk-tools">
      {% for project in tools %}
        <li>
          <a href="{{ project.url }}" target="_blank" rel="noopener">{{ project.title }}</a>
          <span>{{ project.headline }}</span>
        </li>
      {% endfor %}
    </ul>
  </section>

</div>

<script>
(function () {
  var chips = document.querySelectorAll('.wk-chip');
  var cards = document.querySelectorAll('.wk-page .wk-card');
  var tiers = document.querySelectorAll('.wk-tier');
  var empty = document.getElementById('wk-empty');
  var valid = ['all', 'research', 'analytics', 'systems', 'ai'];

  function apply(filter) {
    var anyShown = false;

    chips.forEach(function (c) {
      c.setAttribute('aria-pressed', c.dataset.filter === filter ? 'true' : 'false');
    });

    cards.forEach(function (card) {
      var show = filter === 'all' || card.dataset.area === filter;
      card.hidden = !show;
      if (show) anyShown = true;
    });

    tiers.forEach(function (tier) {
      if (tier.dataset.tier === 'tools') {
        tier.hidden = filter !== 'all';
        return;
      }
      tier.hidden = !tier.querySelector('.wk-card:not([hidden])');
    });

    empty.hidden = anyShown;

    // Keep the URL shareable, e.g. /work/?area=analytics
    if (window.history && history.replaceState) {
      var url = filter === 'all' ? location.pathname : location.pathname + '?area=' + filter;
      history.replaceState(null, '', url);
    }
  }

  chips.forEach(function (chip) {
    chip.addEventListener('click', function () { apply(chip.dataset.filter); });
  });

  var param = new URLSearchParams(location.search).get('area');
  apply(valid.indexOf(param) > -1 ? param : 'all');
})();
</script>
