---
layout: page
title: projects
nav_icon: fa-solid fa-display
permalink: /projects/
description: Selected projects.
nav: true
nav_order: 2
display_categories:
  # - key: industry
  #   label: Industry
  #   blurb: Machine learning systems built and deployed at Therap (BD) Ltd.
  - key: undergraduate # label and blurb left out: the section renders without a heading
---

<style>
  .pjx { margin-top: 0.5rem; --pjx-line: color-mix(in srgb, var(--global-theme-color) 22%, var(--global-divider-color)); }
  .pj-section { margin-bottom: 3rem; }
  .pj-blurb { color: var(--global-text-color-light); font-size: 0.9rem; margin: 0 0 1.25rem; }

  /* one row per year: year on the left, cards on the right, joined by a vertical rule */
  .pjx-year { display: grid; grid-template-columns: 8.5rem 1fr; }
  .pjx-label { position: relative; padding: 0.4rem 1.5rem 2.5rem 0; border-right: 1px solid var(--global-divider-color); }
  .pjx-label-inner { position: sticky; top: 5.5rem; }
  .pjx-label::after { content: ""; position: absolute; right: -5px; top: 1.15rem; width: 9px; height: 9px; background: var(--global-bg-color); border: 1px solid var(--global-theme-color); }
  .pjx-year:first-child .pjx-label::after { background: var(--global-theme-color); }
  .pjx-num { display: block; font-size: 2rem; font-weight: 300; line-height: 1; letter-spacing: 0.06em; color: var(--global-theme-color); font-variant-numeric: tabular-nums; }
  .pjx-count { display: block; margin-top: 0.6rem; font-size: 0.66rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--global-text-color-light); }
  .pjx-cards { display: flex; flex-direction: column; gap: 1.1rem; padding: 0 0 2.5rem 2rem; }

  /* card */
  .pjx-card { display: flex; flex-direction: column; border: 1px solid var(--pjx-line); background: color-mix(in srgb, var(--global-text-color) 2%, var(--global-bg-color)); color: inherit !important; text-decoration: none !important; transition: border-color 0.2s ease, transform 0.2s ease; }
  .pjx-card:hover { border-color: var(--global-theme-color); transform: translateY(-2px); }
  .pjx-top { display: flex; justify-content: space-between; align-items: center; gap: 1rem; padding: 0.75rem 1.25rem; border-bottom: 1px solid var(--pjx-line); }
  .pjx-kw { display: inline-flex; align-items: center; gap: 0.7rem; font-size: 0.66rem; font-weight: 500; letter-spacing: 0.22em; text-transform: uppercase; color: var(--global-theme-color); }
  .pjx-mark { width: 0.45rem; height: 0.45rem; flex: 0 0 auto; background: var(--global-theme-color); }
  .pjx-no { font-size: 0.66rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--global-text-color-light); white-space: nowrap; }
  .pjx-body { display: grid; grid-template-columns: 1fr auto; gap: 1.25rem; align-items: center; padding: 1.15rem 1.25rem 1.2rem; }
  .pjx-title { font-size: 1.2rem; font-weight: 500; letter-spacing: 0.01em; margin: 0 0 0.35rem; color: var(--global-text-color); transition: color 0.2s ease; }
  .pjx-org { font-size: 0.66rem; letter-spacing: 0.22em; text-transform: uppercase; color: var(--global-text-color-light); margin-bottom: 0.4rem; }
  .pjx-desc { margin: 0; font-size: 0.92rem; line-height: 1.6; color: var(--global-text-color-light); }
  .pjx-go { display: inline-flex; align-items: center; justify-content: center; width: 2.4rem; height: 2.4rem; border: 1px solid var(--pjx-line); color: var(--global-text-color-light); transition: all 0.2s ease; }
  .pjx-card:hover .pjx-title { color: var(--global-theme-color); }
  .pjx-card:hover .pjx-go { background: var(--global-theme-color); border-color: var(--global-theme-color); color: var(--global-bg-color); }
  .pjx-thumb { width: 120px; height: 76px; object-fit: cover; border: 1px solid var(--pjx-line); background: #fff; }
  .pjx-side { display: flex; align-items: center; gap: 1rem; }

  @media (max-width: 767px) {
    .pjx-year { grid-template-columns: 1fr; }
    .pjx-label { border-right: none; padding: 0 0 0.9rem; display: flex; }
    .pjx-label-inner { position: static; display: flex; align-items: baseline; gap: 1rem; }
    .pjx-label::after { display: none; }
    .pjx-count { margin-top: 0; }
    .pjx-cards { padding: 0 0 2rem; }
    .pjx-body { grid-template-columns: 1fr; gap: 0; }
    .pjx-side:not(:has(img)) { display: none; }
    .pjx-go { display: none; }
  }
</style>

<div class="pjx">
{%- assign shown = 0 -%}
{%- for cat in page.display_categories -%}{%- assign n = site.projects | where: "category", cat.key | size -%}{%- assign shown = shown | plus: n -%}{%- endfor -%}
{%- assign counter = shown -%}
{%- for cat in page.display_categories -%}
{%- assign items = site.projects | where: "category", cat.key | sort: "importance" -%}
{%- if items.size > 0 -%}
<section class="pj-section" id="{{ cat.key }}">
{%- if cat.label -%}<div class="pj-head"><h2>{{ cat.label }}</h2><span class="pj-count">{{ items.size }}</span></div>{%- endif -%}
{%- if cat.blurb -%}<p class="pj-blurb">{{ cat.blurb }}</p>{%- endif -%}
{%- assign years = items | group_by: "period" -%}
{%- for year in years -%}
<div class="pjx-year">
<div class="pjx-label"><div class="pjx-label-inner"><span class="pjx-num">{{ year.name }}</span><span class="pjx-count">{{ year.size }} {% if year.size == 1 %}project{% else %}projects{% endif %}</span></div></div>
<div class="pjx-cards">
{%- for project in year.items -%}
<a class="pjx-card" href="{% if project.redirect %}{{ project.redirect }}{% else %}{{ project.url | relative_url }}{% endif %}">
<div class="pjx-top"><span class="pjx-kw"><span class="pjx-mark"></span>{{ project.keywords | join: " · " }}</span><span class="pjx-no">No. {% if counter < 10 %}0{% endif %}{{ counter }}</span></div>
<div class="pjx-body">
<div>
{%- if project.org -%}<div class="pjx-org">{{ project.org }}{% if project.venue %} · {{ project.venue }}{% endif %}</div>{%- endif -%}
<h3 class="pjx-title">{{ project.title }}</h3>
<p class="pjx-desc">{{ project.description }}</p>
</div>
<div class="pjx-side">{% if project.img %}<img class="pjx-thumb" src="{{ project.img | relative_url }}" alt="{{ project.title }} preview" loading="lazy">{% endif %}<span class="pjx-go"><i class="fa-solid fa-arrow-right"></i></span></div>
</div>
</a>
{%- assign counter = counter | minus: 1 -%}
{%- endfor -%}
</div>
</div>
{%- endfor -%}
</section>
{%- endif -%}
{%- endfor -%}
</div>
