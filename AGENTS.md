# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, etc.) when working with code in this repository. `CLAUDE.md` is a gitignored local stub that just imports this file.

## Overview

This is the static website for [OpenWorm](http://www.openworm.org/) (openworm.org), an open source project building a virtual *C. elegans*. It is plain HTML/CSS/JS — no build step, no package manager, no framework.

## Deployment

The site is deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `master` (or via manual `workflow_dispatch`). The workflow uploads the **entire repository root** as-is, so anything committed is publicly served — never commit secrets (e.g. `.env.tumblr`) or scratch files. Day-to-day work happens on `development` and is merged to `master` via PR. The custom domain is set in `CNAME`.

## Running locally

No build step is required. Serve the directory root and browse to `http://127.0.0.1:8000/`:

```bash
python3 -m http.server
```

## Architecture

### Page structure and shared chrome

The 15 main top-level `.html` pages (`index.html`, `news.html`, `people.html`, `events.html`, `publications.html`, etc.) are standalone HTML files that follow the same pattern (`education.htm`, `open-house.htm` and `science/index.html` are older one-off pages that do **not** use the shared chrome below):

- Head assets (`css/bootstrap.css`, `css/bootstrap-responsive.css`, `css/main.css`, `css/docs.css`, `css/font-awesome.css`) are duplicated in every file — there's a literal `<!-- REPLICATE THIS IN ALL PAGES -->` / `<!-- END REPEAT-->` marker in the `<head>`/top-of-`<body>` region delimiting the block that must be kept in sync across pages when editing shared markup or asset links.
- Header nav and footer nav are **not** templated at build time — they're fetched at runtime via jQuery and injected into placeholder elements:
  - `header-content.html` → injected into `#head-nav`
  - `footer-content.html` → injected into `#foot-nav`
  - Edit these two files once to change nav/footer across the whole site; do not hand-edit the nav markup inside individual pages.
- Scripts: each page loads the vendored `js/jquery-3.6.0.js` plus `js/jquery.pjax.js` and `js/main.js`. Other jQuery copies in `js/` (`jquery-3.2.1.js`, `jquery-3.2.1 - old.js`) are unused leftovers.
- Page content lives inside `<div id="pjax-content">...</div>`. Internal navigation uses `jquery.pjax.js` (`js/main.js`) to fetch just this fragment and swap it in without a full page reload, falling back to a normal navigation after a 1500ms timeout.

### News / blog

- **Tumblr (`openworm.tumblr.com`) is the canonical, single source of truth for news**, as of the Feb 2026 migration described in `SITE_AUDIT_2026.md` and `TUMBLR_MIGRATION_README.md`.
- `index.html` (homepage) and `news.html` both pull live from Tumblr at runtime via `refreshNews()` / `loadFullNewsFeed()` in `js/main.js`, using the Tumblr v1 JSONP API (`https://openworm.tumblr.com/api/read/json`, `dataType: 'jsonp'`, so no CORS proxy is needed). The old Google Feed API integration is dead and was replaced. To add news, post on Tumblr — don't edit news HTML by hand.
- `news.html.backup` is the pre-migration static news page, kept only for reference — don't treat it as current content.
- `migrate_news_to_tumblr.py` and `tumblr_bot.py` are one-off/maintenance tooling for posting to Tumblr, not part of the served site. See `TUMBLR_MIGRATION_README.md` for full usage (`preview`, `inspect`, `draft --confirm`, `publish --confirm` subcommands). They require `.env.tumblr` (gitignored, OAuth creds — never commit) and a `.venv` with `requests-oauthlib python-dotenv beautifulsoup4` installed.

### Other notable structure

- `kickstarter/` is a frozen archive of the original Kickstarter campaign page (with translated variants: german/italian/portuguese/russian/spanish). Treat as historical, not maintained.
- `education.htm` and `educators.html` are two separate, overlapping pages — known duplication, not a typo to "fix" by deleting one without checking with the maintainers first.
- `science/index.html` is distinct from the top-level `science.html`.
- CSS/JS libraries are vendored directly under `css/` and `js/` (Bootstrap 2.2.2, jQuery 3.6.0, colorbox, PJAX, etc.) — there is no package manager; upgrading a library means replacing the vendored file(s) and re-checking usage across pages.

## Known issues / active cleanup (see `SITE_AUDIT_2026.md`)

`SITE_AUDIT_2026.md` is a living audit log tracking outdated content and dead links, with a "Completed Fixes" table at the top and prioritized remaining items below (currently: `publications.html` has no entries past 2021, `events.html` still has broken old neuroinformatics conference links, Bootstrap 2.x is long unmaintained, `studentships.html` has a stale 2021 deadline reference, and the `education.htm`/`educators.html` duplication is unresolved). Check this file before doing broad content-freshness or link-audit work so you don't duplicate already-completed fixes, and update it when you complete further items from its list.
