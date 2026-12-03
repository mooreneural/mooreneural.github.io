---
layout: page
permalink: /contributions/
title: contributions
description: open-source contributions to scientific software projects
nav: true
nav_order: 1
---

<style>
.contrib-list {
  margin-top: 1.5rem;
}

.contrib-item {
  display: flex;
  gap: 1.2rem;
  padding: 1.2rem 0;
  border-bottom: 1px solid var(--global-divider-color);
  align-items: flex-start;
}

.contrib-item:last-child {
  border-bottom: none;
}

.contrib-meta {
  min-width: 90px;
  text-align: right;
  flex-shrink: 0;
}

.contrib-date {
  font-size: 0.78rem;
  color: var(--global-text-color-light);
  font-family: monospace;
}

.contrib-status {
  display: inline-block;
  margin-top: 0.3rem;
  font-size: 0.65rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 0.15rem 0.4rem;
  border-radius: 3px;
  background: #e8f5e9;
  color: #2e7d32;
  border: 1px solid #a5d6a7;
}

html[data-theme='dark'] .contrib-status {
  background: #1b3a1f;
  color: #81c784;
  border-color: #388e3c;
}

.contrib-status-review {
  display: inline-block;
  margin-top: 0.3rem;
  font-size: 0.65rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  padding: 0.15rem 0.4rem;
  border-radius: 3px;
  background: #e3f2fd;
  color: #1565c0;
  border: 1px solid #90caf9;
}

html[data-theme='dark'] .contrib-status-review {
  background: #0d2137;
  color: #64b5f6;
  border-color: #1565c0;
}

.contrib-body {
  flex: 1;
}

.contrib-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--global-text-color);
  margin-bottom: 0.2rem;
  line-height: 1.3;
}

.contrib-title a {
  color: inherit;
  text-decoration: none;
}

.contrib-title a:hover {
  text-decoration: underline;
}

.contrib-repo {
  font-size: 0.78rem;
  color: var(--global-text-color-light);
  margin-bottom: 0.45rem;
}

.contrib-repo a {
  color: var(--global-text-color-light);
  text-decoration: none;
  font-family: monospace;
}

.contrib-repo a:hover {
  color: var(--global-text-color);
  text-decoration: underline;
}

.contrib-company {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  font-size: 0.73rem;
  color: var(--global-text-color-light);
  text-decoration: none;
  margin-left: 0.5rem;
}

.contrib-company:hover {
  color: var(--global-text-color);
  text-decoration: underline;
}

.contrib-desc {
  font-size: 0.85rem;
  color: var(--global-text-color);
  line-height: 1.55;
  margin: 0;
}

.contrib-stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 0.6rem;
  margin-top: 1.2rem;
}

.contrib-tile {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  gap: 0.35rem;
  min-width: 0;
  padding: 0.6rem 0.75rem;
  border: 1px solid var(--global-divider-color);
  border-radius: 6px;
  background: var(--global-bg-color);
  color: var(--global-text-color);
  text-align: left;
  font: inherit;
  transition: border-color 0.15s, transform 0.15s, box-shadow 0.15s;
}

button.contrib-tile {
  cursor: pointer;
}

button.contrib-tile:hover {
  border-color: var(--global-theme-color);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

button.contrib-tile:focus-visible {
  outline: 2px solid var(--global-theme-color);
  outline-offset: 2px;
}

button.contrib-tile.is-active {
  border-color: var(--global-theme-color);
  box-shadow: inset 0 0 0 1px var(--global-theme-color);
}

.contrib-tile-total {
  background: var(--global-theme-color);
  border-color: var(--global-theme-color);
  color: #fff;
}

.contrib-tile-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.4rem;
}

.contrib-tile-logo {
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  border-radius: 5px;
  object-fit: contain;
  background: #fff;
  border: 1px solid var(--global-divider-color);
}

.contrib-tile-count {
  font-size: 1.9rem;
  font-weight: 700;
  line-height: 1;
  font-variant-numeric: tabular-nums;
}

.contrib-tile-name {
  font-size: 0.8rem;
  font-weight: 600;
  line-height: 1.2;
}

.contrib-tile-repos {
  font-size: 0.66rem;
  font-family: monospace;
  color: var(--global-text-color-light);
  line-height: 1.3;
  margin-top: 0.2rem;
  overflow-wrap: anywhere;
}

.contrib-tile-total .contrib-tile-repos {
  color: rgba(255, 255, 255, 0.85);
}

.contrib-filter-note {
  font-size: 0.75rem;
  color: var(--global-text-color-light);
  margin-top: 0.6rem;
  min-height: 1.1em;
}

.contrib-filter-note button {
  background: none;
  border: none;
  padding: 0;
  font: inherit;
  color: var(--global-theme-color);
  cursor: pointer;
  text-decoration: underline;
}

.contrib-item.is-hidden {
  display: none;
}

/* Contribution type tags: one color per type, in each entry and in the filter row */
.contrib-tags {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.25rem;
  margin-top: 0.35rem;
}

.contrib-tag {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  font: inherit;
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  white-space: nowrap;
  padding: 0.12rem 0.4rem;
  border-radius: 3px;
  color: var(--tag);
  background: color-mix(in srgb, var(--tag) 9%, transparent);
  border: 1px solid color-mix(in srgb, var(--tag) 40%, transparent);
}

.contrib-tag[data-tag='bug'] { --tag: #c62828; }
.contrib-tag[data-tag='perf'] { --tag: #6a1b9a; }
.contrib-tag[data-tag='correctness'] { --tag: #00796b; }
.contrib-tag[data-tag='validation'] { --tag: #ad6800; }
.contrib-tag[data-tag='errors'] { --tag: #d84315; }
.contrib-tag[data-tag='compat'] { --tag: #1565c0; }
.contrib-tag[data-tag='docs'] { --tag: #455a64; }
.contrib-tag[data-tag='tests'] { --tag: #2e7d32; }
.contrib-tag[data-tag='cleanup'] { --tag: #6d4c41; }

html[data-theme='dark'] .contrib-tag[data-tag='bug'] { --tag: #ef9a9a; }
html[data-theme='dark'] .contrib-tag[data-tag='perf'] { --tag: #ce93d8; }
html[data-theme='dark'] .contrib-tag[data-tag='correctness'] { --tag: #80cbc4; }
html[data-theme='dark'] .contrib-tag[data-tag='validation'] { --tag: #ffd54f; }
html[data-theme='dark'] .contrib-tag[data-tag='errors'] { --tag: #ffab91; }
html[data-theme='dark'] .contrib-tag[data-tag='compat'] { --tag: #90caf9; }
html[data-theme='dark'] .contrib-tag[data-tag='docs'] { --tag: #b0bec5; }
html[data-theme='dark'] .contrib-tag[data-tag='tests'] { --tag: #a5d6a7; }
html[data-theme='dark'] .contrib-tag[data-tag='cleanup'] { --tag: #bcaaa4; }

button.contrib-tag {
  cursor: pointer;
  transition: background 0.15s;
}

button.contrib-tag:hover,
button.contrib-tag.is-active {
  background: color-mix(in srgb, var(--tag) 20%, transparent);
}

button.contrib-tag.is-active {
  box-shadow: inset 0 0 0 1px var(--tag);
}

button.contrib-tag:focus-visible {
  outline: 2px solid var(--tag);
  outline-offset: 1px;
}

.contrib-types {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  margin-top: 0.6rem;
}

.contrib-types .contrib-tag {
  font-size: 0.72rem;
  padding: 0.2rem 0.5rem;
}

.contrib-tag-count {
  font-variant-numeric: tabular-nums;
  opacity: 0.75;
}
</style>

<div class="contrib-stats" id="contrib-stats" aria-label="Merged contributions by organization"></div>
<div class="contrib-types" id="contrib-types" aria-label="Filter by contribution type"></div>
<div class="contrib-filter-note" id="contrib-filter-note" aria-live="polite"></div>

<div class="contrib-list">

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Dec 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="validation">Validation</span><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/1008" target="_blank" rel="noopener noreferrer">
          Gate model-evaluation result tables on each run's date and scope
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        ClawBio's rules say never to publish a benchmark figure without its date and scope, and its model-evaluation
        plan will publish tables of model runs. Built the results layer for that: a summary format for one run (date,
        commit, task-set hash, scope, model, settings, tokens, cost, hardware) with a validator that names every
        problem, and a table renderer that refuses to print any run whose summary is incomplete, so a figure can't
        appear without its date and scope. The validator also refuses hardware fields that look like file paths,
        network shares or <code>user@host</code>, rejects NaN and infinity, and sorts rows so the table doesn't
        depend on input order. Ships no results and adds no dependency. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/8d3ffd1722e0921ac9558ce5b65a5fa96fc0b330" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">8d3ffd1</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/914" target="_blank" rel="noopener noreferrer">
          Write proteomics-clock's text outputs as UTF-8 with LF line endings
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Follow-up to the review of my cache fix (#802). The skill still wrote its report, metadata and reproducibility files in the locale encoding, so on Windows a character outside cp1252 in the input or output path crashed the run after the analysis had finished, leaving an empty file and no reproducibility bundle. Those writes and the cache's checksum sidecar now go through the repository's UTF-8, LF-only writer. That also makes the Windows <code>checksums.sha256</code> verify with <code>sha256sum -c</code>, which failed on every line before. Predictions, tables and figures are unchanged. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/07b7d0a3beab016913798559d523ee9e6036a43f" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">07b7d0a</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="tests">Tests</span><span class="contrib-tag" data-tag="compat">Compatibility</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/915" target="_blank" rel="noopener noreferrer">
          Read repository text files as UTF-8 in the repo-level tests
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        43 reads in the repository's tests decoded UTF-8 files such as <code>skills/catalog.json</code> and the README with the locale encoding. On Windows, 11 tests failed with a <code>UnicodeDecodeError</code> before checking anything, and others silently read garbled text; CI runs only on Linux with a UTF-8 locale, so it never saw this. Each read now names UTF-8, with no assertion changes, and the PR maps the remaining locale-dependent reads and two failures in skill code for follow-ups. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/26049400cf9d234f58054c97b11ac9a656daf697" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">2604940</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="docs">Docs</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/916" target="_blank" rel="noopener noreferrer">
          Run the demo in /analyse when the user has no file
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        The <code>/analyse</code> command told the agent to ask for a data file, while the repository's agent instructions say to run the demo instead when the user has none, so an agent loading both got two rules that disagreed. The command now uses the user's file if there is one and otherwise runs the skill's demo with <code>--output</code>, so a report is actually written. The PR also lists three catalog demo commands that don't run, for follow-ups. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/2d303d8875a46959a734816ddf57781953ec84f7" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">2d303d8</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/892" target="_blank" rel="noopener noreferrer">
          Read skills/catalog.json as UTF-8 in the shared demo runner
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        The shared demo runner read the skill catalog in the locale encoding, but the catalog is UTF-8 and holds non-ASCII text, including Chinese trigger keywords. On Windows every demo was reported as failed before it started, and all 22 demo snapshot tests raised errors; CI on Linux never saw it. The read now names UTF-8, with a test that runs the demo runner under an ASCII locale and fails on main on both Linux and Windows. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/7bf2b915f75d12a707ca6030961680b93bc3b4a1" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">7bf2b91</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/826" target="_blank" rel="noopener noreferrer">
          Cover the shared ClawBio writers in organ-aging-studio's encoding test
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Follow-up to the review of my UTF-8 fix (#803). Its test turned a missing file encoding into an error only
        for the skill's own script, so an unencoded write in the shared <code>clawbio</code> reproducibility writers
        the demo also calls would have passed. The test now starts the CLI through a short runner whose warning
        filter is a regular expression covering the script and every <code>clawbio</code> module, which
        <code>-W</code> on the command line cannot express. The widened test passes on main, confirming those writers
        were already safe, and the PR maps 27 other locale-dependent text reads and writes in <code>clawbio/</code>
        for separate fixes, one of which fails on Windows today. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/88bc485a395c802ba4703b943db06e5fc2065d4a" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">88bc485</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/827" target="_blank" rel="noopener noreferrer">
          Test blank lines between proteomics-clock's fold rows
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Follow-up to the review of my cache fix (#802), which noted that removing its blank-line filter left all 17
        existing tests passing. Added a Hypothesis property that inserts blank lines after the header, between fold
        rows or at the end, with LF or CRLF endings, and checks that each fold still returns its own coefficients
        and that a fold past the last raises the fold-count error. Also let the file's property tests run on their
        own: run alone, they paid for importing pandas and matplotlib on their first example and missed
        Hypothesis's 200 ms deadline. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/b638c0ff2ca46251b72ab81efcf2d65fa48c8300" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">b638c0f</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/802" target="_blank" rel="noopener noreferrer">
          Cache proteomics-clock downloads byte for byte and reject empty folds
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Found that <code>proteomics-clock</code> cached its organ-aging coefficient files in text mode. 42 of the 46
        files use CRLF line endings, which Windows wrote back as CR CR LF, and the checksum was computed after that
        write, so the damaged cache passed its own check. Every cached run then saw a blank row after each fold:
        <code>--fold 1</code> silently left the organ with no coefficients and <code>--fold 2</code> silently used
        fold 1's, so only the first run was right, for 21 of 23 organs. The cache now stores and hashes the exact
        bytes served, blank lines are no longer counted as folds, and an empty fold raises an error naming the file
        instead of predicting NaN. Caches damaged by earlier runs parse correctly without being cleared. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/049d61d6c157eb1a5182d3d44335c9285886f928" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">049d61d</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Nov 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/803" target="_blank" rel="noopener noreferrer">
          Write organ-aging-studio's report as UTF-8, not the locale encoding
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        <code>organ-aging-studio</code> wrote <code>report.md</code> in the locale encoding, and the report's formula
        contains <code>&Sigma;</code>, which neither Windows' cp1252 nor the ASCII C locale can encode. Every run on
        those locales crashed with a <code>UnicodeEncodeError</code>, left an empty report and wrote no
        reproducibility bundle. The report and <code>result.json</code> are now written as UTF-8, and the CLI escapes
        symbols such as &#10003; and &rarr; that a redirected console can't show instead of crashing on its last line.
        Predicted ages are unchanged. Verified on Windows and on Linux with a forced non-UTF-8 locale. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/c181ba9d87b1a1958f29826b8c8cc39d846a6e5b" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">c181ba9</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Oct 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/770" target="_blank" rel="noopener noreferrer">
          Fix --jax_backend=cpu on machines where JAX can see an NVIDIA GPU
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Found that <code>--jax_backend=cpu</code> crashed on Linux machines where JAX can see an NVIDIA GPU of compute
        capability 8.0 or newer. tokamax picks kernels at trace time from JAX's default device rather than the
        <code>jit</code> target, so the Triton GLU kernel was traced into a computation lowered for CPU and Pallas
        raised a <code>ValueError</code>. Traced the cause through tokamax and proposed a three-line fix that makes
        the selected device JAX's default, a no-op for the default GPU run. Verified on an RTX 5080 and a Ryzen 9
        7900X that a patched CPU run on a GPU machine matches a run with no GPU visible across all eight output
        files. Merged by
        <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/efc412442748dd7d29c8fb88849227bbceddb9d0" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">efc4124</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Oct 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/624" target="_blank" rel="noopener noreferrer">
          Test the Gompertz age conversion as a round trip
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Follow-up to my earlier Gompertz fix in <code>proteomics-clock</code>: the existing test still checked the
        old README formula that fix replaced, so it was failing on main. Rewrote it to check that the cohort-average
        hazard maps to the UK Biobank training cohort's mean age of 57.29 years, and added a property-based test
        that every age from 0 to 120 converts to a Gompertz hazard and back to the same age. The old formula fails
        that test at every age because of its +6.13-year offset. Also documented in the docstring why the formula
        deliberately differs from the README, so it isn't reverted. Merged by
        <a href="https://github.com/manuelcorpas" target="_blank" rel="noopener noreferrer">Manuel Corpas</a>.
        <a href="https://github.com/ClawBio/ClawBio/commit/78c3443ce71a58105d74d1d4d09a70c80714846f" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">78c3443</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Oct 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="errors">Error handling</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/741" target="_blank" rel="noopener noreferrer">
          Report a clear error for GPUs without a numeric compute capability
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Ran AlphaFold 3 on an AMD Instinct MI300X and found that <code>run_alphafold.py</code> assumed every GPU
        reports a numeric compute capability. AMD reports <code>'gfx942'</code>, so startup crashed with an
        unexplained <code>ValueError</code>. Proposed an actionable error that names the device and points to
        <code>--jax_backend=cpu</code>, with no change on NVIDIA. Verified the CPU backend on the MI300X matched an
        RTX 5080 CUDA reference (pTM 0.83, mean pLDDT 90.20), and mapped the remaining blockers for ROCm support in
        tokamax and the ROCm JAX plugin. Fixed in <code>run_alphafold.py</code> by
        <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/cfbfdddf2cebed807d293ffaea601c7a3ca2cd28" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">cfbfddd</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Sep 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="validation">Validation</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/728" target="_blank" rel="noopener noreferrer">
          Validate template query indices against the sequence length
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Found that template <code>queryIndices</code> outside the sequence were never validated. An index past the end
        crashed later in featurisation with a bare numpy error, and a negative index was accepted silently: the chain
        folded against an alignment the user never specified, and the run looked normal. Proposed rejecting
        out-of-range indices at parse time alongside the existing PTM bounds check, verified end to end on the real
        pipeline. The fix was implemented differently by
        <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>,
        with validation and tests added to <code>folding_input.py</code>, citing the PR as its basis.
        <a href="https://github.com/google-deepmind/alphafold3/commit/c6ea94f5e94bf9df494b37817c270818d4a4c6b1" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">c6ea94f</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Sep 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="docs">Docs</span><span class="contrib-tag" data-tag="perf">Performance</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/721" target="_blank" rel="noopener noreferrer">
          Document the measured effect of the JAX compilation cache
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        The performance docs said the JAX persistent compilation cache avoids recompilation between runs, but gave
        no measured effect. Benchmarked it on an RTX 5080: subsequent runs drop from ~143-148 s to ~32 s with the
        cache enabled, and cached runs are bit-identical (0.000000 &Aring; difference) where uncached runs vary by
        ~0.131 &Aring; RMSD. Wording kept deliberately non-specific since measurements came from a single machine.
        Adapted into <code>docs/performance.md</code> by
        <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/a66cc5226d5fbcf7b08af4495af6fd7262178e38" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">a66cc52</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Aug 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/710" target="_blank" rel="noopener noreferrer">
          Fix loading input JSON written by AlphaFold 3 &lt;= 3.0.3
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Restored backwards compatibility for input JSON written by AlphaFold 3 versions 3.0.0 through 3.0.3, which
        serialized empty template maps as <code>"templateIndices": null</code> and caused a <code>TypeError</code> when
        loaded in 3.0.4. Null values are now read as empty maps rather than passed directly to <code>zip()</code>.
        Also added <code>strict=True</code> to the zip call so mismatched <code>queryIndices</code> and
        <code>templateIndices</code> lengths raise instead of silently truncating. Merged with a refactor by
        <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/25461454b174c2a21f509554c086bd3c26e8e06a" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">2546145</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Aug 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="perf">Performance</span><span class="contrib-tag" data-tag="cleanup">Cleanup</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/recursionpharma/nesso/pull/3" target="_blank" rel="noopener noreferrer">
          Drop training-only targets unused by inference forward pass
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/recursionpharma/nesso" target="_blank" rel="noopener noreferrer">recursionpharma/nesso</a>
        <a class="contrib-company" href="https://www.valencelabs.com/" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Valence Labs
        </a>
      </div>
      <p class="contrib-desc">
        Removed two unused tensors (<code>disto_target</code> and <code>token_to_rep_atom</code>) inherited from a
        training featurizer but never read by the inference forward pass, along with the
        <code>_compute_disto_target</code> helper (~40 lines). Added a regression test asserting the exact set of
        expected featurizer output keys. On an RTX 5080: GPU memory reduced from 155.1 to 16.8 MiB (~9x smaller),
        host-to-device copy time from ~9.8 to ~1.3 ms per batch (~7x faster). Merged by <a href="https://github.com/shenoynikhil" target="_blank" rel="noopener noreferrer">Nikhil Shenoy</a>.
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Jul 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="perf">Performance</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/674" target="_blank" rel="noopener noreferrer">
          Replace two-einsum OuterProductMean with fused three-way einsum
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Replaced two sequential einsum operations in OuterProductMean with a single fused three-way einsum,
        reducing peak intermediate tensor memory from ~256 MB to ~72 MB (3.56x reduction) with no throughput
        regression. Outputs verified numerically identical on an RTX 5080. Merged by <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>; included in
        <a href="https://github.com/google-deepmind/alphafold3/releases/tag/v3.0.4" target="_blank" rel="noopener noreferrer">v3.0.4 release notes</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/7b4c2a532f38683071f718cdb8103383755d9f15" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">7b4c2a5</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Jul 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/google-deepmind/alphafold3/pull/692" target="_blank" rel="noopener noreferrer">
          Fix templateIndices serialization crash for empty query_to_template_map
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/google-deepmind/alphafold3" target="_blank" rel="noopener noreferrer">google-deepmind/alphafold3</a>
        <a class="contrib-company" href="https://deepmind.google" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Google DeepMind
        </a>
      </div>
      <p class="contrib-desc">
        Fixed a crash in <code>folding_input.py</code> where serializing a <code>ProteinChain</code> with an empty
        <code>query_to_template_map</code> caused a <code>TypeError</code> on deserialization. The <code>list(values) or None</code>
        pattern was converting empty lists to null, which then broke <code>zip(queryIndices, None)</code>. Removed the
        <code>or None</code> clause so empty template maps serialize as <code>[]</code>, consistent with how
        <code>queryIndices</code> is already handled. Merged by <a href="https://github.com/Augustin-Zidek" target="_blank" rel="noopener noreferrer">Augustin Zidek</a>.
        <a href="https://github.com/google-deepmind/alphafold3/commit/62136ec757e10049c0c18ad04fd10dbdaa56e3dd" target="_blank" rel="noopener noreferrer" style="font-family: monospace; font-size: 0.78rem; color: var(--global-text-color-light);">62136ec</a>
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Jun 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="correctness">Correctness</span><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/ClawBio/ClawBio/pull/300" target="_blank" rel="noopener noreferrer">
          Fix statistical and biological errors in four analysis skills
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/ClawBio/ClawBio" target="_blank" rel="noopener noreferrer">ClawBio/ClawBio</a>
        <a class="contrib-company" href="https://github.com/ClawBio" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> ClawBio
        </a>
      </div>
      <p class="contrib-desc">
        Corrected four critical errors across bioinformatic analysis skills: replaced incorrect normal-distribution
        p-values in <code>rnaseq-de</code> with a proper Welch t-test (prior method had a 90.6% false discovery rate
        at n=3); fixed a flipped sign in the Gompertz age formula in <code>proteomics-clock</code> that caused a
        consistent +6.13-year bias; extended ORF detection in <code>analyze-fasta</code> from 3 forward frames to
        all 6 (enabling reverse-complement gene discovery); and added EM admixture convergence checking to
        <code>genome-compare</code> to prevent silent failures. Added unit tests and scipy dependency declaration.
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">Jun 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="correctness">Correctness</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/rowansci/openconf/pull/5" target="_blank" rel="noopener noreferrer">
          Fix low-mode vibrational analysis to use mass-weighted coordinates
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/rowansci/openconf" target="_blank" rel="noopener noreferrer">rowansci/openconf</a>
        <a class="contrib-company" href="https://rowansci.com" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Rowan Science
        </a>
      </div>
      <p class="contrib-desc">
        Corrected the GF-matrix vibrational analysis implementation to use mass-weighted Cartesian coordinates.
        The prior code used unweighted coordinates, causing heavy atoms (Br, I, S) to artificially dominate
        eigenvalue calculations and misidentify soft conformational modes. Fix substantially reranks low-frequency
        modes in heavy-atom systems, e.g. 2-iodothiophene shifted from 3 to 5 correctly identified soft modes,
        with iodine displacement dropping from 59% to ~3%.
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">May 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="compat">Compatibility</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/NVIDIA-BioNeMo/nvMolKit/pull/183" target="_blank" rel="noopener noreferrer">
          Gate BFGS gradient-convergence denominator fix on RDKit &gt;= 2026.03
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/NVIDIA-BioNeMo/nvMolKit" target="_blank" rel="noopener noreferrer">NVIDIA-BioNeMo/nvMolKit</a>
        <a class="contrib-company" href="https://www.nvidia.com/en-us/clara/bionemo/" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> NVIDIA BioNeMo
        </a>
      </div>
      <p class="contrib-desc">
        Ported the RDKit 2026.03 BFGS gradient-convergence denominator fix into nvMolKit's CUDA minimizer kernels,
        gated behind a version check to preserve compatibility with older RDKit builds. Applied to both the batched
        and per-molecule BFGS paths (<code>bfgs_minimize.cu</code>, <code>bfgs_minimize_permol_kernels.cu</code>).
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">May 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="tests">Tests</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/rdkit/rdkit/pull/9298" target="_blank" rel="noopener noreferrer">
          Fix BFGS gradient-convergence denominator for negative energies
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/rdkit/rdkit" target="_blank" rel="noopener noreferrer">rdkit/rdkit</a>
        <a class="contrib-company" href="https://www.rdkit.org" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> RDKit
        </a>
      </div>
      <p class="contrib-desc">
        Fixed a decade-old bug in the BFGS optimizer where negative energy values (common in MMFF94/UFF force fields)
        caused the convergence denominator to clamp to 1.0, artificially tightening gradient tolerance and triggering
        spurious "too many iterations" errors. Replaced <code>funcVal</code> with <code>fabs(funcVal)</code> in
        <code>BFGSOpt.h</code> and added a regression test covering always-negative energy trajectories.
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">May 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="perf">Performance</span><span class="contrib-tag" data-tag="correctness">Correctness</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/NVIDIA-BioNeMo/nvMolKit/pull/177" target="_blank" rel="noopener noreferrer">
          Perf &amp; correctness fixes: RMSD warp-shuffle, TFD precision, eigensolver persistence, similarity cache, BFGS sign fix, fused Butina sync reduction
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/NVIDIA-BioNeMo/nvMolKit" target="_blank" rel="noopener noreferrer">NVIDIA-BioNeMo/nvMolKit</a>
        <a class="contrib-company" href="https://www.nvidia.com/en-us/clara/bionemo/" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> NVIDIA BioNeMo
        </a>
      </div>
      <p class="contrib-desc">
        Six targeted GPU performance and correctness improvements across independent subsystems: replaced sequential
        block reductions with warp-shuffle patterns in conformer RMSD (17→3 sync calls); switched TFD kernels to
        double-precision sqrt with division-by-zero guards; moved eigensolver buffer allocation to a persistent class
        member; introduced per-device similarity caching; preserved signed-energy reference behavior in BFGS; and
        fused Butina clustering GPU→CPU sync points from ~6 to 2 per iteration.
      </p>
    </div>
  </div>

  <div class="contrib-item">
    <div class="contrib-meta">
      <div class="contrib-date">May 2026</div>
      <div class="contrib-status">merged</div>
      <div class="contrib-tags"><span class="contrib-tag" data-tag="bug">Bug fix</span><span class="contrib-tag" data-tag="cleanup">Cleanup</span></div>
    </div>
    <div class="contrib-body">
      <div class="contrib-title">
        <a href="https://github.com/baker-laboratory/RoseTTAFold-All-Atom/pull/176" target="_blank" rel="noopener noreferrer">
          Fix 6 bugs: undefined vars, data corruption, NameError, empty cat, shape mismatch, dead code
        </a>
      </div>
      <div class="contrib-repo">
        <a href="https://github.com/baker-laboratory/RoseTTAFold-All-Atom" target="_blank" rel="noopener noreferrer">baker-laboratory/RoseTTAFold-All-Atom</a>
        <a class="contrib-company" href="https://www.bakerlab.org" target="_blank" rel="noopener noreferrer">
          <i class="fas fa-building" style="font-size: 0.65rem;"></i> Baker Laboratory
        </a>
      </div>
      <p class="contrib-desc">
        Fixed six distinct bugs across the RoseTTAFold-All-Atom codebase: initialized <code>L_s</code>/<code>offset</code>
        before use in multi-chain PDB parsing; removed a line in <code>protein.py</code> overwriting insertion counts
        with residue indices; corrected an undefined variable in <code>Track_module.py</code>'s symmetry fitting;
        added a guard for empty-tensor <code>torch.cat()</code> in the refinement block; fixed a tensor shape mismatch
        from <code>(L,1)</code> to <code>(1,L,1)</code>; and removed unreachable dead code in <code>parsers.py</code>.
      </p>
    </div>
  </div>

</div>

<script>
(function () {
  var statsEl = document.getElementById('contrib-stats');
  var noteEl = document.getElementById('contrib-filter-note');
  if (!statsEl) return;

  // Only merged entries count toward the totals.
  var groups = {};
  var order = [];
  var total = 0;

  var items = Array.prototype.slice.call(document.querySelectorAll('.contrib-item'));
  items.forEach(function (item) {
    var status = item.querySelector('.contrib-status');
    if (!status || status.textContent.trim().toLowerCase() !== 'merged') return;
    var orgEl = item.querySelector('.contrib-company');
    var repoEl = item.querySelector('.contrib-repo > a');
    var org = orgEl ? orgEl.textContent.trim() : 'Other';
    var repoName = repoEl ? repoEl.textContent.trim().split('/').pop() : '';
    var ownerMatch = repoEl ? /github\.com\/([^\/]+)/.exec(repoEl.getAttribute('href') || '') : null;
    item.setAttribute('data-org', org);
    if (!groups[org]) { groups[org] = { count: 0, repos: [], owner: ownerMatch ? ownerMatch[1] : null }; order.push(org); }
    groups[org].count += 1;
    if (repoName && groups[org].repos.indexOf(repoName) === -1) groups[org].repos.push(repoName);
    total += 1;
  });

  if (!total) return;
  order.sort(function (a, b) { return groups[b].count - groups[a].count; });

  function tile(count, name, sub, isTotal, owner) {
    var el = document.createElement(isTotal ? 'div' : 'button');
    el.className = 'contrib-tile' + (isTotal ? ' contrib-tile-total' : '');
    if (!isTotal) {
      el.type = 'button';
      el.setAttribute('data-org', name);
      el.setAttribute('aria-pressed', 'false');
      el.setAttribute('aria-label', count + ' merged contribution' + (count === 1 ? '' : 's') + ' to ' + name + '. Click to filter.');
    }
    var top = document.createElement('div');
    top.className = 'contrib-tile-top';
    var c = document.createElement('div');
    c.className = 'contrib-tile-count';
    c.setAttribute('data-target', count);
    c.textContent = count;
    top.appendChild(c);
    // The org's GitHub avatar is its logo; drop it quietly if it fails to load.
    if (owner) {
      var logo = document.createElement('img');
      logo.className = 'contrib-tile-logo';
      logo.src = 'https://github.com/' + owner + '.png?size=64';
      logo.alt = '';
      logo.decoding = 'async';
      logo.addEventListener('error', function () { logo.remove(); });
      top.appendChild(logo);
    }
    var label = document.createElement('div');
    var n = document.createElement('div');
    n.className = 'contrib-tile-name';
    n.textContent = name;
    var r = document.createElement('div');
    r.className = 'contrib-tile-repos';
    r.textContent = sub;
    label.appendChild(n);
    label.appendChild(r);
    el.appendChild(top);
    el.appendChild(label);
    return el;
  }

  var heroTile = tile(total, 'merged contributions', order.length + ' organizations', true);
  statsEl.appendChild(heroTile);
  order.forEach(function (org) {
    statsEl.appendChild(tile(groups[org].count, org, groups[org].repos.join(', '), false, groups[org].owner));
  });

  // Pick the column count that packs the tiles into a full rectangle.
  // Leftover cells are absorbed by widening the total tile, so there are no gaps.
  var cells = order.length + 1;
  function layout() {
    var width = statsEl.clientWidth || 700;
    var maxCols = Math.max(2, Math.min(6, Math.floor(width / 120)));
    var best = null;
    for (var cols = 2; cols <= maxCols; cols++) {
      var rows = Math.ceil(cells / cols);
      var gap = rows * cols - cells;
      if (!best || gap < best.gap || (gap === best.gap && cols > best.cols)) {
        best = { cols: cols, gap: gap };
      }
    }
    statsEl.style.gridTemplateColumns = 'repeat(' + best.cols + ', minmax(0, 1fr))';
    heroTile.style.gridColumn = 'span ' + (1 + best.gap);
  }
  layout();
  var resizeTimer;
  window.addEventListener('resize', function () {
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(layout, 100);
  });

  // Count-up on load, skipped for reduced motion.
  var reduce = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (!reduce) {
    var counters = statsEl.querySelectorAll('.contrib-tile-count');
    var start = null;
    var duration = 700;
    Array.prototype.forEach.call(counters, function (el) { el.textContent = '0'; });
    var step = function (ts) {
      if (start === null) start = ts;
      var t = Math.min((ts - start) / duration, 1);
      var eased = 1 - Math.pow(1 - t, 3);
      Array.prototype.forEach.call(counters, function (el) {
        el.textContent = Math.round(eased * Number(el.getAttribute('data-target')));
      });
      if (t < 1) window.requestAnimationFrame(step);
    };
    window.requestAnimationFrame(step);
  }

  // Type tags: turn each entry's tags into buttons and build a filter row with counts.
  var typesEl = document.getElementById('contrib-types');
  var typeCounts = {};
  var typeLabels = {};
  var typeOrder = [];
  items.forEach(function (item) {
    var keys = [];
    Array.prototype.forEach.call(item.querySelectorAll('.contrib-tag'), function (span) {
      var key = span.getAttribute('data-tag');
      keys.push(key);
      if (!typeCounts[key]) { typeCounts[key] = 0; typeLabels[key] = span.textContent; typeOrder.push(key); }
      typeCounts[key] += 1;
      var b = document.createElement('button');
      b.type = 'button';
      b.className = 'contrib-tag';
      b.setAttribute('data-tag', key);
      b.setAttribute('aria-pressed', 'false');
      b.textContent = span.textContent;
      span.replaceWith(b);
    });
    item.setAttribute('data-tags', keys.join(' '));
  });
  typeOrder.sort(function (a, b) { return typeCounts[b] - typeCounts[a]; });
  typeOrder.forEach(function (key) {
    var b = document.createElement('button');
    b.type = 'button';
    b.className = 'contrib-tag';
    b.setAttribute('data-tag', key);
    b.setAttribute('aria-pressed', 'false');
    b.appendChild(document.createTextNode(typeLabels[key]));
    var n = document.createElement('span');
    n.className = 'contrib-tag-count';
    n.textContent = typeCounts[key];
    b.appendChild(n);
    typesEl.appendChild(b);
  });

  // Click an organization tile or a type tag to filter; click it again (or "Show all") to clear.
  var active = null;
  function applyFilter(kind, value) {
    active = kind ? kind + ':' + value : null;
    items.forEach(function (item) {
      var show = !kind ||
        (kind === 'org' && item.getAttribute('data-org') === value) ||
        (kind === 'tag' && (' ' + item.getAttribute('data-tags') + ' ').indexOf(' ' + value + ' ') !== -1);
      item.classList.toggle('is-hidden', !show);
    });
    Array.prototype.forEach.call(statsEl.querySelectorAll('button.contrib-tile'), function (b) {
      var on = kind === 'org' && b.getAttribute('data-org') === value;
      b.classList.toggle('is-active', on);
      b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });
    Array.prototype.forEach.call(document.querySelectorAll('button.contrib-tag'), function (b) {
      var on = kind === 'tag' && b.getAttribute('data-tag') === value;
      b.classList.toggle('is-active', on);
      b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });
    noteEl.innerHTML = '';
    if (kind) {
      var shown = items.filter(function (item) { return !item.classList.contains('is-hidden'); }).length;
      noteEl.appendChild(document.createTextNode(kind === 'org'
        ? 'Showing ' + value + ' only. '
        : 'Showing ' + shown + ' tagged ' + typeLabels[value] + '. '));
      var clear = document.createElement('button');
      clear.type = 'button';
      clear.textContent = 'Show all';
      clear.addEventListener('click', function () { applyFilter(null); });
      noteEl.appendChild(clear);
    }
  }
  document.addEventListener('click', function (e) {
    var tileBtn = e.target.closest('button.contrib-tile');
    var tagBtn = e.target.closest('button.contrib-tag');
    var kind = tileBtn ? 'org' : tagBtn ? 'tag' : null;
    if (!kind) return;
    var value = tileBtn ? tileBtn.getAttribute('data-org') : tagBtn.getAttribute('data-tag');
    if (active === kind + ':' + value) applyFilter(null);
    else applyFilter(kind, value);
    if (tagBtn && !typesEl.contains(tagBtn)) statsEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
})();
</script>
