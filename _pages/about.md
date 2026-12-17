---
permalink: /
title: "Gabriel Asael Tarigan, S.Kom., M.Kom."
seo_title: "Gabriel Asael Tarigan | Artificial Intelligence & Computer Science Lecturer"
description: "Gabriel Asael Tarigan is a computer science lecturer and researcher at BINUS University, teaching in the Artificial Intelligence (AI) Program, School of Computer Science. He works on applied machine learning, ML systems and MLOps, and designed the AI curriculum. He has taught at BINUS University since 2025."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="hp-hero">
  <div class="hp-hero__actions">
    <a class="hp-btn hp-btn--solid" href="{{ '/publications/' | relative_url }}">Explore research &rarr;</a>
    <a class="hp-btn" href="{{ '/portfolio/' | relative_url }}">Live demos &amp; code &rarr;</a>
  </div>
  <ul class="hp-facts">
    <li><span class="hp-facts__k">M.Kom.</span> GPA 3.95 &middot; Summa Cum Laude</li>
    <li><span class="hp-facts__k">S.Kom.</span> Best Graduate</li>
    <li><span class="hp-facts__k">Peer reviewer</span> EMACS Journal</li>
    <li><span class="hp-facts__k">Published</span> IEEE &amp; journal papers</li>
  </ul>
</div>

I started teaching before it was ever a job. Sunday school classes on the weekends, private tutoring after school, and the honest reason I kept at it is that teaching turned out to be how I learned things myself. There's no feeling like watching someone finally grow. That same feeling still runs everything I do now.

Today I'm a computer science lecturer at [BINUS University](https://www.binus.ac.id), where I have taught since 2025. I serve as a [Lecturer Specialist](https://socs.binus.ac.id/artificial-intelligence/people/gabriel-asael-tarigan-s-kom-m-kom/) in the Artificial Intelligence (AI) Program, School of Computer Science. I design the program's core AI/ML curriculum and build the systems that run it: competition platforms, automated evaluation portals, interactive tools students can tinker with. I also mentor student teams and national competition squads.

Before I joined the faculty I was selected for Google & GoTo's Bangkit Academy Machine Learning Cohort in 2022, from more than 63,000 applicants, and I hold BINUS's Faculty Development Program (FDP) scholarship, which funded my master's degree in full.

<ul class="role-chips">
<li>Lecturer Specialist, AI Program, School of Computer Science</li>
<li>Curriculum author, AI Program</li>
<li>Coordinator, ARISE &amp; AIPLEX national competitions</li>
<li>Peer reviewer, EMACS Journal</li>
<li>Session chair, ICCSCI</li>
<li>CIPHER 2026 AI Hive coordinator</li>
</ul>

<h2 class="cv-section">What I'm working on</h2>

<div class="hp-grid">
{% for item in site.data.cv_highlights %}
  <article class="cv-feature">
    <div class="cv-feature__meta">
      <span class="cv-feature__venue">{{ item.venue }}</span>
      {% if item.status %}<span class="cv-badge">{{ item.status }}</span>{% endif %}
      <span class="cv-feature__tags">{{ item.tags }}</span>
    </div>
    <h3 class="cv-feature__title"><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h3>
    <p class="cv-feature__note">{{ item.note }}</p>
  </article>
{% endfor %}
</div>

<p class="hp-more"><a href="{{ '/cv/' | relative_url }}">Full CV and publication list &rarr;</a></p>

<h2 class="cv-section">Things I build</h2>

<div class="hp-grid hp-grid--systems">
{% for item in site.data.home_systems %}
  <article class="hp-system">
    <div class="hp-system__tag">{{ item.tag }}</div>
    <h3 class="hp-system__name"><a href="{{ item.url | relative_url }}">{{ item.name }}</a></h3>
    {% if item.problem %}
    <dl class="hp-case">
      <div><dt>Problem</dt><dd>{{ item.problem }}</dd></div>
      <div><dt>Approach</dt><dd>{{ item.approach }}</dd></div>
      <div><dt>Outcome</dt><dd>{{ item.outcome }}</dd></div>
    </dl>
    {% else %}
    <p class="hp-system__desc">{{ item.description }}</p>
    {% endif %}
    <span class="hp-system__link"><a href="{{ item.url | relative_url }}">{{ item.link_label }} &rarr;</a></span>
  </article>
{% endfor %}
</div>

<h2 class="cv-section">Currently building</h2>

<div class="hp-now" id="hp-now"><p class="hp-now__week">Loading the latest build diary entries&hellip;</p></div>
<script>
(function () {
  var host = document.getElementById('hp-now');
  if (!host || !window.fetch) return;
  var API = 'https://api.github.com/repos/asaeltarigan/build-diary/contents/entries';
  var DIARY = 'https://github.com/asaeltarigan/build-diary';
  function esc(s) { var e = document.createElement('span'); e.textContent = s; return e.innerHTML; }
  function fmtDate(name) {
    var d = new Date(name.replace('.md', '') + 'T00:00:00');
    return d.toLocaleDateString('en-GB', { day: 'numeric', month: 'short', year: 'numeric' });
  }
  function bulletsOf(text) {
    var m = text.match(/## What we built together\n([\s\S]*?)(?:\n## |$)/);
    if (!m) return [];
    return m[1].split('\n').filter(function (l) { return l.indexOf('- ') === 0; })
      .map(function (l) { return l.slice(2).trim(); });
  }
  fetch(API, { headers: { Accept: 'application/vnd.github+json' } })
    .then(function (r) { if (!r.ok) throw new Error('api'); return r.json(); })
    .then(function (items) {
      if (!Array.isArray(items)) throw new Error('shape');
      var files = items.filter(function (f) { return /^\d{4}-\d{2}-\d{2}\.md$/.test(f.name); })
        .sort(function (a, b) { return a.name < b.name ? 1 : -1; }).slice(0, 3);
      return Promise.all(files.map(function (f) {
        return fetch(f.download_url).then(function (r) { return r.text(); })
          .then(function (t) { return { name: f.name, text: t }; });
      }));
    })
    .then(function (entries) {
      var weeks = [], prev = null;
      entries.forEach(function (e) {
        var b = bulletsOf(e.text);
        if (!b.length) return;
        var sig = b.join('|');
        if (sig === prev) return;
        prev = sig;
        weeks.push({ date: e.name.replace('.md', ''), items: b.slice(0, 4) });
      });
      if (!weeks.length) throw new Error('empty');
      host.innerHTML = weeks.slice(0, 2).map(function (w) {
        return '<p class="hp-now__week"><strong>Week of ' + fmtDate(w.date) + '</strong> &middot; ' +
          '<a href="' + DIARY + '">build diary &rarr;</a></p>' +
          '<ul class="hp-now__list">' + w.items.map(function (x) { return '<li>' + esc(x) + '</li>'; }).join('') + '</ul>';
      }).join('');
    })
    .catch(function () {
      host.innerHTML = '<p class="hp-now__week"><a href="' + DIARY + '">See what shipped this week in the build diary &rarr;</a></p>';
    });
})();
</script>

<h2 class="cv-section">Industrial Instructor</h2>

<p>Alongside BINUS, I teach in PT Bank Central Asia Tbk's information technology degree program.</p>

<div class="bca-card">
  <div class="bca-card__head">
    <span class="bca-card__co">PT Bank Central Asia Tbk (BCA)</span>
    <h3 class="bca-card__role">Program Pendidikan Teknik Informatika (PPTI)</h3>
    <span class="bca-card__when">2025 &ndash; 2026</span>
  </div>
  <ul class="bca-list">
    <li><strong>Data Structures</strong><span>Taught in C, as an advancement of BINUS's Algorithm and Programming course.</span></li>
    <li><strong>Artificial Intelligence</strong><span>Full-semester course in the program's information technology curriculum.</span></li>
  </ul>
</div>

<h2 class="cv-section">Research interests</h2>

<ul class="hp-interests">
<li><strong>Natural language processing</strong> Indonesian low-resource text, hoax and misinformation detection, evidence retrieval</li>
<li><strong>Large language models</strong> prompt and framing robustness, domain adaptation, clinical and mental-health text</li>
<li><strong>Retrieval-augmented generation</strong> hybrid retrieval, evidence grounding, claim verification</li>
<li><strong>LLM evaluation and uncertainty</strong> calibration, faithfulness, attribution, large-scale benchmarking</li>
<li><strong>Multimodal and agentic models</strong> vision-language engagement analysis, tool-using agents, LLM-assisted software engineering</li>
<li><strong>NLP for education</strong> automated assessment and feedback, learning analytics, LLM tutoring</li>
</ul>

<h2 class="cv-section">Where to find the work</h2>

<p class="hp-links">
<a href="{{ '/publications/' | relative_url }}">Publications</a>
<a href="{{ '/cv/' | relative_url }}">CV</a>
<a href="{{ site.author.googlescholar }}">Google Scholar</a>
<a href="https://www.researchgate.net/profile/Gabriel-Asael-Tarigan">ResearchGate</a>
<a href="{{ site.author.orcid }}">ORCID</a>
<a href="https://github.com/asaeltarigan">GitHub</a>
<a href="https://www.linkedin.com/in/gabrielasael">LinkedIn</a>
<a href="{{ site.author.medium }}">Medium</a>
</p>
