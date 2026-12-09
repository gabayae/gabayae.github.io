---
layout: page
permalink: /en/publications/
title: publications
description: Publications by Dr. Yaé Ulrich Gaba — fixed-point theory, asymmetric topology, geometric and topological machine learning, applied AI. Includes the co-authored book *The Shape of Data* (No Starch Press). Grouped by category in reverse chronological order.
nav: true
nav_order: 2
lang: en
---

<div class="publications">

<!-- Google Scholar Link (live metrics on Scholar itself) -->
<div class="scholar-stats-banner">
  <a href="https://scholar.google.com/citations?user=UTszjV4AAAAJ&hl=en" target="_blank">
    <i class="fa-brands fa-google-scholar"></i> Google Scholar
  </a>
  <span class="stat">h-index <strong>12</strong></span>
  <span class="divider">&middot;</span>
  <span class="stat"><strong>584+</strong> citations</span>
  <span class="divider">&middot;</span>
  <span class="stat"><strong>18+</strong> peer-reviewed papers</span>
</div>

<h2 class="pub-section-header"><i class="fa-solid fa-star"></i> Selected Publications</h2>

<ol class="selected-papers">
  <li>
    Gaba, Y.U., &amp; K&uuml;nzi, H.P.A. (2016). <a href="https://doi.org/10.1016/j.topol.2016.01.028" target="_blank"><strong>Partially ordered metric spaces produced by T&#x2080;-quasi-metrics.</strong></a> <em>Topology and its Applications</em>, 202, 366&ndash;383.
  </li>
  <li>
    Gaba, Y.U. (2017). <a href="https://doi.org/10.1016/j.jmaa.2017.05.062" target="_blank"><strong>Fixed point theorems in G-metric spaces.</strong></a> <em>Journal of Mathematical Analysis and Applications</em>, 455(1), 528&ndash;537.
  </li>
  <li>
    Gaba, Y.U., &amp; K&uuml;nzi, H.P.A. (2015). <a href="https://doi.org/10.1016/j.topol.2015.06.002" target="_blank"><strong>Splitting metrics by T&#x2080;-quasi-metrics.</strong></a> <em>Topology and its Applications</em>, 193, 84&ndash;96.
  </li>
  <li>
    Gaba, Y.U., Karap&#x131;nar, E., Petru&#x15F;el, A., &amp; Radenovi&#x107;, S. (2019). <a href="https://doi.org/10.3390/axioms9040141" target="_blank"><strong>New results on start-points for multi-valued maps.</strong></a> <em>Axioms</em>, 9(4), 141.
  </li>
  <li>
    Gaba, Y.U., Aphane, M., &amp; Aydi, H. (2021). <a href="https://doi.org/10.1155/2021/5562651" target="_blank"><strong>(&alpha;, b<sub>k</sub>)-contractions in bipolar metric spaces.</strong></a> <em>Journal of Mathematics</em>, 2021.
  </li>
  <li>
    Gaba, Y.U. (2017). <a href="https://doi.org/10.2989/16073606.2016.1260068" target="_blank"><strong>Metric type spaces and &lambda;-sequences.</strong></a> <em>Quaestiones Mathematicae</em>, 40(1), 49&ndash;55.
  </li>
  <li>
    Agyingi, C.A., &amp; Gaba, Y.U. (2019). <a href="https://doi.org/10.1007/s13370-019-00656-5" target="_blank"><strong>Hyperconvexity in quasi-metric spaces.</strong></a> <em>Afrika Matematika</em>, 30, 399&ndash;412.
  </li>
  <li>
    Gaba, Y.U., Aphane, M., &amp; Sihag, V. (2021). <a href="https://doi.org/10.1155/2021/4846877" target="_blank"><strong>On two Banach-type fixed points in bipolar metric spaces.</strong></a> <em>Abstract and Applied Analysis</em>, 2021.
  </li>
</ol>

<p class="pub-full-link"><i class="fa-brands fa-orcid"></i> <a href="https://orcid.org/0000-0001-8128-9704" target="_blank">View full publication list on ORCID</a></p>

<p class="pub-full-link"><i class="ai ai-scopus"></i> <a href="https://www.scopus.com/authid/detail.uri?authorId=56242613600" target="_blank">Scopus Author ID: 56242613600</a> &nbsp;&middot;&nbsp; <i class="ai ai-researcherid"></i> <a href="https://www.webofscience.com/wos/author/record/Y-2983-2019" target="_blank">Web of Science ResearcherID: Y-2983-2019</a></p>

<div class="arxiv-section">
  <a href="https://arxiv.org/a/gaba_y_1.html" target="_blank" class="arxiv-logo-link">
    <img src="https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-one-color-white.svg" alt="arXiv" class="arxiv-logo"> View all preprints on arXiv
  </a>
</div>

<h2 class="pub-section-header"><i class="fa-solid fa-book"></i> Full Bibliography</h2>

{% include bib_search.liquid %}

<div class="pub-filters" id="pubFilters" aria-label="Publication filters">
  <div class="filter-row">
    <span class="filter-label">Year</span>
    <div class="filter-btns" id="yearFilters">
      <button type="button" class="pub-filter-btn active" data-value="all">All</button>
    </div>
  </div>
  <div class="filter-row">
    <span class="filter-label">Topic</span>
    <div class="filter-btns" id="topicFilters">
      <button type="button" class="pub-filter-btn active" data-value="all">All</button>
    </div>
  </div>
  <div class="pub-filter-status">
    <span id="pubCount">…</span>
    <button type="button" id="pubReset" class="pub-filter-reset" hidden>reset</button>
  </div>
</div>

{% bibliography %}

<style>
/* Publication filters (year + topic) ========================= */
.pub-filters {
  margin: 1.2rem 0 1.6rem;
  padding: 1rem 1.3rem 0.9rem;
  background: var(--global-code-bg-color);
  border-left: 3px solid var(--global-hover-color);
  border-radius: 0 6px 6px 0;
}
.pub-filters .filter-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.6rem;
  margin-bottom: 0.55rem;
}
.pub-filters .filter-label {
  font-family: var(--global-mono-font-family), 'IBM Plex Mono', monospace;
  font-size: 0.7rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--global-text-color-light);
  min-width: 56px;
  flex-shrink: 0;
  padding-top: 0.15rem;
}
.pub-filters .filter-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}
.pub-filter-btn {
  font-size: 0.78rem;
  font-weight: 500;
  padding: 0.28rem 0.72rem;
  border-radius: 100px;
  border: 1px solid var(--global-divider-color);
  background: transparent;
  color: var(--global-text-color);
  cursor: pointer;
  transition: border-color 0.15s, background 0.15s, color 0.15s;
  white-space: nowrap;
  font-family: inherit;
}
.pub-filter-btn:hover {
  border-color: var(--global-hover-color);
  color: var(--global-hover-color);
}
.pub-filter-btn.active {
  background: var(--global-hover-color);
  border-color: var(--global-hover-color);
  color: #fff;
}
.pub-filter-status {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 0.45rem;
  padding-top: 0.5rem;
  border-top: 1px dotted var(--global-divider-color);
  font-family: var(--global-mono-font-family), 'IBM Plex Mono', monospace;
  font-size: 0.72rem;
  color: var(--global-text-color-light);
}
.pub-filter-reset {
  background: transparent;
  border: none;
  color: var(--global-hover-color);
  cursor: pointer;
  text-decoration: underline;
  font-family: inherit;
  font-size: 0.72rem;
  padding: 0;
}
.pub-filter-reset:hover { color: var(--global-text-color); }
li.pub-hidden, h2.pub-hidden { display: none; }
</style>

<script>
(function() {
  // Map arXiv primaryClass → human-readable topic group
  var topicGroups = {
    'Topology & FPT':      ['math.GN', 'math.AT', 'math.GT', 'math.CT'],
    'Analysis':            ['math.FA', 'math.CA', 'math.AP', 'math.OA', 'math.NA'],
    'Geometry':            ['math.DG', 'math.MG', 'math.SG', 'math.AG'],
    'Algebra & Logic':     ['math.RA', 'math.AC', 'math.RT', 'math.LO', 'math.NT'],
    'Optimization':        ['math.OC'],
    'Probability & Stats': ['math.PR', 'math.ST', 'stat.ME', 'stat.AP', 'stat.TH'],
    'Machine Learning':    ['cs.LG', 'stat.ML', 'cs.NE', 'cs.CV'],
    'AI & Applications':   ['cs.AI', 'cs.CL', 'cs.CY', 'cs.CR', 'cs.IR']
  };
  function mapTopic(pc) {
    if (!pc) return 'Other';
    if (pc.indexOf('q-fin.') === 0 || pc.indexOf('econ.') === 0) return 'Finance & Econ';
    for (var g in topicGroups) {
      if (topicGroups[g].indexOf(pc) !== -1) return g;
    }
    return 'Other';
  }

  // Collect entries: for each year h2, read the sibling(s) <ol class="bibliography"> and its <li>s
  var entries = [];
  var yearHeaders = Array.prototype.slice.call(document.querySelectorAll('h2.bibliography'));
  yearHeaders.forEach(function(h2) {
    var year = (h2.textContent || '').trim();
    var next = h2.nextElementSibling;
    while (next && next.tagName === 'OL' && next.classList.contains('bibliography')) {
      Array.prototype.slice.call(next.children).forEach(function(li) {
        if (li.tagName !== 'LI') return;
        // Parse primaryclass out of the embedded bibtex code block
        var bib = li.querySelector('.bibtex pre, .bibtex code');
        var pc = '';
        if (bib) {
          var m = (bib.textContent || '').match(/primaryclass\s*=\s*\{([^}]+)\}/i);
          if (m) pc = m[1].trim();
        }
        var topic = mapTopic(pc);
        li.setAttribute('data-year', year);
        li.setAttribute('data-topic', topic);
        if (pc) li.setAttribute('data-primaryclass', pc);
        entries.push({ li: li, year: year, topic: topic });
      });
      next = next.nextElementSibling;
    }
  });

  if (!entries.length) return;

  // Build year + topic filter buttons
  var yearFilters = document.getElementById('yearFilters');
  var topicFilters = document.getElementById('topicFilters');
  var reset = document.getElementById('pubReset');
  var counter = document.getElementById('pubCount');

  function uniq(arr) {
    var seen = {}; var out = [];
    arr.forEach(function(x) { if (!seen[x]) { seen[x] = true; out.push(x); } });
    return out;
  }
  var years = uniq(entries.map(function(e) { return e.year; })).sort().reverse();
  var topicPreferred = ['Topology & FPT','Analysis','Geometry','Algebra & Logic','Optimization','Probability & Stats','Machine Learning','AI & Applications','Finance & Econ','Other'];
  var topicsRaw = uniq(entries.map(function(e) { return e.topic; }));
  topicsRaw.sort(function(a, b) {
    var ia = topicPreferred.indexOf(a), ib = topicPreferred.indexOf(b);
    if (ia === -1) ia = 999; if (ib === -1) ib = 999;
    return ia - ib;
  });

  function countBy(key, value) {
    return entries.filter(function(e) { return e[key] === value; }).length;
  }

  function makeBtn(text, value) {
    var b = document.createElement('button');
    b.type = 'button';
    b.className = 'pub-filter-btn';
    b.setAttribute('data-value', value);
    b.textContent = text;
    return b;
  }

  years.forEach(function(y) { yearFilters.appendChild(makeBtn(y + ' (' + countBy('year', y) + ')', y)); });
  topicsRaw.forEach(function(t) { topicFilters.appendChild(makeBtn(t + ' (' + countBy('topic', t) + ')', t)); });

  var activeYear = 'all';
  var activeTopic = 'all';

  function update() {
    var visible = 0;
    entries.forEach(function(e) {
      var yearOK = activeYear === 'all' || activeYear === e.year;
      var topicOK = activeTopic === 'all' || activeTopic === e.topic;
      var show = yearOK && topicOK;
      e.li.classList.toggle('pub-hidden', !show);
      if (show) visible++;
    });
    // Hide empty year sections
    yearHeaders.forEach(function(h2) {
      var year = (h2.textContent || '').trim();
      var yearOK = activeYear === 'all' || activeYear === year;
      var any = entries.some(function(e) { return e.year === year && !e.li.classList.contains('pub-hidden'); });
      h2.classList.toggle('pub-hidden', !(yearOK && any));
    });
    counter.textContent = visible + ' publication' + (visible === 1 ? '' : 's') + ' shown';
    reset.hidden = (activeYear === 'all' && activeTopic === 'all');
  }

  function setActive(container, btn) {
    Array.prototype.slice.call(container.querySelectorAll('.pub-filter-btn')).forEach(function(b) { b.classList.remove('active'); });
    btn.classList.add('active');
  }

  yearFilters.addEventListener('click', function(ev) {
    var b = ev.target.closest('.pub-filter-btn');
    if (!b) return;
    setActive(yearFilters, b);
    activeYear = b.getAttribute('data-value');
    update();
  });
  topicFilters.addEventListener('click', function(ev) {
    var b = ev.target.closest('.pub-filter-btn');
    if (!b) return;
    setActive(topicFilters, b);
    activeTopic = b.getAttribute('data-value');
    update();
  });
  reset.addEventListener('click', function() {
    activeYear = 'all'; activeTopic = 'all';
    setActive(yearFilters, yearFilters.querySelector('[data-value="all"]'));
    setActive(topicFilters, topicFilters.querySelector('[data-value="all"]'));
    update();
  });

  update();
})();
</script>

</div>
