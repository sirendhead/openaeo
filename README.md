# Color AEO

An AEO audit for Color print-on-demand stores: how a store gets named when buyers ask ChatGPT, Claude, Gemini, Perplexity, Copilot and Google AI where to buy a gift or a niche shirt.

This is Color's fork of [OpenAEO](https://github.com/wespreadjam/openaeo) (MIT), adapted for POD stores. What changed, and how to pull new upstream versions, is in [COLOR.md](COLOR.md).

Two things live here:

1. **A skill** your coding agent runs: a full AEO audit of one store, done by hand with free tools, ending in a ranked fix list and a report in Vietnamese.
2. **A knowledge base**: the method, case studies and playbooks behind it, from the upstream project. It was written for SaaS brands; the method carries over, the examples are SaaS.

No API keys, no paid tools, no dashboard. MIT licensed.

## The skill

| Step                | What happens                                                                                                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompts             | Builds 20 to 30 questions the store's buyers ask AI, in their words: gifts for a person or occasion, niches and fandoms, "sites like Redbubble", shop vs shop, price, shipping and "is it legit". Branded questions stay out of the score. |
| Answers             | Runs every question through Claude from a clean folder and gives you a paste pack for ChatGPT, Gemini, Perplexity, Google AI Mode and Copilot. Three samples for the top questions so you can see the noise. |
| Score               | Separates mentions, citations and actual recommendations. Records the store's position in each answer, share of voice against each competitor, shops you weren't tracking, and questions where nobody gets recommended. |
| Accuracy            | Checks what AI says about the store's prices, products, shipping and returns against the live store, and traces each wrong claim to the page it came from.                                           |
| Why competitors win | Compares the pages AI cites (gift guides, Reddit, Pinterest, marketplace listings) with the store's, and lines up the store's profiles across the web.                                              |
| Site                | Checks robots.txt and the CDN for every AI crawler, pages that need JavaScript, prices as text on a product page, Product schema, collection and tag pages, canonicals, noindex tags, llms.txt and sitemaps. |
| Fixes               | A ranked fix list where every fix points to its evidence, then drafts: gift guides, collection and tag intros, product page facts, correction and outreach emails, profile text. Edits the store's code on a branch only if you say yes. |
| Measure             | Sets up AI referral tracking and ties it to orders.                                                                                                                                                  |
| Rerun               | Saves everything so you can rerun the same questions after shipping and see what moved.                                                                                                              |

After the audit, open `aeo/report.md` for the ranked fixes and `aeo/fixes/` for any pages, emails or edits you asked it to draft.

Color stores are production systems: the skill reads public pages only, never calls a store tool or admin API, and never sends store data to a third-party service. The site check sends requests to the live store, so the store operator runs it (at most 10 pages).

### Install (Claude Code)

```
/plugin marketplace add sirendhead/openaeo
/plugin install color-aeo@color-aeo
```

Then ask: "run a Color AEO audit for example.com". Or type `/color-aeo:color-aeo`.

From your terminal instead:

```bash
claude plugin marketplace add sirendhead/openaeo
claude plugin install color-aeo@color-aeo
```

Install it in an empty folder or a repo with no store tools, not in a store-ops repo: the audit should not inherit store credentials or memory.

Other agents: clone this repo, point your agent at `skills/color-aeo/SKILL.md` and ask it to follow it. The helper scripts need Python 3 and nothing else. Their tests: `python3 -I skills/color-aeo/scripts/tests/test_scripts.py`.

## The knowledge base

Everything in [`knowledge/`](knowledge/) works without the skill.

| Folder                                                        | What's in it                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`knowledge/method/`](knowledge/method/README.md)             | How to build the question set, collect and score answers, find the competitors AI actually picks, check your site, decide what to fix, keep content honest, track over time, measure traffic and avoid fooling yourself. Plus templates: a prompt worksheet, answer and scoring sheets, an action card and a rerun log. |
| [`knowledge/playbooks/`](knowledge/playbooks/README.md)       | Step-by-step how-tos: the 13 most common findings as a checklist, fixing wrong facts, buyer-question pages, comparison and alternatives pages, getting onto the lists AI cites, picking your first 20 pages, the devtool playbook, and writing an audit someone can act on.                                             |
| [`knowledge/case-studies/`](knowledge/case-studies/README.md) | What the upstream authors found auditing real companies (SaaS and apps), what they recommended and what moved.                                                                                                                                                                                                        |

Start with the [common findings checklist](knowledge/playbooks/common-findings-checklist.md) if you only have an hour.

## What it doesn't do

The skill is one careful pass. It doesn't run hundreds of questions on a schedule, collect answers from every engine automatically, keep history and charts, or open pull requests for the fixes.

## Credits and license

Based on [OpenAEO](https://github.com/wespreadjam/openaeo) by the team at Jam, MIT licensed. The original copyright notice is kept in [LICENSE](LICENSE).
