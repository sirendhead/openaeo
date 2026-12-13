# Site checks

`scripts/site_check.py <domain>` does the checks marked (script). Read its output, then do the manual ones.

## Can AI reach the site?

- **robots.txt (script).** Checks whether these crawlers are blocked from `/`, `/blog/`, `/docs/` and the pricing page: OAI-SearchBot and ChatGPT-User (ChatGPT search and browsing), GPTBot (OpenAI training), PerplexityBot and Perplexity-User, ClaudeBot, Claude-User and Claude-SearchBot, Googlebot (Google search, AI Overviews and AI Mode), Google-Extended, Bingbot (Copilot answers come from Bing's index), DuckAssistBot, MistralAI-User, Meta-ExternalAgent, Amazonbot, Applebot-Extended. If the sitemap or homepage links a `docs.` or `blog.` subdomain, it checks that host's robots.txt too. Blocking a training bot (GPTBot, ClaudeBot, Meta-ExternalAgent, Amazonbot, Applebot-Extended) is a choice; blocking a search or user bot means that engine can't read those pages when it answers. Google-Extended is not only training: it also controls whether Gemini apps and Vertex AI grounding may use the site, so blocking it can remove the site from Gemini's citations.
- **CDN or firewall (script).** The script fetches the homepage as a normal browser and as several AI crawlers and compares the status codes. A 403, 429 or challenge page for the crawlers only means the CDN (often Cloudflare's bot settings) is blocking AI even when robots.txt allows it. Fix it in the CDN's bot settings, not robots.txt. Caveat: the script fakes each crawler's user agent from your own IP. Cloudflare and other CDNs verify real bots by IP, so the result can be wrong both ways: a fake Googlebot or Bingbot is often blocked while the real one gets in, and a fake bot can get in while the real one is blocked. Confirm in the CDN's bot or firewall logs before changing anything.
- **JavaScript (script).** The script measures how much readable text is in the raw HTML. Most AI crawlers don't run JavaScript. If the homepage or pricing page has almost no text in the raw HTML, those engines see an empty page. Fix: server-side rendering or static generation for marketing, pricing and docs pages.

## Can AI understand it?

- **Pricing in plain text (script).** Checks whether the pricing page's raw HTML contains prices. Prices inside images, sliders or JavaScript-only widgets can't be quoted, so AI quotes old prices from third-party pages instead.
- **Schema (script).** Lists the JSON-LD types on the homepage. Organization and SoftwareApplication or Product are the useful ones; FAQPage only where the page really is questions and answers.
- **Canonical (script).** Whether the homepage declares a canonical URL. Duplicate versions of a page split the signals.
- **llms.txt (script).** Whether `/llms.txt` exists. It's cheap and helps coding agents more than chat answers; don't expect it to move rankings by itself.
- **Sitemap (script).** URL count, how many have a last-modified date, and the newest date. Missing or fake dates (every page "updated today") make freshness useless.

## Crawl of key pages (script, with --crawl N)

The script takes up to N pages from the sitemap (pricing, blog, docs, comparison, alternatives and product pages first, one per section in turn; then other pages; legal, careers, security, team and about pages last) and checks each one for: a status other than 200, a `noindex` tag or header, a missing canonical, a canonical pointing to a different page (relative canonicals are resolved first), and almost no text in the raw HTML. It's a small version of what a full crawler (Screaming Frog) does; for sites with thousands of pages, it's a sample.

- **Feature limits as text.** On the pricing and plan-comparison pages, check that limits (seats, requests, storage) are written as text too, not only as icons or ticks in a table built by JavaScript.

## Store pages (POD, manual)

A Color store has no pricing or docs page; run the script with `--pricing /products/<handle>` so its price check reads a real product page. Then check these by hand on one product page, two collection or tag pages and the homepage (`curl -s <url>` shows the raw HTML most AI crawlers see):

- **Product schema.** The product page's JSON-LD has `Product` with `name`, `image`, `description` and an `Offer` (`price`, `priceCurrency`, `availability`); `shippingDetails` and `hasMerchantReturnPolicy` if the store states them; `aggregateRating` only if real reviews are shown on the page. A price that is only in JavaScript can't be quoted.
- **Product facts as text.** Material, sizes, print method, shipping time to the main market and the returns window are written on the product page or one click away, not only in images or a size-chart picture. These are what AI quotes when someone asks "is <store> good" or "how long does shipping take".
- **Collection and tag pages have their own content.** Each one shows its own heading, a short intro and its own products in the raw HTML. A tag page that renders the homepage, or an empty listing until JavaScript runs, gives AI nothing to cite for that niche.
- **Variant and filter URLs.** Colour, size and sort parameters canonical to the main product or collection URL, and filter pages either canonical or `noindex`; otherwise the signals for one page are split across thousands of URLs.
- **Trust pages.** About, contact, shipping, returns and privacy pages exist, are indexable and name the business behind the store. AI uses them to answer "is this shop legit".
- **Organization and WebSite schema** on the homepage, with the store's name, logo and `sameAs` links to its real social profiles.

## Manual checks

- **Dead pages AI still cites.** From `results.json`, take every cited URL on the brand's own domain and check its status (`curl -sI <url>`). Redirect every 404 to the closest live page.
- **Server logs.** If the user can export access logs, count AI crawler visits by page: `grep -Ei "OAI-SearchBot|ChatGPT-User|GPTBot|PerplexityBot|Perplexity-User|Claude-SearchBot|Claude-User|ClaudeBot|bingbot|DuckAssistBot|MistralAI-User" access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -30`. Pages crawlers never fetch can't be cited. Vercel, Netlify and Cloudflare have their own log or analytics views; ask the user which they use.
- **Bing.** Copilot answers from Bing's index. Check the site is verified in Bing Webmaster Tools with the sitemap submitted, and consider IndexNow so new pages get picked up quickly.
- **Google.** AI Overviews and AI Mode start from Google's index. In Search Console, check that the pages that matter are indexed.
- **Last updated dates.** Spot-check 3 key pages: does the "last updated" date match the content? A page claiming to be fresh with last year's prices loses trust.
- **AI referrals.** Check the user's analytics for referrals from chatgpt.com, perplexity.ai, gemini.google.com and copilot.microsoft.com. Suggest adding "ChatGPT / AI assistant" as an option in any "how did you hear about us" field. Branded search and direct traffic rising are the softer signal.
