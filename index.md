---
layout: default
title: Kexin Zhang
---

<section id="about" class="intro">
  <div class="field">Engineering geology</div>
  <h1>Landslide dynamics</h1>
  <p>I’m <strong>{{ site.profile.name }}</strong>, an undergraduate at {{ site.profile.org }}. I use numerical simulations to study how rainfall weakens slope materials and how terrain controls the distance landslides travel and the area they cover.</p>
</section>

## Selected research

<article class="paper">
  <div class="publication-line"><strong>Published</strong> <em>{{ site.article.journal }}</em> · {{ site.article.published }}</div>
  <h3><a href="https://doi.org/{{ site.article.doi }}">{{ site.article.title }}</a></h3>
  <p>We ran 330 FlowSim simulations of 30 shallow landslides in Hebei. In confined terrain, landslides traveled farther downslope. On open slopes, debris spread more widely.</p>
</article>

<article class="paper">
  <div class="publication-line"><strong>{{ site.submission.status }}</strong> First author</div>
  <h3><a href="{{ '/publications' | relative_url }}#submitted">{{ site.submission.title }}</a></h3>
  <p>Submitted to <a href="{{ site.submission.journal_url }}"><em>{{ site.submission.journal }}</em></a>.</p>
</article>

[Publications and author details →]({{ '/publications' | relative_url }})

## Research updates
{: #news }

<ul class="news">
{% for item in site.news %}
  <li>
    <span class="date">{{ item.date }}</span>
    <span>{% if item.url %}<a href="{{ item.url | relative_url }}">{{ item.text }}</a>{% else %}{{ item.text }}{% endif %}</span>
  </li>
{% endfor %}
</ul>

## Selected competition
{: #competitions }

[**Gold Award · 2025 Challenge Cup**]({{ '/honors' | relative_url }}) · Chang’an University final  
I led the **灾链智囊** team in combining ground motion data with numerical simulations to predict cascading landslide hazards.
