# Means of Profit — Crypto + AI, prioritized by cost of entry

ProfitHopper master index. Every entry is labeled **Normal** (well-documented, mainstream route) or **Obscure** (niche / little-known / easy to miss). Entries are sorted by cost of entry: **$0 → Low → Capital-required**. Within each tier, Normal first, then Obscure.

All figures are labeled **confirmed** (published/source with date) or **estimate**. Nothing is financial or legal advice. "Perpetual" means recurring while you keep it running; it is not "set and forget" — see the honest filter at the end.

---

## How to read this

| Label | Meaning |
|-------|---------|
| **$0 entry** | No money required to start; software-only on hardware you already own |
| **Low entry** | Under ~$100 to start (Pi electricity, small VPS, cheap hardware) |
| **Capital-required** | Needs money to stake, lock, or buy before it pays |
| **Normal** | Mainstream, well-documented route |
| **Obscure** | Niche, little-known, easy-to-miss route |
| **confirmed** | Figure from a published source with an access date |
| **estimate** | Worked calculation or label-estimate, not a published rate |

---

## Tier 1 — $0 cost of entry (start here)

### Normal

#### 1. AI automation agency — missed-call text-back / lead follow-up
**What:** Build one automation (n8n + model API + phone number) that answers missed calls and follows up web leads within 5 minutes for a local business. Charge a setup fee plus a monthly retainer to keep it running and tuned.
**Perpetual:** Yes — monthly retainer while the client pays.
**Confirmed pricing:** Setup $1,500–$5,000; retainer $500–$1,500/mo per small client (automatonagency.com, Oct 20 2026; cloudmotiv.ai, 2026). One surveyed agency: $500/mo "to run one system" after a sprint; base fee + $45/qualified lead (skillmammoth.com, Oct 29 2026). Typical first-client bill ~$4,000 build then ~$900–$1,080/mo all-in; break-even ~month 3.
**Cost to start:** $0 — self-hosted n8n on an old laptop/Pi, free-tier model API for demo, your own phone number. No GPU.
**No-KYC:** Yes to build and demo; collecting from US clients may need a business entity/bank account (standard, not crypto-specific).
**First step:** Pick one niche (roofing, dental, HVAC, auto repair). Talk to 5 owners; write down their exact words about missed calls/slow follow-up. Build one demo on a fake business, record a 2-minute video. Offer a 30-day paid pilot with one measurable result.

#### 2. Solo AI-delivered service
**What:** Use n8n + agents to deliver content drafting, research, bookkeeping prep, or social-media management faster than a solo freelancer. Clients pay for the result; agents are your internal team; you review every output.
**Perpetual:** Yes — recurring clients.
**Cost to start:** $0.
**No-KYC:** Yes (standard client billing).
**First step:** Pick a service skill you already have. Build one agent workflow that drafts a deliverable. Offer a paid pilot to one client.

#### 3. DePIN bandwidth stack (Grass + Nodepay + Pawns.app / Honeygain)
**What:** Install bandwidth-sharing apps on an always-on Raspberry Pi / mini PC / laptop at home. Stack multiple projects on one residential IP.
**Perpetual:** Yes while you run the nodes and the networks pay. Pay is uneven and demand-dependent — not a salary.
**Confirmed earnings:** Grass $10–$35/mo per active residential IP ($0.35–$1.20/day); Tier 1 premium fiber $22–$38/mo; Tier 2 cable/DSL $14–$22/mo (finanstry.com, coinpaprika.com, 2026). Nodepay $5–$25/mo per residential IP (always-on mini PC/fiber at top end); $4–$9/mo for 12–16 hrs/day single PC (finanstry.com, 2026). Pawns.app $0.20/GB routed (grass.io learn page).
**Repo cross-check:** Bandwidth stack on one home IP on a Pi = gross $10–$25/mo ($0.33–$0.83/day) − Pi $0.65/mo electricity = net **+$0.31 to +$0.81/day** (automatable-tasks-profitable-nodes report, estimate).
**Cost to start:** $0 — software-only on hardware already on; Pi electricity ~$0.65/mo is the only cost.
**No-KYC:** Protocol-level generally no-KYC; cashing to fiat via exchange triggers KYC.
**First step:** Install Grass + Nodepay on an always-on Pi or mini PC with a residential IP. Do not buy gear expecting quick payback.

#### 4. Apify Store Actors — build once, earn when users run you (NORMAL, detailed guide in source-apify-store.md)
**What:** Build a web-scraping/automation Actor (JavaScript, TypeScript, Python, or Docker), publish it on Apify Store, and earn every time a user runs it. You set pricing (pay-per-result, pay-per-event, pay-per-usage, rental); Apify bills users and pays you monthly.
**Perpetual:** Yes — recurring revenue while Actors run and users pay. **Not passive:** it's a product business with maintenance, support, and monitoring (~2 hrs/week). Target-site redesigns break Actors.
**Confirmed earnings:** Top independent creators $10,000+/mo MRR; many creators $1,000+/mo (help.apify.com, Oct 22 2025). Over 300 community Actors >$1,000/mo; ~$2M net paid to a few hundred creators in one month (unite.ai, Nov 18 2026).
**Revenue split:** You keep 80% of event revenue; Apify keeps 20%; minus platform usage costs. Profit = (0.8 × revenue) − platform costs.
**Pricing models:** Pay per event (75.9% of Store Actors), Pay per usage, Rental (being retired), Free.
**Example math:** $5.00 per 1,000 results × 50,000 results/mo = $250 billed → Apify 20% ($50) → platform usage ($50) → you keep $150 (reinventing.ai, 2026).
**Cost to start:** $0 — build on your own laptop/old hardware. No GPU. Free Apify plan includes $5 Store credit, 5 concurrent runs, 16 GB RAM.
**No-KYC:** **NO** — KYC (government ID, proof of address, tax docs) is required to receive payouts (Apify Store Publishing Terms, Sep 15 2026). This conflicts with the no-KYC preference.
**Payouts:** Monthly. Invoices on the 11th; payments released 21st–25th. Minimum $20 (PayPal/Wise) or $100 (other methods). Below threshold rolls over; 12 months below = forfeited.
**First step:** Pick one vertical with public data you can scrape legally. Build one Actor using a template (Cheerio crawler, Playwright, etc.). Define input/output schemas. Run locally, `apify push` to deploy. Accept Store Publishing Terms and publish. Complete KYC on day one (don't wait for your first invoice). Price per result/event, not per compute unit. Reserve ~2 hrs/week for maintenance and support.
See `research_notes/ai-automation-perpetual-income-20261203/notes/source-apify-store.md` for the full step-by-step guide.

### Obscure

#### 4. x402 pay-per-call / agent economy
**What:** Expose a paid API endpoint (x402 standard) that AI agents call per-use; you get paid in USDC per call.
**Perpetual:** Yes while agents call your endpoint.
**Cost to start:** $0 — software-only.
**No-KYC:** Yes (crypto-native, USDC).
**Status:** Emerging / limited documented earnings. Listed as obscure because real per-operator income figures are not yet published. See `research_notes/obscure-crypto-ways-missed-check-20261203-0009/notes/source-01-x402-agent-economy.md`.

#### 5. Brave Rewards
**What:** Earn BAT for viewing privacy-preserving ads in Brave Browser; tip creators or withdraw.
**Perpetual:** Small recurring while you browse.
**Cost to start:** $0.
**No-KYC:** Generally yes for small amounts; withdrawal may trigger KYC.
**Status:** Obscure, modest earnings. See `research_notes/obscure-crypto-ways-missed-check-20261203-0009/`.

#### 6. Mysterium VPN node
**What:** Run a Mysterium residential VPN node; earn MYST for bandwidth relayed.
**Perpetual:** Yes while running.
**Cost to start:** $0 — software on existing hardware.
**No-KYC:** Yes.
**Status:** Obscure; earnings are small and uneven. See `research_notes/obscure-crypto-ways-missed-check-20261203-0009/notes/source-04-nodes-compute-dvpn.md`.

#### 7. Sensor DePIN (ADS-B / weather / mapping)
**What:** Run a sensor node (ads-b exchange, weather station, mapping) that sells verified real-world data to a DePIN network.
**Perpetual:** Yes while reporting.
**Cost to start:** $0–low depending on sensor; some need a $20–$100 receiver.
**No-KYC:** Generally yes.
**Status:** Obscure; per-node earnings not well published. See `research_notes/obscure-crypto-ways-missed-check-20261203-0009/notes/source-02-sensor-depin.md`.

#### 8. Referral / affiliate crypto programs (no purchase required)
**What:** Earn crypto for referring users to exchanges, wallets, or DeFi apps — no purchase by you or the referee required.
**Perpetual:** Recurring while referees remain active.
**Cost to start:** $0.
**No-KYC:** Program-level often yes; payout may trigger KYC.
**Status:** Obscure; payouts vary widely and many programs have KYC at withdrawal.

---

## Tier 2 — Low cost of entry (under ~$100 to start)

### Normal

#### 9. Raspberry Pi / mini PC bandwidth node
**What:** Same as DePIN bandwidth stack (entry #3), broken out because Pi electricity is the only real cost.
**Perpetual:** Yes while running.
**Confirmed:** Net +$0.31 to +$0.81/day on one home IP (repo estimate); Grass $10–$35/mo/IP.
**Cost to start:** ~$0.65/mo Pi electricity (if you already own the Pi). Buying a Pi is low-entry but **not recommended** — don't buy gear expecting quick payback.

### Obscure

#### 10. Monero CPU mining on existing hardware
**What:** Mine Monero (RandomX) with XMRig + P2Pool on a laptop/desktop already running.
**Perpetual:** Yes while mining.
**Confirmed:** ~$5–$15/mo on a PC already on; Ryzen 9 9950X ~$13 net/mo at 10¢/kWh (Monerica, Nov 27 2026; ypool, Oct 9 2026). Raspberry Pi / ESP32: <$1/yr — economically negative (GoMining blog).
**Cost to start:** $0 if a PC is already on; buying a CPU just for mining is unlikely to pay for itself.
**No-KYC:** Yes (P2Pool, 0% fee, no pool wallet).
**Verdict:** Often net-negative at US electricity rates; only worthwhile if electricity is effectively free. Listed low-entry because a Pi/ESP32 costs almost nothing but earns <$1/yr.

#### 11. Small VPS bandwidth node
**What:** Run bandwidth DePIN nodes on a cheap datacenter VPS.
**Perpetual:** Yes while running.
**Cost to start:** $3.50–$6/mo VPS.
**Verdict:** Usually net-negative — VPS IPs are filtered ($0.02–$0.05/GB vs $0.15–$0.25/GB residential). Net −$3 to +$4.50/mo. **Skip.**

---

## Tier 3 — Capital-required (money to start)

### Normal

#### 12. Liquid staking (ETH / SOL / ATOM / TON)
**What:** Deposit crypto into a liquid-staking protocol (Lido stETH, Rocket Pool rETH, Jito jitoSOL, Marinade mSOL); earn network issuance + fees.
**Perpetual:** Yes while staked.
**Confirmed real yield (reward minus new token supply):** ETH ~+1.7%, SOL ~+1.6%, ATOM ~+7%, TON ~+12% (earnpark.com, Nov 13 2026; blockchainreporter.net, Nov 23 2026). Upshift.finance (Nov 5 2026): ETH 2.24%–2.63%, SOL liquid staking 4.70%–4.79%.
**Cost to start:** Capital to stake (any amount via pools; 32 ETH for solo Ethereum validator).
**No-KYC:** Protocol-level no-KYC (self-custody); fiat on/off-ramp almost always triggers KYC.
**Token price risk:** Separate from yield.

#### 13. Restaking (ETH via EigenLayer / EtherFi weETH)
**What:** Restake staked ETH to secure additional services (AVSs); earn base ETH yield + restaking yield.
**Perpetual:** Yes while restaked.
**Confirmed:** 4–8% APY (denntech.io, 2026).
**Risk:** Ethereum staking risk + EigenLayer AVS slashing risk + EtherFi smart-contract risk.
**Cost to start:** Capital to stake ETH.

### Obscure

#### 14. Franklin BENJI (retail US RWA)
**What:** Tokenized money-market fund; $20 minimum after KYC, ~3.5% APY (~$0.70/yr per $20).
**Perpetual:** Yes while holding.
**Cost to start:** $20 minimum.
**No-KYC:** NO — KYC required.
**Status:** Only verified retail US RWA option found. Most RWA (BUIDL $5M min, OUSG/USYC/USTB $100K min) is capital + KYC + accredited-only.

#### 15. Lightning routing node
**What:** Route Bitcoin Lightning payments through funded channels; earn small routing fees.
**Perpetual:** Yes while channels are funded and routing traffic.
**Cost to start:** Meaningful BTC locked in channels — a $0 person earns $0.
**No-KYC:** Technically yes; fiat on/off-ramp triggers KYC.
**Verdict:** Fits home-Pi/no-KYC profile, but capital-gated.

---

## Verified dead ends (do not pursue)

| Path | Reason |
|------|--------|
| Autonomous "agent fleet" income bots | Agents left alone in published tests made $0–~$200; no verified case of a bought fleet earning by itself (doesitpay.org, Oct 10 2026). Bottleneck Labs: 7 models, $300 each, computer + bank account → 2,797 emails, $0 revenue. Andon Labs AI-run shop: not profitable after ~5 months despite human staff. |
| BTC / LTC / DOGE mining at US home rates | Loses money; needs ASIC + cheap power. |
| Full nodes on BTC / LTC / DOGE / XMR | Pay $0. |
| Chainlink / Gelato keeper nodes | You pay gas + premium; Gelato Web3 Functions shut down Mar 31, 2026. |
| GMX V2 keepers | Permissioned — cannot self-join. |
| DePIN GPU compute (RTX 4090 $90–$210/mo) | User has no GPU — not applicable. |
| RWA at $0 | No verified $0 path; BUIDL $5M min, Franklin BENJI $20 min + KYC. |
| Small VPS bandwidth node | Datacenter IPs filtered → usually net-negative. |

---

## Honest filter (read before starting)

1. **AI agents left alone do not make money.** Published tests show agent fleets making nothing to ~$200. The verified money goes to people *selling* tools/setups/teaching to agent users — not to agent fleets running alone. **Do not buy "autonomous income" bots.**
2. **"Passive income from AI agents is mostly a time dividend."** Agents help you produce more; they don't pay you while you sleep unless you built a product (Apify Actor) or run a retainer service (AI automation agency).
3. **Apify requires KYC to get paid.** You must complete identity verification to receive payouts (Apify Store Publishing Terms, Sep 15 2026). This conflicts with the no-KYC preference.
4. **No off-ramp / tax plan for no-KYC income was verified.** Converting crypto to fiat via an exchange almost always triggers KYC.
5. **Nothing is "set and forget."** Even DePIN nodes need uptime monitoring; agency clients need monthly fixes; Apify Actors break when target sites redesign.

---

## Recommended priority order for this profile ($0 start, developer, no GPU, no-KYC preference)

| # | Path | Tier | Type | Verified earnings | First step |
|---|------|------|------|-------------------|------------|
| 1 | AI automation agency | $0 | Active → retainer | $500–$1,500/mo per small client | Pick 1 niche; talk to 5 owners; build demo; paid pilot |
| 2 | DePIN bandwidth stack | $0 | Passive-ish | +$0.31–$0.81/day net per home IP | Install Grass + Nodepay on always-on Pi/mini PC |
| 3 | Solo AI-delivered service | $0 | Active → clients | Varies by skill/rate | Sell one result you can deliver faster with agents |
| 4 | Apify Store Actors | $0 | Product → recurring | $1,000–$10,000+/mo MRR (top creators) | Build 1 public Actor; price per result; publish (KYC required to payout) |
| 5 | Liquid staking | Capital | Passive | ETH ~+1.7%, SOL ~+1.6%, ATOM ~+7%, TON ~+12% real | Needs capital — not for $0 user |

**Bottom line:** The only positive, $0-start, no-KYC, developer-fit path that scales past pocket change is **#1 — selling an AI-automation outcome to local businesses on setup + monthly retainer.** DePIN bandwidth is a real but small (+$0.31–$0.81/day) stackable floor. Crypto staking pays positively but requires capital. Autonomous agent bots are a verified dead end.

---

## Source files

Deep-research source notes live under `research_notes/`:
- `ai-automation-perpetual-income-20261203/` — AI/automation income (this plan's primary source)
- `automatable-tasks-profitable-nodes-20261202-2355/` — DePIN bandwidth / Pi node math
- `other-keepers-you-can-run-20261203-0015/` — keeper/liquidation/mining verdicts
- `obscure-crypto-ways-missed-check-20261203-0009/` — obscure methods (x402, Brave, Mysterium, sensor DePIN)
- `crypto-infrastructure-income-20261203-0029/` — staking/restaking/RWA infrastructure
- `2026-blogs-forums-crypto-money-20261203-0027/` — Reddit/blog first-hand reports
- `tokenized-platforms-gaming-20261203-0034/` — token launch / gaming (capital-required)

All URLs and access dates are in `research_notes/ai-automation-perpetual-income-20261203/notes/sources-all.md`.
