---
layout: page
title: projects
nav_icon: fa-solid fa-display
permalink: /projects/
description: Industry and undergraduate projects.
nav: true
nav_order: 2
display_categories:
  - key: industry
    label: Industry
    blurb: Machine learning systems built and deployed at Therap (BD) Ltd.
  - key: undergraduate
    label: Undergraduate
    blurb: Robotics, IoT, and systems projects from the University of Dhaka.
---

<style>
  .pj { margin-top: 0.5rem; }
  .pj-section { margin-bottom: 3rem; }
  .pj-head { display: flex; align-items: baseline; gap: 0.75rem; border-bottom: 1px solid var(--global-divider-color); padding-bottom: 0.6rem; margin-bottom: 0.25rem; }
  .pj-head h2 { font-size: 1.35rem; font-weight: 600; margin: 0; color: var(--global-text-color); letter-spacing: -0.01em; }
  .pj-count { font-size: 0.8rem; color: var(--global-text-color-light); font-variant-numeric: tabular-nums; }
  .pj-blurb { color: var(--global-text-color-light); font-size: 0.9rem; margin: 0 0 0.75rem; }
  .pj-item { display: grid; grid-template-columns: 7.5rem 1fr auto; gap: 1.25rem; align-items: start; padding: 1.1rem 0.75rem; margin: 0 -0.75rem; border-radius: 8px; color: inherit !important; text-decoration: none !important; transition: background-color 0.15s ease; }
  .pj-item + .pj-item { border-top: 1px solid var(--global-divider-color); }
  .pj-item:hover { background-color: var(--global-card-bg-color); }
  .pj-item:hover .pj-title { color: var(--global-theme-color); }
  .pj-item:hover .pj-arrow { opacity: 1; transform: translateX(0); }
  .pj-when { font-size: 0.8rem; color: var(--global-text-color-light); padding-top: 0.2rem; line-height: 1.4; font-variant-numeric: tabular-nums; }
  .pj-when .pj-org { display: block; color: var(--global-text-color); font-weight: 500; }
  .pj-title { font-size: 1.05rem; font-weight: 600; margin: 0 0 0.25rem; color: var(--global-text-color); transition: color 0.15s ease; display: flex; align-items: center; gap: 0.5rem; flex-wrap: wrap; }
  .pj-venue { font-size: 0.7rem; font-weight: 600; letter-spacing: 0.02em; padding: 0.15rem 0.5rem; border-radius: 999px; color: var(--global-theme-color); border: 1px solid var(--global-theme-color); white-space: nowrap; }
  .pj-desc { margin: 0 0 0.55rem; color: var(--global-text-color-light); font-size: 0.92rem; line-height: 1.5; }
  .pj-tags { display: flex; flex-wrap: wrap; gap: 0.35rem; margin: 0; padding: 0; list-style: none; }
  .pj-tags li { font-size: 0.72rem; padding: 0.1rem 0.5rem; border-radius: 4px; background: var(--global-code-bg-color); color: var(--global-text-color-light); }
  .pj-side { display: flex; align-items: center; gap: 1rem; }
  .pj-thumb { width: 132px; height: 84px; object-fit: cover; border-radius: 6px; border: 1px solid var(--global-divider-color); background: #fff; }
  .pj-arrow { color: var(--global-theme-color); opacity: 0; transform: translateX(-4px); transition: all 0.15s ease; padding-top: 0.2rem; }
  @media (max-width: 767px) {
    .pj-item { grid-template-columns: 1fr; gap: 0.4rem; }
    .pj-when .pj-org { display: inline; }
    .pj-when .pj-org::after { content: " · "; color: var(--global-text-color-light); font-weight: 400; }
    .pj-side { order: -1; }
    .pj-thumb { width: 100%; height: 120px; }
    .pj-arrow { display: none; }
  }
</style>

<div class="pj">
{%- for cat in page.display_categories -%}
{%- assign items = site.projects | where: "category", cat.key | sort: "importance" -%}
{%- if items.size > 0 -%}
<section class="pj-section" id="{{ cat.key }}">
<div class="pj-head"><h2>{{ cat.label }}</h2><span class="pj-count">{{ items.size }}</span></div>
<p class="pj-blurb">{{ cat.blurb }}</p>
{%- for project in items -%}
<a class="pj-item" href="{% if project.redirect %}{{ project.redirect }}{% else %}{{ project.url | relative_url }}{% endif %}">
<div class="pj-when">{% if project.org %}<span class="pj-org">{{ project.org }}</span>{% endif %}{{ project.period }}</div>
<div>
<h3 class="pj-title">{{ project.title }}{% if project.venue %}<span class="pj-venue">{{ project.venue }}</span>{% endif %}</h3>
<p class="pj-desc">{{ project.description }}</p>
{%- if project.keywords -%}<ul class="pj-tags">{% for k in project.keywords %}<li>{{ k }}</li>{% endfor %}</ul>{%- endif -%}
</div>
<div class="pj-side">{% if project.img %}<img class="pj-thumb" src="{{ project.img | relative_url }}" alt="{{ project.title }} preview" loading="lazy">{% endif %}<i class="fa-solid fa-arrow-right pj-arrow"></i></div>
</a>
{%- endfor -%}
</section>
{%- endif -%}
{%- endfor -%}
</div>
