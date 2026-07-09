# seo-organic-pro (Free, All-in-One SEO Skill)

A complete SEO workflow — audit, keyword research, topic clusters, content writing, statistics-page/linkable-asset building, hreflang/international SEO, organic link building, and deep content humanizing — that needs **no account, no API key, and no paid data provider**. It's built from real SEO methodology, reimplemented to run entirely on Claude's own `WebSearch`/`WebFetch` tools (plus one optional stdlib-only Python script).

This single skill is meant to fully replace separate `seo`, `seo-audit`, `seo-content-brief`, `humanizer`, and paid-platform skills like `distribb`/`claude-seo` — install this one, remove the others, and every SEO or humanize request routes through one consistent set of instructions instead of several competing ones.

## Install

Copy the `seo-organic-pro/` folder into wherever your Claude setup loads custom skills from (e.g. your project's skills directory, or upload it as a custom skill in Claude.ai/Claude Code, however your environment supports it). **Remove any other SEO or humanizer skills** (old `seo-organic-pro` versions, `seo`, `seo-audit`, `seo-content-brief`, `humanizer`, `distribb`, `claude-seo`) so only this one loads per request.

## What's new in this merge

- **Full-strength humanizer.** `references/content-humanizer.md` now carries the complete 31-pattern AI-writing-tell library (inflated significance, em-dash overuse, rule-of-three, AI vocabulary, copula avoidance, and more) instead of a short 10-item scan, plus a hard "zero em/en dashes" rule and a self-check pass before delivery. This is the fix for content that was getting flagged as AI-written.
- **Hreflang / international SEO.** New `references/hreflang-international-seo.md` — validation checklist, tag generation (HTML/HTTP-header/sitemap), cross-domain setup, and cultural/locale adaptation, all free.

## What it does NOT do (on purpose)

- No paid backlink-exchange network — see `references/link-building-free.md` for the free equivalent.
- No guaranteed search-volume numbers — see `references/keyword-research-free.md` for the search-derived method used instead (and how to plug in a paid API yourself later if you ever want one — entirely optional).
- No auto-publishing to a CMS — it hands you finished Markdown/.docx content to paste in yourself.
- No Google Search Console OAuth — if you want GSC-powered analyses (CTR, decay, cannibalization), just export the CSV from Search Console (free, 2 minutes) and upload it; no API key needed.

## Files

- `SKILL.md` — entry point and workflow map
- `references/` — the actual methodology for each workflow
- `scripts/news_topics.py` — free, key-less Google News RSS scraper for fresh content angles (`python3 scripts/news_topics.py "<your niche>"`)
