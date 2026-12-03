# Apify Store — detailed means of profit

Verified Apify-specific income path: build web-scraping/automation Actors, publish them on Apify Store, earn when users run them. Creator keeps 80% of revenue minus platform usage costs; Apify keeps 20%.

---

## How it works (confirmed, from Apify docs)

An **Actor** is code (JavaScript, TypeScript, Python, or any Docker container) packaged with an `actor.json` manifest, input/output schemas, and a Dockerfile. Apify handles servers, scaling, storage, and scheduling. Every Actor gets an API, a UI, and integrations for free.

**Publishing to Apify Store** (docs.apify.com/actors/publishing/publish):
1. Accept the Store Publishing Terms and Conditions.
2. Build and run your Actor at least once.
3. Update your Actor README.
4. Define input and output schemas.
5. Set monetization in the Publishing tab (logo, description, sample output, output schema, permissions).
6. Select "Publish on Store."

If your Actor requires full permissions, or you want to publish more than 10 Actors, you must also verify your identity (KYC) before publishing.

**Source code:** hidden by default. Making it public makes you eligible for the Apify Open Source Fair Share program (additional payouts).

---

## Monetization models (confirmed)

| Model | How you charge | Who pays platform costs | Best for |
|-------|---------------|------------------------|----------|
| **Pay per event (PPE)** | Fixed price per event you define (each result, actor start, custom event) | Included in your price, or charged separately | Most paid Actors — 75.9% of the Store |
| **Pay per usage** | $0 from you; user pays only platform usage (compute, proxies, storage) | User pays in full | Free/utility Actors |
| **Rental** | Flat monthly fee | Included | Being retired — migrate to PPE |
| **Free** | $0 | User pays platform costs | Lead generation, ecosystem building |

**PPE pricing mechanics** (docs.apify.com/actors/monetize/pay-per-event):
- `apify-actor-start` synthetic event: charged once per GB of RAM allocated. 128 MB–1 GB = 1 event (~$0.00005); 4 GB = 4 events (~$0.0002).
- Custom events: e.g. "dataset item created," "external API call." You set price per event and discount tiers.
- Idempotency keys prevent double-charging on retries.

**Revenue split** (confirmed, multiple sources):
- You keep 80% of event revenue.
- Apify keeps 20%.
- Minus platform usage costs (compute units, proxy, storage, data transfer).
- Profit = (0.8 × revenue) − platform costs.
- If profit is negative on a run, that Actor's profit counts as $0 (per-Actor isolation; no cross-subsidization).

**Worked example** (reinventing.ai, 2026):
- Price: $5.00 per 1,000 results
- 50,000 paid results/month → $250 billed to users
- Apify 20%: $50
- Platform usage: $50
- You keep: $150

**Apify example pricing:** Instagram Scraper at $2.30 per 1,000 results (Starter plan). Google Trends Scraper at $1 per 1,000 results + platform usage.

---

## Payouts (confirmed, KYC required — flagged)

- **KYC mandatory:** Complete identity verification (government ID, proof of address, tax documentation) to become a Verified Creator and receive payouts. This conflicts with the no-KYC preference.
- **Payout schedule:** Invoices auto-generated on the 11th of each month (previous month's profit). Review/approve days 11–14 (auto-approved if no action). Payments released days 21–25.
- **Minimum payout:** $20 (PayPal/Wise); $100 (other methods, e.g., wire). Below threshold rolls over to next month. Below threshold for 12 consecutive months = forfeited.
- **Payouts only from legitimate users who have already paid.**

**Creator levels:**
- Creator (Unverified): publish your first Actor.
- Verified Creator: complete KYC — eligible for payouts.
- Partner Creator: Verified + quality score + service-level criteria; adjusted payout structure.

---

## Store landscape (confirmed)

From analysis of 54,025 public Apify Actors:
- **75.9% Pay per event** (41,003 Actors)
- **13.1% Free** (7,060 Actors)
- **11.0% Flat price per month** (5,962 Actors)

**Earnings data** (confirmed):
- Top independent creators: **$10,000+/month MRR** (help.apify.com, Oct 22, 2025).
- Many creators: **$1,000+/month** (same source).
- Over 300 community Actors generate >$1,000/mo; ~$2M total net paid to a few hundred creators in one month (unite.ai, Nov 18, 2026, Apify CEO interview).

**PPE dominance:** In one developer's 98-Actor catalog, PPE variants outperformed compute-time pricing 10 of 11 matched pairs (blog.apify.com, Jul 22, 2026). Compute-time pricing sunsets October 2026 → ship PPE-only.

**What actually sells** (Olivier Reynaud, 98 Actors, 6 months): Welcome to the Jungle, Skool, Storeleads, ZipRecruiter, Airbnb professional-host enrichment — not necessarily the obvious niche bets. Top performers were unexpected.

---

## Costs to build (confirmed)

- **Development:** $0 — build on your own laptop/old hardware. No GPU needed.
- **Apify platform:** Free plan includes $5 Store credit, 5 concurrent runs, 16 GB RAM. Starter $19/mo ($19 credit, 32 concurrent runs). Compute units: $0.2/CU (1 GB RAM/hour).
- **Actor development:** JavaScript, TypeScript, or Python. Templates available (web scraper, AI agent, API/data pipeline, browser automation). Web IDE available (no local setup). Apify CLI for local dev + `apify push` to deploy.
- **Git integration:** Connect a GitHub/GitLab/Bitbucket repo for automatic builds on push.

---

## Maintenance reality (confirmed)

From blog.apify.com (98 Actors, 6 months):
- "Building on Apify Store isn't passive income. It's a real product business with a maintenance backlog, customer support, monitoring obligations, and the occasional 2 am wake-up when a target site ships a redesign."
- Reserve ~2 hours/week for bug fixes, updates, and user support.
- Issue response time is public; under 12 hours earns repeat buyers; under 6 hours is a moat.
- Thorough README and documentation essential.
- Pricing changes: 14-day notice, limited to once per month.

---

## Step-by-step: your first paid Apify Actor

**Week 1 — Build one Actor**
1. Create an Apify account (free). Install Apify CLI or use the Web IDE.
2. Pick one vertical with public data you can scrape legally (jobs, real estate, e-commerce, local business directories). Check the site's ToS.
3. Use a template (e.g., Cheerio crawler, Playwright browser automation) or build from scratch.
4. Define a clean input schema (what the user provides) and output schema (what they get).
5. Run it locally, then `apify push` to deploy. Test on Apify's infrastructure.

**Week 2 — Prepare for Store**
6. Write a clear README: what it does, input/output examples, pricing explanation.
7. Add sample output. Add a logo and description.
8. Choose PPE pricing. Price per result or per event, not per compute unit. Example: "$2 per 1,000 leads."
9. Accept Store Publishing Terms. Publish on Store.

**Week 3–4 — First sales & KYC**
10. Complete KYC immediately (don't wait for your first invoice). Government ID + proof of address.
11. Set up payout method (PayPal/Wise $20 min; other $100 min).
12. Monitor runs, fix issues, respond to support tickets fast (<12 hours).
13. Iterate on pricing and quality score. Build a second Actor in a different vertical.

---

## Apify-specific verdict for this profile

| Factor | Verdict |
|--------|---------|
| Cost to start | $0 (software-only, your own hardware) |
| GPU needed | No |
| No-KYC | **NO** — KYC required for payouts (flagged) |
| Perpetual/recurring | Yes, while Actors run and users pay |
| Passive? | No — maintenance, support, site-breakage fixes |
| Verified earnings | $1,000–$10,000+/mo MRR for creators (multiple sources) |
| Best first step | Build one PPE Actor in one vertical; publish; KYC on day one |

**Bottom line:** Apify Store is a verified, real developer income path with published earnings data — but it requires KYC to get paid, and it's a product business (maintenance + support), not passive income. If you can accept KYC, it's one of the strongest $0-start, developer-fit options in this repo.

---

## Sources

- https://docs.apify.com/actors/publishing/publish — Publish your Actor (requirements, steps)
- https://docs.apify.com/actors/monetize/pay-per-event — Pay-per-event pricing model
- https://docs.apify.com/actors/store — Apify Store (pricing models, discounts)
- https://docs.apify.com/actors/monetize/monthly-payouts — Monthly payouts, KYC, minimums
- https://help.apify.com/en/articles/8684010-make-money-publishing-your-actors-on-apify-store — Make money publishing Actors
- https://help.apify.com/en/articles/10057167-how-developer-payouts-work — How developer payouts work
- https://apify.com/store-terms-and-conditions — Store Publishing Terms (creator levels, 80/20 split, minimums)
- https://apify.com/pricing — Apify platform pricing (compute units, plans)
- https://blog.apify.com/building-98-actors-on-apify-store/ — 98 Actors in 6 months (PPE vs compute-time, maintenance reality)
- https://www.unite.ai/jan-curn-co-founder-and-ceo-of-apify-interview-series/ — 300+ Actors >$1,000/mo, ~$2M paid to creators
- https://www.reddit.com/r/apify/comments/1v5ltmz/ — 54,025 Actor analysis (75.9% PPE distribution)
