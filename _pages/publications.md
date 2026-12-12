---
layout: page
permalink: /publications/
title: publications
nav_icon: fa-solid fa-book-open
description: Papers and patents in reverse chronological order.
nav: true
nav_order: 1
---

<style>
  .pubs { margin-top: 0.5rem; }
  .pubs-section { margin-bottom: 2.75rem; }
  .pubs-head { display: flex; align-items: baseline; gap: 0.75rem; border-bottom: 1px solid var(--global-divider-color); padding-bottom: 0.6rem; margin-bottom: 0.25rem; }
  .pubs-head h2 { font-size: 1.35rem; font-weight: 600; margin: 0; color: var(--global-text-color); letter-spacing: -0.01em; }
  .pubs-count { font-size: 0.8rem; color: var(--global-text-color-light); font-variant-numeric: tabular-nums; }

  /* jekyll-scholar output */
  .pubs h2.bibliography { display: none; }
  .pubs .publications { margin-top: 0; }
  .pubs ol.bibliography { list-style: none; margin: 0; padding: 0; }
  .pubs ol.bibliography > li { padding: 1.4rem 0; margin: 0; }
  .pubs ol.bibliography > li:first-child { padding-top: 1rem; }
  .pubs ol.bibliography.manual + ol.bibliography > li:first-child { padding-top: 1.4rem; border-top: 1px solid var(--global-divider-color); }
  .pubs ol.bibliography > li + li { border-top: 1px solid var(--global-divider-color); }
  .pubs .row { align-items: flex-start; }
  .pubs .publications ol.bibliography li .abbr abbr { background: transparent !important; color: var(--global-theme-color) !important; border: 1px solid var(--global-theme-color); border-radius: 999px !important; font-size: 0.68rem; font-weight: 600; letter-spacing: 0.04em; padding: 0.25rem 0.5rem; margin-bottom: 0.6rem; }
  .pubs .publications ol.bibliography li .abbr abbr a,
  .pubs .publications ol.bibliography li .abbr abbr div { color: inherit !important; }
  .pubs .publications ol.bibliography li .abbr abbr.ms { color: var(--global-text-color-light) !important; border: 1px dashed var(--global-text-color-light); }
  .pubs .abbr figure { margin: 0; }
  .pubs .abbr .preview { border-radius: 6px !important; border: 1px solid var(--global-divider-color); box-shadow: none !important; background: #fff; }
  .pubs .title { font-size: 1.05rem; font-weight: 600; line-height: 1.4; color: var(--global-text-color); margin-bottom: 0.35rem; }
  .pubs .author { font-size: 0.9rem; line-height: 1.55; color: var(--global-text-color-light); margin-bottom: 0.2rem; }
  .pubs .publications ol.bibliography li .author > em { font-style: normal; font-weight: 600; color: var(--global-text-color); border-bottom: none; }
  .pubs .periodical { font-size: 0.88rem; color: var(--global-text-color-light); }
  .pubs .periodical:empty { display: none; }
  .pubs .periodical em { color: var(--global-text-color); }
  .pubs .links { margin-top: 0.7rem; display: flex; flex-wrap: wrap; gap: 0.4rem; }
  .pubs .links .btn { margin: 0 !important; border-radius: 999px; border: 1px solid var(--global-divider-color) !important; color: var(--global-text-color-light) !important; background: transparent; font-size: 0.72rem; font-weight: 500; padding: 0.2rem 0.75rem; text-transform: none; transition: all 0.15s ease; }
  .pubs .links .btn:hover { border-color: var(--global-theme-color) !important; color: var(--global-theme-color) !important; }
  .pubs .abstract.hidden.open, .pubs .bibtex.hidden.open { margin-top: 0.75rem; }

</style>

<div class="pubs">

<section class="pubs-section">
<div class="pubs-head"><h2>Papers</h2></div>
<div class="publications">
<ol class="bibliography manual"><li><div class="row">
<div class="col col-sm-2 abbr"><abbr class="badge rounded w-100 ms">CVPR 2027</abbr></div>
<div class="col-sm-8">
<div class="title">UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation</div>
<div class="author">Md Mubtasim Ahasan, <em>Pranjal Kumar Nandi</em>, Aman Chadha, Amin Ahsan Ali, Md Mofijul Islam, and A K M Mahbubur Rahman</div>
<div class="periodical">Under review at the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2027</div>
<div class="links">
<a href="https://arxiv.org/abs/2612.12298" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">arXiv</a>
<a href="https://arxiv.org/pdf/2612.12298" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">PDF</a>
<a href="https://mubtasimahasan.github.io/UpBeat/" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">Website</a>
</div>
</div>
</div></li></ol>
{% bibliography --query @article,@inproceedings --group_by none %}
</div>
</section>

<section class="pubs-section">
<div class="pubs-head"><h2>Patents</h2></div>
<div class="publications">
{% bibliography --query @misc --group_by none %}
</div>
</section>

</div>
