---
layout: archive
title: "About me"
permalink: /about/
author_profile: true
description: "About Ivan Cucchi: what I do, my background, news, recent publications and media coverage."
scripts: [timeline, cite, events]
---

{% include base_path %}

{% comment %}
  The former home page content, minus the hero. Same sections and ids, so
  /about/#news, /about/#recent and the others keep working. The page <h1>
  "About me" comes from the archive layout, so the first section has no
  heading of its own; id="about" sits on its first paragraph.
{% endcomment %}
<div class="home-intro" id="about">
  I help life-science researchers put AI to work. I am an <strong>Application Specialist in AI for Life Science</strong> at <a href="https://www.su.se/english" target="_blank" rel="noopener noreferrer" class="inline-link">Stockholm University</a>, in the <a href="https://www.su.se/english/profiles/i/ivcu9753" target="_blank" rel="noopener noreferrer" class="inline-link">Department of Biochemistry and Biophysics</a>, based at <a href="https://www.scilifelab.se/" target="_blank" rel="noopener noreferrer" class="inline-link">SciLifeLab</a> in Solna in the <a href="https://bioinfo.se/" target="_blank" rel="noopener noreferrer" class="inline-link">Arne Elofsson Lab</a>.
</div>

<div class="home-intro home-intro--tight">
  Within <a href="https://swedenaifactory.se/" target="_blank" rel="noopener noreferrer" class="inline-link">Sweden AI Factory</a>, the national AI initiative coordinated by <a href="https://www.naiss.se/" target="_blank" rel="noopener noreferrer" class="inline-link">NAISS</a>, I work with researchers in academia and industry to bring AI into their projects and run it at scale on EuroHPC supercomputers, Sweden's national systems included. I also design and teach <a href="https://learn.swedenaifactory.se/lessons/" target="_blank" rel="noopener noreferrer" class="inline-link">courses and workshops</a> that get the life-science community hands-on with AI. If you work in life science and would like to bring AI into your project, <a href="https://swedenaifactory.se/contact-us/" target="_blank" rel="noopener noreferrer" class="inline-link">get in touch with Sweden AI Factory</a>.
</div>

<div class="home-intro home-intro--tight">
  I started out in mathematics, with a BSc and an MSc at the <a href="https://portale.unipv.it/it" target="_blank" rel="noopener noreferrer" class="inline-link">University of Pavia</a>, already on life-science problems: my theses simulated cardiac electrophysiology and classified arrhythmias from ECGs. My PhD in <a href="https://compmat.unipv.it/" target="_blank" rel="noopener noreferrer" class="inline-link">Computational Mathematics, Learning, and Data Science</a>, a joint programme of Pavia and the <a href="https://www.usi.ch/it" target="_blank" rel="noopener noreferrer" class="inline-link">Università della Svizzera italiana</a>, took me to the molecular scale: with <a href="https://sites.google.com/unipv.it/lucafp/home" target="_blank" rel="noopener noreferrer" class="inline-link">Luca F. Pavarino</a> and Giorgio Colombo, I combined molecular dynamics and deep learning to study how proteins bind ligands and stay stable. I defended the <a href="{{ base_path }}/publication/2026-phd-thesis" class="inline-link">thesis</a> in September 2026; the full path is on my <a href="{{ base_path }}/cv/" class="inline-link">CV</a>.
</div>

{% comment %}
  Upcoming workshops and courses from _data/events.yml, at most two; the
  section disappears when there is none (_includes/upcoming-events.html).
{% endcomment %}
{% include upcoming-events.html heading="Upcoming events" heading_id="upcoming" max=2 more="/talks/" %}

<h2 class="home-section-title" id="news">News</h2>

{% comment %}
  Items live in _data/news.yml, newest first; only the five most recent are
  shown (older ones stay in the file but are not published anywhere). The
  timeline line fills as the page scrolls (assets/js/timeline.js); without
  JavaScript it is drawn full.
{% endcomment %}
{% include news-timeline.html items=site.data.news max=5 %}

<h2 class="home-section-title" id="recent">Recent publications</h2>

{% comment %}
  Pulled live from the _publications collection (journal articles only) so this
  section never needs updating by hand. Full list lives at /publications/.
{% endcomment %}
{%- assign recent_papers = site.publications | where: "category", "manuscripts" | sort: "date" | reverse %}
<div class="pubs pubs--grid">
{%- for post in recent_papers limit: 2 %}
{% include pub-card.html post=post %}
{%- endfor %}
</div>

<div class="section-more">
  <a href="{{ base_path }}/publications/" class="inline-link">View all publications {% include icon.html name="arrow-right" %}</a>
</div>

<h2 class="home-section-title" id="media">In the media</h2>

{% comment %}
  The three most recent items of _data/press.yml, one line each; the full
  cards are on /media/. Styles: .press-mini in layout/_press.scss.
{% endcomment %}
{%- assign latest_press = site.data.press | sort: "date" | reverse %}
<ul class="press-mini">
{%- for item in latest_press limit: 3 %}
  <li>
    <a href="{{ item.url }}" target="_blank" rel="noopener noreferrer">{{ item.title }}</a>
    <span class="press-mini-meta">{{ item.outlet }} · {{ item.kind }} · <time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: "%b %Y" }}</time></span>
  </li>
{%- endfor %}
</ul>

<div class="section-more">
  <a href="{{ base_path }}/media/" class="inline-link">All coverage {% include icon.html name="arrow-right" %}</a>
</div>

<h2 class="home-section-title" id="lineage">Academic lineage</h2>

{% comment %}Box linking to /lineage/ (_includes/family-teaser.html){% endcomment %}
{% include family-teaser.html %}
