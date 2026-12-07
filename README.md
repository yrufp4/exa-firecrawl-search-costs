# Exa AI alternatives: which option is cheaper per search, can anything replace Exa's semantic index, and when does Firecrawl actually pay off? (Plan table and credits math inside)

Firecrawl's search endpoint works out to roughly **$1.98 per 1,000 searches** on its Standard plan: $99 a month buys 100,000 credits, and a 10-result search costs 2 of them. Exa lists **$4 per 1,000** for Lite and **$7 for Auto**, with page text included. That gap is real at Standard volume and evaporates below it. On Firecrawl's $19 Hobby plan the same search costs $7.60 per 1,000, and a 10,000-search month lands on the $99 tier at an effective $9.90 per 1,000.

So the useful question isn't "is Firecrawl cheaper than Exa." It's at what monthly volume the cheaper number shows up, and which part of an Exa bill Firecrawl cannot take over. The second part matters more: Firecrawl has no web index of its own and no semantic search mode, so the entity and company lookups Exa is good at stay on Exa's side of the fence.

> **Quick pick:** start on the free plan. 1,000 credits a month, no credit card, about 500 searches at ten results each. That's enough to push your own queries through search-to-markdown and time the responses before you pay anything. 👉 [Start on the free 1,000 monthly credits and run your own queries through the search endpoint](https://firecrawl.link/frvps)

## Every Firecrawl plan, with credits converted to searches

| Plan | Credits / month (≈ searches) | Price and billing | Best for, and what to watch | Get started |
| --- | --- | --- | --- | --- |
| Free | 1,000 (~500 searches) | $0, refreshed monthly, no card | Testing a pipeline end to end; the same 1,000 credits also cover scrapes | [Open the free plan](https://firecrawl.link/frvps) |
| Hobby | 5,000 (~2,500 searches, or 5,000 scraped pages) | $19/mo monthly, $16/mo billed annually | Small agents. 5,000 credits disappear fast once you scrape every result | [Compare Hobby pricing](https://firecrawl.link/frvps) |
| Standard | 100,000 (~50,000 searches) | $99/mo monthly, $83/mo billed annually | The tier where the per-search price drops below Exa Lite, if you use the bucket | [Compare Standard pricing](https://firecrawl.link/frvps) |
| Growth | 500,000 (~250,000 searches) | $399/mo monthly, $333/mo billed annually | Heavy crawl or JSON extraction workloads that outgrow Standard | [Compare Growth pricing](https://firecrawl.link/frvps) |
| Scale | 1,000,000 (~500,000 searches) | $749/mo monthly, $599/mo billed annually | The largest published credit pack | [Compare Scale pricing](https://firecrawl.link/frvps) |
| Enterprise | Custom | Quoted directly | Custom credits and concurrency | [Ask about the custom tier](https://firecrawl.link/frvps) |

Credits are one shared balance. Search, scrape, crawl, map, monitor and the browser sandbox all draw from the same number, so a plan sized for searches can be eaten by page fetches instead.

## What a 10-result search costs on each plan

| Plan | Per 1,000 searches, monthly billing | Per 1,000 searches, annual billing |
| --- | --- | --- |
| Free | $0 (up to 500 searches) | — |
| Hobby | $7.60 | $6.40 |
| Standard | $1.98 | $1.66 |
| Growth | $1.60 | $1.33 |
| Scale | $1.50 | $1.20 |

The spread across paid tiers is about 5x, and it comes from plan size rather than from anything the search does differently. You can verify the current numbers on the pricing page; 👉 [check the credit-to-search conversion on the Standard plan](https://firecrawl.link/frvps) if you want to run the math against your own traffic first.

## What Exa's $7 per 1,000 actually pays for

Exa's price list splits by endpoint, and the search prices already include the page text:

- **Search Lite $4 / Auto $7 per 1,000**, with extracted text and highlights for up to ten results
- **Answer $5 per 1,000** for a cited answer in one call
- **Deep Search $12 to $15 per 1,000** for multi-step research runs
- **Contents $1 per 1,000 pages** when you already have URLs and only need the text
- **Monitors $2 per 1,000** for scheduled searches watching a topic
- **$10 in credits every month**, plus a one-time $10 at signup, and rate limits of 10 QPS on the free Starter plan, 25 on Developer and 50 on Growth; Contents runs at 100 QPS on every plan

The inclusion of page text is the reason the headline numbers aren't directly comparable. Several alternatives in the $5-per-1,000 range return links and bill content on a separate meter, so your real cost depends on how many results you actually read. If your agent opens three of ten results, add three page fetches per search to whatever the search line says.

That cuts both ways for Firecrawl. Its search returns URLs and, optionally, scraped markdown from the same call, and every scraped result adds a credit on top of the 2-per-10-results charge. Work out your read rate before you compare headline prices; 👉 [see how the shared credit pool handles search plus scrape](https://firecrawl.link/frvps) is the calculation that decides your tier.

## How Firecrawl's credits meter

The published rates, from the pricing page and the billing docs:

- **Search: 2 credits per 10 results**, rounded up, so 11 results cost 4 credits
- **Scrape and crawl: 1 credit per page**
- **Map: 1 credit per call**
- **JSON, question or highlights output: +4 credits per page** on top of the base scrape
- **Monitor: 1 credit per page per check**, or a flat 7 credits per page per check with the deterministic-extraction engine
- **Interact: 2 to 7 credits per browser minute**, one-minute minimum
- **Failed scrapes aren't billed** when the request returns no result, but a page that answers with a 403 or 404 still lands in your response and costs 1 credit

Three monthly scenarios, using the verified plan prices:

**10,000 searches at ten results, no scraping.** That's 20,000 credits. Hobby's 5,000 is too small, so you buy Standard at $99 and use a fifth of it, an effective **$9.90 per 1,000 searches**. Exa Auto for the same volume is $70 and Lite is $40. Firecrawl is the expensive option at this size.

**40,000 searches at ten results, no scraping.** 80,000 credits, which fits Standard. Effective cost **$2.48 per 1,000**, against $280 on Exa Auto. The annual price of $83 pushes it to $2.08.

**15,000 searches plus 15,000 pages in JSON format.** Search contributes 30,000 credits and pages contribute 15,000 base plus 60,000 for the JSON surcharge, 105,000 in total. That's 5,000 credits past Standard and into Growth at $399. The JSON surcharge is what moves you, not the search.

Two break-even points fall out of the Standard price. At $99 a month, you need about **14,100 searches** before the effective price undercuts Exa Auto's $7, and about **24,750** before it undercuts Lite's $4. Every page you scrape out of the same pool raises those thresholds.

## Where Firecrawl loses to Exa

Firecrawl began as a scraper and added a search endpoint. It has no proprietary web index, and its own comparison pages list no semantic search mode. Those two absences set the boundary.

On quality, the Artificial Analysis Search Index gives Firecrawl 73, Exa's auto mode 80, Parallel's Advanced 83 and Fast 82, and Brave's LLM Context 75. On speed and entity accuracy, Exa ran its own benchmark on 2026-10-19 and published a median latency of 472 ms against 1.4 s for Firecrawl, with entity lookup accuracy of 75.5% against 41.6%. Those figures come from a vendor comparing itself to competitors, so treat the direction as informative and the exact gap as unconfirmed. Parallel's page makes the opposite claim on a different benchmark, with its Advanced mode at 87.0% against Exa Fast at 82.6% on AIMultiple's agentic search test. Different tests, different answers.

A third-party audit adds context on the other side of the ledger. Datacircle ran 98 test queries on 2026-10-27 and scored Exa at 56.7/100 overall, 92/100 on accuracy and 19th of 102 providers, while ranking Exa 55th of 67 on price among the most accurate vendors. Read that as Exa being accurate and expensive, which is exactly the profile that sends people looking for alternatives in the first place.

The practical consequence: if your agent's job is finding companies, people or papers with structured filters, Firecrawl has nothing to offer and Exa is the one to keep. If your agent's job is fetching pages and turning them into clean markdown, Firecrawl's 41.6% entity accuracy is irrelevant.

## Self-hosting and the AGPL question

Firecrawl is AGPL 3.0 and has 210,631 GitHub stars as of 2026-11-26, so you can run the whole thing on your own hardware. That removes the metered bill and replaces it with servers, queue management, proxy rotation, and the maintenance that keeps a crawler working as sites change. Nothing here is free in the sense of costing you nothing; you're trading dollars for engineering hours.

The licence has a second implication worth reading before you fork it. AGPL obligations trigger when users interact with a modified version over a network, which is the normal shape of an agent backend. If you plan to modify the code and expose it as a service, get the licence reviewed rather than assuming self-hosting equals unrestricted.

## Exa AI alternatives compared: the rest of the field

| Provider | Search, per 1,000 | Page content | Free allowance | Notes |
| --- | --- | --- | --- | --- |
| Parallel | $1 Turbo or Fast; $5 Basic or Advanced | Excerpts in every result; Extract $1/1,000 URLs | Up to $80 at signup, $5/mo with a card | 600 requests/min; Turbo ~200 ms, English and Japanese only |
| Brave Search API | $5 | LLM context included | $5 in credits monthly, card required | Own independent index, no fallback to Google or Bing; Answers $4/1,000 plus $5 per million tokens |
| Perplexity Search API | $5; $1 with Fast Search | Page text in each result | None listed | Up to five queries per request; 50 query units/sec |
| Tavily | $5 to $8 basic; $10 to $16 advanced | Optional raw content | 1,000 credits monthly | One credit per basic search at $0.008 pay as you go; extract, map and crawl included |
| Keenable | $4 pay as you go; $1 at 100+ RPS | Snippets up to 10,000 characters | 100,000 requests monthly, no card | Up to 50 results per call; claims p95 under 250 ms in US-East |
| Linkup | $5 to $6 | Fetch $1 to $6/1,000 | 4,000 queries | Flat per-request pricing |
| You.com | $5 | Contents $1/1,000 pages | 100 queries a day over MCP without a key; $10 credit | Low-latency web and news results |
| Ceramic.ai | $0.25 ($0.20 on Pro) | Result descriptions only | 1,000 queries | Lowest metered price on the list |
| Serper / SerpApi | $0.30 to $1 / $7.25 to $25 | None, raw Google results | 2,500 queries / 250 per month | Depend on scraping Google; no extracted text |

For a fully self-hosted stack, SearXNG (AGPL 3.0, 39,902 stars) handles search, Crawl4AI (Apache 2.0, 87,974 stars) turns pages into markdown, and Vane (MIT, 38,323 stars) generates cited answers over SearXNG. That combination replaces Exa's search, contents and answer endpoints, and leaves you owning the uptime.

## FAQ

**Can the free plan carry a prototype?**
Yes, within limits. 1,000 credits a month is about 500 ten-result searches, and the same pool pays for scrapes, so a pipeline that searches and then reads three results per query burns through it in roughly 100 queries. Fine for development, too small for anything with real traffic.

**Do search and scrape draw from the same credits?**
They do. One balance covers every endpoint, which means scraping the results of a search costs 1 credit per page on top of the 2 credits per 10 results. A search that scrapes all ten results costs 12 credits, not 2.

**I only want semantic search. Is Firecrawl the wrong choice?**
It's the wrong tool for that job. Exa runs neural search over an index it crawls itself, and Brave returns results from its own independent crawl using keyword matching. Those are the two options in this comparison with a proprietary index; Firecrawl returns results without publishing an index of its own.

**What if latency matters more than price?**
Exa's own benchmark puts Firecrawl's median at 1.4 s against 472 ms for Exa, and Parallel advertises roughly 200 ms for its Turbo mode. For an interactive interface, a second and a half per search shows up in the product. For a nightly batch job, it doesn't.

## How to decide

- **You need cheap links and nothing else:** Parallel's Fast and Turbo modes at $1 per 1,000, or Perplexity's Fast Search at the same price, undercut everything here.
- **Your searches turn into page reads, whole-site crawls or schema-shaped JSON:** Firecrawl is the fit, and Standard at $99 is the tier where the price starts working. Below about 14,000 searches a month, Exa Auto is still cheaper.
- **You need people, company or publication filters over a semantic index:** stay on Exa. Firecrawl's 41.6% entity accuracy in Exa's benchmark tells you what happens if you don't.
- **You need an independent index with zero data retention:** Brave, at $5 per 1,000 with a card on file.
- **You want to own the stack:** SearXNG plus Crawl4AI plus Vane, budgeted in engineering time.

Before you pick a paid tier, count three things from last month's logs: searches, pages actually read per search, and how many of those pages need JSON or highlights output. The JSON surcharge alone can push a 15,000-page workload from $99 to $399. Run the free credits against your real queries first; 👉 [test the search endpoint on the free 1,000 monthly credits before choosing a tier](https://firecrawl.link/frvps).
