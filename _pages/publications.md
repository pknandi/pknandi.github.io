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
  .pubs .publications ol.bibliography li .abbr abbr { background: transparent !important; color: var(--global-theme-color) !important; border: 1px solid var(--global-theme-color); border-radius: 0 !important; font-size: 0.68rem; font-weight: 600; letter-spacing: 0.04em; padding: 0.25rem 0.5rem; margin-bottom: 0.6rem; }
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
  .pubs .links .btn { margin: 0 !important; border-radius: 0; border: 1px solid var(--global-divider-color) !important; color: var(--global-text-color-light) !important; background: transparent; font-size: 0.72rem; font-weight: 500; padding: 0.2rem 0.75rem; text-transform: none; transition: all 0.15s ease; }
  .pubs .links .btn:hover { border-color: var(--global-theme-color) !important; color: var(--global-theme-color) !important; }
  .pubs .abstract.hidden.open, .pubs .bibtex.hidden.open { margin-top: 0.75rem; }

  /* badge: venue on the first line, status on the second (split by the script below) */
  .pubs .publications ol.bibliography li .abbr abbr { white-space: normal; line-height: 1.5; }
  .pubs .badge-venue { display: block; }
  .pubs .badge-venue, .pubs .badge-status { color: var(--global-theme-color); }
  .pubs abbr.ms .badge-venue, .pubs abbr.ms .badge-status { color: var(--global-text-color-light); }
  .pubs .badge-status { display: block; font-size: 0.58rem; opacity: 0.75; letter-spacing: 0.18em; }

  /* patents: the note already carries the date, so hide the separate date line */
  .pubs-patents ol.bibliography li .author + .periodical { display: none; }

  /* hover */
  .pubs ol.bibliography > li { padding-left: 1rem !important; padding-right: 1rem !important; margin: 0 -1rem !important; transition: background-color 0.2s ease; }
  .pubs ol.bibliography > li:hover { background: color-mix(in srgb, var(--global-text-color) 4%, transparent); }
  .pubs .title a { color: var(--global-text-color) !important; text-decoration: none !important; transition: color 0.2s ease; }
  .pubs ol.bibliography > li:hover .title a, .pubs .title a:hover { color: var(--global-theme-color) !important; }

  /* collapsed author lists */
  .pubs .authors-more { background: none; border: none; padding: 0; margin-left: 0.15rem; font: inherit; font-size: 0.72rem; letter-spacing: 0.16em; text-transform: uppercase; color: var(--global-theme-color); cursor: pointer; }
</style>

<div class="pubs">

<section class="pubs-section">
<div class="pubs-head"><h2>Papers</h2></div>
<div class="publications">
<ol class="bibliography manual"><li><div class="row">
<div class="col col-sm-2 abbr"><abbr class="badge rounded w-100 ms">CVPR 2027 · Under review</abbr></div>
<div class="col-sm-8">
<div class="title">UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation</div>
<div class="author">Md Mubtasim Ahasan, <em>Pranjal Kumar Nandi</em>, <a href="https://scholar.google.com/citations?user=gPGQuBQAAAAJ">Aman Chadha</a>, Amin Ahsan Ali, <a href="https://scholar.google.com/citations?user=FYy4ZxYAAAAJ">Md Mofijul Islam</a>, and <a href="https://scholar.google.com/citations?user=qc0_e18AAAAJ">A K M Mahbubur Rahman</a></div>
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

<section class="pubs-section pubs-patents">
<div class="pubs-head"><h2>Patents</h2></div>
<div class="publications">
{% bibliography --query @misc --group_by none %}
</div>
</section>

</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    var root = document.querySelector(".pubs");
    if (!root) return;
    var self = "Pranjal Kumar Nandi";

    root.querySelectorAll("ol.bibliography > li").forEach(function (li) {
      // 1. badge: "VENUE · STATUS" -> two lines
      var badge = li.querySelector(".abbr abbr");
      var holder = badge && (badge.querySelector("a, div") || badge);
      if (holder && holder.textContent.indexOf(" · ") > -1) {
        var parts = holder.textContent.split(" · ");
        holder.innerHTML = '<span class="badge-venue">' + parts[0] + '</span><span class="badge-status">' + parts.slice(1).join(" · ") + "</span>";
      }

      // 2. title links to the main resource
      var title = li.querySelector(".title");
      if (title && !title.querySelector("a")) {
        var links = Array.prototype.slice.call(li.querySelectorAll(".links a[href]"));
        var pick = ["arXiv", "DOI", "HTML", "PDF", "Website"]
          .map(function (label) {
            return links.find(function (a) { return a.textContent.trim().toLowerCase() === label.toLowerCase(); });
          })
          .find(Boolean);
        if (pick) {
          title.innerHTML = '<a href="' + pick.href + '" target="_blank" rel="noopener">' + title.innerHTML + "</a>";
        }
      }
    });

    // 3. patents: collapse long inventor lists to the first three names plus self
    root.querySelectorAll(".pubs-patents ol.bibliography > li .author").forEach(function (el) {
      var full = el.innerHTML.trim();
      var names = full.split(/,\s*(?:and\s+)?/).map(function (n) { return n.replace(/^and\s+/, "").trim(); }).filter(Boolean);
      if (names.length <= 6) return;
      var selfIdx = names.findIndex(function (n) { return n.replace(/<[^>]+>/g, "").replace(/\s+/g, " ").indexOf(self) > -1; });
      var shown = names.slice(0, 3);
      if (selfIdx >= 3) shown.push("…", names[selfIdx]);
      var hidden = names.length - shown.filter(function (n) { return n !== "…"; }).length;
      el.innerHTML = shown.join(", ") + ' <button type="button" class="authors-more">+' + hidden + " more</button>";
      el.querySelector(".authors-more").addEventListener("click", function () { el.innerHTML = full; });
    });
  });
</script>
