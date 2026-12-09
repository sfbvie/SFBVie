---
layout: page
permalink: /newsletter/
title: newsletter
description: La newsletter de la SFBVie, actualité de la société et de la recherche sur la biologie du vieillissement.
nav: true
nav_order: 2
---

La newsletter de la SFBVie présente l'actualité de la société et de la recherche sur la biologie du vieillissement : publications récentes, essais cliniques en gérosciences, appels à projets, offres et congrès. Elle est rédigée en anglais, avec un résumé en français.

Vous souhaitez y faire paraître une offre de thèse ou de post-doc, un appel à collaboration ou une annonce ? Écrivez-nous à [contact@sfbvie.fr](mailto:contact@sfbvie.fr).

### Tous les numéros

- **Décembre 2026** · [SFBVie Research & Community Bulletin]({{ '/newsletter/2026-12/' | relative_url }}) (8 décembre 2026) : réunion annuelle SFBVie/AGEMED, enquête auprès de la communauté, essais cliniques ciblant les marqueurs du vieillissement, appels à projets.

### Dernier numéro

{% comment %} Latest issue = the last newsletter/YYYY-MM/index.html in sort order; it is shown inline below. {% endcomment %}
{% assign nl_issues = site.static_files | where_exp: "f", "f.path contains '/newsletter/'" | where_exp: "f", "f.name == 'index.html'" | map: "path" | sort %}
{% assign nl_latest = nl_issues | last | remove: "index.html" %}

<div class="newsletter-latest">
  <p><a href="{{ nl_latest | relative_url }}">Ouvrir ce numéro dans une page séparée</a> (pour l'imprimer ou le partager).</p>
  <iframe id="newsletter-frame" src="{{ nl_latest | relative_url }}" title="Dernier numéro de la newsletter SFBVie" style="width: 100%; height: 80vh; border: 1px solid #ddd; border-radius: 6px; background: white;"></iframe>
</div>

<script>
  (function () {
    var frame = document.getElementById("newsletter-frame");
    function fit() {
      var doc = frame.contentDocument;
      if (doc && doc.body) frame.style.height = doc.documentElement.scrollHeight + "px";
    }
    frame.addEventListener("load", function () {
      var doc = frame.contentDocument;
      if (!doc) return;
      // Embedded view: no back link, contents list on top instead of a sticky side column.
      var css = doc.createElement("style");
      css.textContent =
        ".backlink,.skip{display:none!important}" +
        ".layout{display:block;padding:1rem}" +
        ".toc{position:static;max-height:none;margin-bottom:1rem}" +
        ".toc ul{columns:2;column-gap:1.5rem}.toc li{break-inside:avoid}";
      doc.head.appendChild(css);
      // Links leave the frame; in-issue anchors scroll this page instead.
      doc.querySelectorAll("a[href]").forEach(function (a) {
        var href = a.getAttribute("href");
        if (href.charAt(0) === "#") {
          a.addEventListener("click", function (e) {
            var el = doc.getElementById(href.slice(1));
            if (!el) return;
            e.preventDefault();
            var y = frame.getBoundingClientRect().top + el.getBoundingClientRect().top + window.scrollY - 110;
            window.scrollTo({ top: y, behavior: "smooth" });
          });
        } else if (!a.target) {
          a.target = "_top";
        }
      });
      fit();
      if (window.ResizeObserver) new ResizeObserver(fit).observe(doc.body);
      window.addEventListener("resize", fit);
    });
  })();
</script>
