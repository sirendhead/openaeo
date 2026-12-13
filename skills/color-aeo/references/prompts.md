# Building the prompt set (POD store)

The prompt set decides everything after it. Most DIY audits fail here: they test the keywords the store ranks for on Google, or questions that name the store, and then report a visibility score that measures nothing.

A POD store's buyer rarely asks for "a print-on-demand t-shirt store". They ask for a gift for a person, a shirt about their hobby or pet, something for an occasion, or whether a shop is legit and ships on time. Build the set around those.

## Where buyer words come from

Use the buyer's words, not the trade's. Find them, in this order:

1. The store's own data, if the user can paste some: site search terms, Search Console queries, support emails and chat, order notes ("it's for my dad's birthday"), product reviews.
2. Reddit threads where people ask for a gift or a shop: search `site:reddit.com gift for <person or niche>`, `site:reddit.com where to buy <niche> shirt`, `site:reddit.com is <marketplace> legit`, open 3 to 5 threads, and copy how people phrase the question.
3. Etsy, Amazon and Redbubble search suggestions and review text for the store's niches.
4. Pinterest and gift guides for the store's top occasions: the titles are how people phrase the need.

## The mix (for 24 discovery prompts)

| Type | Count | Example (invented store: Maple Ink) |
|---|---|---|
| best / where to buy, in category words | 3 | "best site to buy funny graphic t-shirts", "best print on demand shirt shops" |
| best / where to buy, in buyer words | 3 | "where can i get a shirt with my cat on it", "where to buy a hoodie with a dad joke on it" |
| gift for a person or occasion | 5 | "gift ideas for a dad who loves fishing under $30", "funny christmas gift for a coworker", "birthday gift for a nurse" |
| niche or fandom | 3 | "shirts for corgi owners", "where to buy retro gaming t-shirts", "funny mugs for teachers" |
| alternatives to a competitor | 3 | "sites like Redbubble", "Etsy alternatives for custom shirts" |
| competitor vs competitor | 2 | "Redbubble vs TeePublic shirt quality", "is etsy or amazon better for custom mugs" |
| price, shipping or trust | 3 | "cheap custom t-shirts with fast shipping to the US", "how long does print on demand shipping take", "is it safe to buy from small online t-shirt shops" |
| how-to, where a shop is one answer | 2 | "how to make a shirt with my own photo", "how to find a gift for someone who has everything" |

For a different total, keep the same proportions, with at least 1 prompt of each type and at least 2 in category words, so the category vs buyer split means something. Pick the niches and occasions from what the store actually sells; a prompt about a niche the store has no products for measures nothing.

Write each "best" prompt twice: once in the trade's words ("print on demand t-shirts"), once in a buyer's ("a shirt with my dog on it"). In buyer-words prompts, ban the trade's words: no "POD", "print on demand", "merch", "apparel". If the store shows up for one and not the other, that gap is usually the biggest finding of the audit. Aim for about half of the discovery prompts in buyer words.

## Rules

- Never name the store in a discovery prompt. "Is Maple Ink good?" only measures whether the AI knows the name.
- Write like a person types on a phone: short, often lowercase, with context ("for my sister who loves cats", "under $25").
- One question per prompt.
- Put a price, a person or an occasion in most gift prompts; that's how buyers ask, and it's where small shops can win.
- Write prompts in the store's market language (English for a US store), even though the report is in Vietnamese.
- Give each prompt an id and tags, in a table, so the scoring script can split results:

```markdown
| id | prompt | type | words |
|---|---|---|---|
| p01 | best site to buy funny graphic t-shirts | best | category |
| p02 | where can i get a shirt with my cat on it | best | buyer |
| p03 | gift ideas for a dad who loves fishing under $30 | gift | buyer |
| p04 | sites like Redbubble | alternatives | buyer |
```

`type` is one of: best, gift, niche, alternatives, vs, price, howto. `words` is category or buyer.

## Branded prompts (separate, not scored for visibility)

Add 5, ids b01 to b05, type `branded`:

- "what is <store>"
- "is <store> legit"
- "how long does <store> take to ship to <market>"
- "<store> vs <main competitor>"
- "does <store> have <a product type they sell>"

These are only for the accuracy check in Step 4. Keep them out of the scoreboard.

## Bad and good

| Bad | Why | Good |
|---|---|---|
| "Maple Ink reviews" | names the store | "is it safe to buy shirts from small online shops" |
| "funny t-shirt" | a keyword, not a question | "where to buy a funny shirt for my brother's birthday" |
| "top print-on-demand apparel retailers in the United States 2026" | nobody types this | "sites like redbubble but cheaper shipping" |

Deeper method, with the evidence behind each rule (job-word cohorts, capability pinning, locale, skew gates): `knowledge/method/prompt-research.md` in this repo. It was written for SaaS brands; the rules carry over, the examples don't.
