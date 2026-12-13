# Color fork notes

This repo is Color's fork of `wespreadjam/openaeo` (MIT), adapted for Color print-on-demand stores. The plugin is `color-aeo@color-aeo`.

## Upstream base

- Upstream: https://github.com/wespreadjam/openaeo
- Forked from upstream `main` at `c2ceed6613c58da37aea4b5e1e4df97f8fb3d659` (2026-12-01, plugin `openaeo@jam` 1.2.1).
- This version: `1.2.1-color.1`.

## What changed from upstream

| Area | Change |
|---|---|
| Names | Plugin and marketplace renamed `openaeo@jam` → `color-aeo@color-aeo`; skill folder `skills/openaeo` → `skills/color-aeo`, command `/color-aeo:color-aeo`. |
| Jam | Removed: the "From the makers of this skill" ad section of the report, `references/jam.md`, `scripts/jam_handoff.py` and its tests, the Jam rules in `SKILL.md`, Jam links in the README and two promo lines in `knowledge/`. Kept: `references/jam-data.md` as attributed reference data, with a note that it comes from SaaS audits, not POD stores; factual "Jam case studies page" attributions in `knowledge/case-studies/`. |
| Prompt set | `references/prompts.md` rewritten for POD buyers: gifts for a person or occasion, niches and fandoms, "sites like Redbubble", shop vs shop, price, shipping and trust. New prompt type `gift` and `niche`. |
| Inputs | `brand.json` example is an invented POD store; competitors are marketplaces and other POD stores; `devtool` is false, so Step 7 is skipped. |
| Site checks | `site_check.py` treats `collections`, `tags`, `shop` and `gifts` paths as key pages in the crawl sample; run it with `--pricing /products/<handle> --crawl 10`. `references/site-checks.md` adds manual store checks (Product/Offer schema, product facts as text, tag pages with their own content, variant canonicals, trust pages). |
| Fixes | `references/fixes.md` adds POD page types (gift guides, collection and tag intros, product page facts, shipping/returns/about pages), store profiles and review replies. |
| Competitors, measure | Store profiles (Trustpilot, Sitejabber, Scamadviser, social) in `references/competitors.md`; orders as the conversion in `references/measure.md`. |
| Report | `aeo/report.md` is written in Vietnamese for the Color team; brand names, URLs and technical terms stay as they are. |
| Safety | Rules added: read public pages only, never call a store MCP tool or admin API, never send store data to a third party; the store operator runs or approves the live site check. |

`knowledge/` and the scoring script `score_answers.py` are otherwise unchanged from upstream.

## Pulling a new upstream version

```bash
git remote add upstream https://github.com/wespreadjam/openaeo   # once
git fetch upstream
git switch -c sync/upstream-<date> origin/main
git merge upstream/main
```

Expect conflicts in the files listed above. Re-apply the Color changes, keep anything new from upstream that still fits a POD store, update the "Upstream base" sha above, bump the `-color.N` suffix in `.claude-plugin/plugin.json`, run `python3 -I skills/color-aeo/scripts/tests/test_scripts.py`, and open a PR. If upstream adds new Jam promotion, drop it the same way.
