---
layout: about
title: about
nav_icon: fa-solid fa-user
permalink: /
subtitle: >-
  <span class="phd-status"><span class="phd-pill"><span class="phd-mark"></span>Applying to Ph.D. programs · Fall 2027</span><a class="phd-cv" href="/assets/pdf/Pranjal_Kumar_Nandi_CV.pdf" target="_blank" rel="noopener">Download CV <i class="fa-solid fa-arrow-down"></i></a></span>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Machine Learning Researcher<br><a href="mailto:pknandi130@gmail.com">pknandi130@gmail.com</a></p>

selected_papers: false # replaced by the "selected research" cards below (data: _data/selected_research.yml)
social: true # renders the "get in touch" section (site.contact_note + social icons) at the end of the page

announcements:
  enabled: false # news is rendered in the page body below, so it sits above "selected research"
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I am a machine learning researcher working on **multimodal learning and reasoning**, **generative modeling**, **LLM reasoning and agentic systems**, **computer vision**, and **efficient AI**. I want to build models that understand and generate complex real-world signals, such as documents, video, audio, and motion, and that run efficiently enough to be deployed.

Since March 2025 I have been a research collaborator at the [Center for Computational & Data Sciences (CCDS)](https://ccds.ai/), working with [Dr. A K M Mahbubur Rahman](https://scholar.google.com/citations?user=qc0_e18AAAAJ), [Dr. Md Mofijul Islam](https://scholar.google.com/citations?user=FYy4ZxYAAAAJ), and [Aman Chadha](https://scholar.google.com/citations?user=gPGQuBQAAAAJ). There I work on [streaming speech-driven 3D motion generation]({% link _projects/speech-to-motion.md %}): causal models that generate co-speech motion from live audio without looking ahead. Our paper [UpBeat](https://arxiv.org/abs/2612.12298) is under review at CVPR 2027. I also co-developed [BaFCo]({% link _projects/bafco.md %}), a benchmark for complex Bangla form understanding published at ECCV 2026.

From 2021 to 2026 I was a machine learning engineer at [Therap (BD) Ltd.](https://therapbd.com/), where I built ML systems for care settings: privacy-preserving computer vision on NVIDIA Jetson, an agentic multimodal RAG chatbot, and on-device audio monitoring. I hold a B.Sc. in Computer Science and Engineering from the **University of Dhaka** (2021), where I researched task offloading for energy-harvesting IoT with [Dr. Md. Abdur Razzaque](https://scholar.google.com/citations?user=1yMUb7wAAAAJ).

<div class="home-clear"></div>

<div class="home-head"><h2><a href="{{ '/news/' | relative_url }}">news</a></h2><span class="home-rule"></span></div>

{% include news.liquid limit=true %}

{%- assign sr = site.data.selected_research -%}
{%- assign sr_total = sr.entries | size -%}
<section class="sr">
<div class="sr-head"><h2>selected research</h2><span class="sr-rule"></span><span class="sr-count">{{ sr_total }} entries</span></div>
<div class="sr-grid">
{%- for e in sr.entries -%}
{%- assign no = sr_total | minus: forloop.index0 -%}
<article class="sr-card">
<div class="sr-top"><span class="sr-venue"><span class="sr-mark"></span>{{ e.venue }}</span><span class="sr-no">No. {% if no < 10 %}0{% endif %}{{ no }}</span></div>
<div class="sr-body">
<h3 class="sr-title">{{ e.title }}</h3>
<p class="sr-authors">{%- for a in e.authors -%}{% if a == sr.self %}<strong>{{ a }}</strong>{% else %}{{ a }}{% endif %}{% unless forloop.last %}, {% endunless %}{%- endfor -%}</p>
<p class="sr-summary">{{ e.summary }}</p>
<div class="sr-foot"><ul class="sr-tags">{% for t in e.tags %}<li>{{ t }}</li>{% endfor %}</ul>{% if e.link %}<a class="sr-link" href="{{ e.link.url }}" target="_blank" rel="noopener">{{ e.link.label }}</a>{% endif %}</div>
</div>
</article>
{%- endfor -%}
</div>
</section>
