---
layout: default
title: Kexin Zhang
---

<div id="about" class="section intro">
  <h1>Landslide dynamics</h1>
  <p>I’m <strong>{{ site.profile.name }}</strong> ({{ site.profile.name_cn }}), an undergraduate at {{ site.profile.org }}. I study how far landslides travel after a slope fails and how widely the debris spreads. I use numerical simulations to investigate how rainfall weakens slope materials and how terrain guides their movement.</p>
</div>

## Selected research

<article class="paper">
  <div class="publication-line">{{ site.article.journal }} · {{ site.article.published }}</div>
  <h3><a href="https://doi.org/{{ site.article.doi }}">{{ site.article.title }}</a></h3>
  <p>In 330 FlowSim simulations of 30 shallow landslides in Hebei, we found that narrow terrain favored longer runout, while open slopes allowed more lateral spreading.</p>
</article>

<article class="paper">
  <div class="publication-line">First author · {{ site.submission.status }}</div>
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
