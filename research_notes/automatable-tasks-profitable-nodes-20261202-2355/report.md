# Automatable Tasks & Low-Cost Node / Infrastructure Income in Crypto — Dec 2, 2026
## For: US-based user, $0 to start, no GPU, no trading, profit after costs
## Updated: hardware (Pi / old laptops / ESP32 / cheap servers) + $20–30/day test + full-cost rule

## Summary — answer first

**No option verified in Dec 2026 reliably puts a $0-start US user into meaningful profit after costs.** The honest ranking is: (1) claim money already earned, (2) $0 bandwidth-sharing apps that pay cash, not crypto, at a few dollars a month, (3) free points apps that currently pay ~$0–cents a month in tokens. Everything that pays real monthly income in this mission — validators, GPU miners, Helium hotspots, RPC/storage/compute selling — needs hardware, stake, a VPS, or customers the user does not have, and costs more than it earns at $0 start.

### $20–30/day target — verdict first (new, 2 Dec 2026)

**No automated / node option the user can run from home on his own hardware realistically reaches $20–30/day net. Not one.** $20/day = $600/month; $30/day = $900/month net.

- **Best home option, net: bandwidth stack on a Raspberry Pi, ~$0.31–$0.81/day net** ($10–$25/month gross, minus ~$0.65/month Pi electricity). That is **1.5–4% of the $20 target — 25–60× short**.
- Next best honest estimates: Wingbits ~$1.18–$2.38/day (estimate only, needs $200–$400 SDR/antenna + NFT), Anyone ~$0–$1.65/day (estimate only, needs 100 ANYONE staked 180 days), Titan ~−$0.22 to +$0.87/day. All still **8–60× short**.
- **The only two categories that even touch $20/day both fail on this user's hardware:** (a) a **Helium Mobile hotspot in a genuinely busy commercial venue** (grocery store / gym / transit / stadium, moving hundreds of GB/day, $10–$30/day gross in a secondary estimate) — needs a $1,750–$2,400+ hotspot, venue access and a negotiated multiplier; a home hotspot earns ~$0; (b) **renting out an H100 GPU at ~$20.70/day gross at 33.7% utilisation** — the user has no GPU, an H100 costs thousands, and a consumer RTX 4090 realistically nets ~$1.73/day (see §7).
- **Multiplying devices does not multiply earnings:** bandwidth apps pay per residential IP / per traffic demand, not per device. Running the same apps on several Pis / laptops behind one home IP does not create several incomes, and running them on datacentre/VPS IPs is filtered/scored at 0. Reaching $20/day by adding accounts, proxies, VPNs or VMs would require violating the platforms' terms (Sybil / multi-accounting) and risks bans and clawback — see §1 and §7.
- **Full-cost rule (user update, 2 Dec 2026):** the home computers will be fired up *just for this* — they are **not** already on 24/7. So every figure below counts **full electricity**, not sunk cost. A setup only counts as profitable if earnings beat the full cost of powering that machine (plus any VPS / stake / fees). Under that rule: a Pi stays profitable for bandwidth sharing (electricity ~$0.02/day); an old laptop at 30W stays marginally profitable at the high end of bandwidth earnings (~$0.20–$0.70/day) but at 50–100W it is borderline to net-negative; an ESP32 mining Duino-Coin is **net-negative** (~−$0.006 to −$0.008/day) despite using only 1.5–2W, because its earnings are even smaller; and Bitcoin/Ethereum full nodes and n8n monitoring earn $0, so they are net-negative if a machine is powered up just to run them.

- **Best $0 action, if applicable: claim Grass Stage 2 USDC before 22 Jan 2027** — but only if the user already earned Network Points 14 Oct 2024–8 Jun 2026. Running Grass now does **not** count toward Stage 2, and the next phase is unannounced. Average payout was ~$0.48 per user (see §3, arithmetic from published totals — not a promise for any individual).
- **Best ongoing $0 earner: Honeygain / Pawns.app / EarnApp bandwidth sharing** — $0 cost, phone/Android+iOS for Pawns, published ~$0.10–$0.20/GB, realistic $1–$15/month per device in secondary reviews (estimate, location-dependent). This is the only category with a published per-GB cash rate and a payout in Dec 2026.
- **Do not spend on a VPS to run DePIN nodes.** A $4–$6/month VPS is the cheapest paid route, but datacentre/VPS IPs are filtered/scored at 0 for Grass-type networks, and multi-account / proxy / VM use is a ban trigger. A VPS therefore usually *reduces* eligibility while adding cost.
- **Do not buy stake/hardware for validators or GPU nodes.** Ethereum needs 32 ETH; Solana needs ~40,000–100,000+ SOL staked to break even after Alpenglow; FLOP needs a ≥16 GB VRAM GPU + ≥10,000 FLOP stake; GenLayer needs an 8-core/16 GB server + 42,000 test GEN and has no mainnet date; Dendra's full node explicitly earns nothing.

Confidence: **High** for Grass Stage 2 terms, Gradient/DAWN/Pipe pivots/ends, validator/GPU hardware and stake minima (primary docs / official posts), and for the $20–30/day verdict (the gap is 8–60×, not marginal — it survives any plausible error in the secondary earnings estimates). **Medium** for bandwidth-app monthly earnings and Nodle/Roam (secondary estimates, no published conversion). **Low / unconfirmed** for Bless, Nodepay and most pre-token points — no published points→token conversion exists.

All prices/amounts below are as read 2 Dec 2026 unless dated otherwise. "Verified live" = opened in browser on 2 Dec 2026; "index" = search-result text read 2 Dec 2026.

---

## Findings

### 1. Automatable task work — legitimate vs bannable automation

#### What can be automated legitimately

| Legitimate automation | What it does | Cost | Why it is allowed |
|---|---|---|---|
| **Scheduled reminders / calendar alerts** for claim windows, snapshots, quest deadlines | e.g. Grass claim deadline 22 Jan 2027; Galxe claim until 15 Dec 2026 | $0 | No interaction with the platform; you still do the task yourself |
| **Read-only monitoring / alerts** — RSS, official docs/API, price, wallet-balance watcher | n8n workflow polling CoinGecko public API (no key), Jupiter API, or a public RPC; Telegram/Discord alert on threshold, with cooldown/dedup | $0 self-hosted on Oracle Always Free (see §5) or ~$4–$6/mo VPS | Reads public data; does not submit, vote, like, claim or transact for you |
| **Airdrop/quest radar** — fetch DefiLlama tokenless-project list, airdrops.io / AirdropAlert listings, score with an LLM, send a digest | Example in Oct 2026: n8n, 27-node workflow, every 6h, Gemini free tier, Telegram digest for scores ≥6/10; no wallet tools | $0 (free tiers) | Research, not participation; human still checks the official page and does the task |
| **Task router / triage** — spreadsheet or n8n sheet that ranks open quests by published reward, deadline, gas/KYC cost, and time needed, and drops anything below a $/hour floor | Saves time choosing; does not do the quest | $0 | Decision support only |
| **Officially provided clients running in the background** — Grass Android/desktop app, Bless extension, Nodle app, Roam app, Honeygain/Pawns | The app itself shares bandwidth / BLE / Wi-Fi as designed, on one real device, one account, residential IP | $0 | This is the intended use; the "automation" is the product |
| **API use where the platform publishes an API and allows it** | e.g. Galxe public GraphQL API for *reading* campaign data (historical) | $0 | Read-only; still subject to rate limits |

Sources: n8n crypto price alerts, no API key, free workflow — https://dev.to/relaybrook/crypto-price-alerts-with-n8n-and-coingecko-no-api-key-free-workflow-1hp8 (index); n8n Telegram-alert bundle incl. Solana wallet watcher and price alert — https://community.n8n.io/t/5-telegram-alert-n8n-workflows-in-one-bundle-monitoring-leads-crypto/308586 (index); airdrop-radar video summary, Oct 2026 — search result, Facebook reel 28 Oct 2026 (index, low confidence on details).

#### What gets accounts banned / rewards voided — do not do

- **Auto-claims, auto-quests, bots/scripts that complete tasks, auto-like/follow/retweet, auto-comments, quiz solvers, CAPTCHA solving.** Airdrop guides state: "Use automation only when the project rules expressly allow it. Automated claims, bulk wallets, trading bots, automated comments, and repeated tasks are often prohibited and may trigger rate limits or bans." — https://www.hotcoinex.com/en_US/learn/airdrop-farming-guide/ (index)
- **Multiple accounts / Sybil behaviour:** one person pretending to be many users. Signals projects use: shared funding source, near-identical transaction timing/values, one device fingerprint across accounts, circular transfers, immediate post-claim consolidation. — https://www.hotcoinex.com/en_US/learn/airdrop-farming-guide/ (index); https://www.airdropsfree.com/blog/avoid-getting-banned-airdrop-campaigns (index)
- **Multi-accounting, VMs, datacentre IPs, proxies, VPN to evade geo-blocking.** Blockvar's cross-project compilation (updated Jul 2026): red lines are multi-accounting; VM/device spoofing; datacentre IPs/proxies/IP pools; referral abuse. "The false-positive-avoidance formula: one account, one human, one independent network egress, official client, no VPN." Grass specifically flags datacentre IPs and VPN traffic, and its terms allow permanent disqualification / clawback for VPN geo-evasion. — https://blockvar.com/en/posts/why-depin-node-accounts-get-banned/ (index); Grass Stage 2 terms summary — https://airdrops.io/grass/ (index)
- **Running DePIN nodes on a VPS/RDP.** Secondary Grass guides report VPS/RDP nodes score 0 / are filtered out; Blockvar notes the same datacentre-IP rule. This matters because many "$5 VPS passive income" tutorials assume the opposite. Treat as **unconfirmed by Grass's own docs, but consistent across independent sources** — do not rely on a VPS for Grass/Bless-type earnings.
- **Fake / rented accounts, bulk scripts, VPN to access a restricted region.** — https://www.hotcoinex.com/en_US/learn/airdrop-farming-guide/ (index)
- **Third-party "farming bots"** (e.g. commercial bots advertising CAPTCHA solving, wallet rotation, residential proxies for Galxe/Zealy/Layer3) — these are the exact behaviours the platforms' anti-bot systems (CAPTCHA, social verification, wallet age, on-chain proof) are built to detect, and they can also steal cookies/keys/signatures. Do not install them.

**Quest-platform status change that kills a whole category:** Galxe announced 9 Nov 2026 it is folding into its Gravity blockchain and winding down Galxe Quest, Galxe ID and Galxe Passport. **Last day to join campaigns: 5 Dec 2026; rewards claimable until 15 Dec 2026; then read-only.** Layer3 and Zealy remain the boards for new campaigns (checked 11 Nov 2026). — https://flexe.io/blog/crypto-quest-platforms/ (index)

**No verified paid platform was found that allows a fully automated AI agent to do quests/tasks for pay.** Quest rewards are for human-verified, on-chain or social actions; automating the action is the ban case above. AI-agent task work, if it exists, is developer work (building the tools in §5), not automated quest farming.

### 2. Running nodes — costs, stake, earnings, break-even

| Node type | Hardware / VPS | Stake / lockup | Monthly cost | Realistic earnings | Break-even / verdict for $0 user |
|---|---|---|---|---|---|
| **Ethereum solo validator** | 8+ cores, 64 GB RAM, 4 TB NVMe, 25+ Mbps up | **32 ETH** (~$79,000 Oct 2026; ~$57,500 at $1,798 on 16 Nov 2026; ~$85,100 at $2,660 on 21 Sep 2026 — price-dependent) | $250–$400/mo hosting ($3,000–$4,800/yr) | ~2.45–2.58%/yr on 32 ETH ≈ 0.83 ETH/yr ≈ $2,200/yr at Sep 2026 prices, before costs | **Skip.** Capital, not income. Needs ~$60–85k. |
| **Solana validator** | 12 cores/24 threads, 256 GB RAM, 3× NVMe (1 TB accounts + 1 TB ledger + 500 GB snapshots), 2–10 Gbps | No minimum stake; vote account rent 0.027 SOL; but economics require stake | **~$44,000–$49,000/yr after Alpenglow** (0.8 SOL/epoch Validator Admission Ticket, ~292 SOL/yr, + $800–$1,200/mo bare metal). Before Alpenglow ~$94,000–$107,000/yr | At 5% fee, 100,000 SOL staked ≈ 670 SOL/yr revenue; 50,000 SOL ≈ 335 SOL/yr | **Skip.** ~40,000 SOL needed just for the ticket at 5% fee; >100,000 SOL to cover $60k/yr costs. Alpenglow activated 21 Oct 2026 (epoch 1064). |
| **GenLayer validator (testnet)** | 16 GB RAM, **128 GB swap**, 8 cores/16 threads, AMD64 only (ARM not supported), 128 GB+ SSD, 100 Mbps (1 Gbps rec), Linux/Docker/Python 3.10+, GPU not required (hosted LLM allowed) | **42,000 test GEN** minimum self-stake (faucet 100 test GEN/claim); 7-epoch unbonding | VPS capable of that spec: ~€10–€30+/mo (no $4 VPS meets 16 GB/128 GB swap comfortably); LLM provider cost if hosted | **$0 confirmed.** No token, no mainnet/TGE date ("THE DAY" undated); mainnet seats go to Pre-Mainnet Staking points leaderboard (1 point/GEN/day) + ≥30 days running a Clarke testnet node | **Skip for profit.** Phone-infeasible, no pay date. **Pi: NO** (ARM not supported). |
| **Ritual / Infernet node** | Developer machine; Infernet is a library/oracle, not a phone app | None published | $0–VPS cost if self-hosting | **$0 confirmed.** Gated testnet, no token, no mainnet date (Sep 2026) | **Skip for profit;** watch only. Airdrop 50M RITUAL (0.5% of 10B) is for *past* Infernet operators / Frenrug users / long-time community, sybil-filtered, no per-wallet amount. |
| **FLOP miner** | **≥16 GB VRAM GPU** (RTX 4090/5080/5090, H100/A100); public IP, NAT unsupported | **≥10,000 FLOP + capacity-exposure bond**, self-stake only | H100 rent ~$1,800/mo (spot, $2,500–$3,000 on some platforms; $2.85–$3.90/GPU-hour for term clusters Oct 2026); inference revenue in model ~$1,000/mo at 60% utilisation | Block reward modelled ~$15,000/mo in month 1 falling to ~$11,000 by month 4 *in the project's own model* — **model, not paid fact; no token/price exists yet** | **Skip.** No GPU, no stake, no token. Testnet opened 24 Nov 2026; mainnet targeted Q1 2027; public devnet earns nothing and does not count for airdrop. |
| **FLOP validator** | 8+ cores, **64 GB RAM (planning estimate; run doc says 32 GB)**, 4 TB NVMe, 1 Gbps redundant | Seat is 1.2M FLOP, up to 1,000 seats ranked on testnet; earning a seat not guaranteed | Host presets checked Nov 2026: **€180–€409/mo** (e.g. Hetzner AX102 €259/mo + €129 setup) × ~3 months testnet = €540–€1,227+ | **$0 confirmed.** No FLOP price/token yet | **Skip.** |
| **Dendra miner** | **NVIDIA GPU**, models text-8gb to text-48gb; Linux/WSL2 + Docker | Not stated as a token stake in the Start page; roadmap mentions minimum stake / slashing for miners (first 60 days holdback) | GPU + electricity + host | No published $/month rate; mainnet only launched 1 Dec 2026 | **Skip for phone user.** |
| **Dendra full node** | No GPU, Linux/WSL2 + Docker/Compose, port 26656 | **None** | $0 on own machine; VPS $4–$6/mo if rented | **$0 — explicitly: "A full node … earns nothing"** | **Skip for income** (useful only to follow the chain). Phone roles "planned", not live. Pi: possible in principle (Linux/Docker, no GPU), ESP32: no — earns $0 either way. |
| **Helium IoT hotspot** | Hotspot hardware **$200–$799** ($420–$799 new in one guide; $250–$499 indoor in another), <10 W | None | $1–$3/mo electricity | **$1–$5/mo most hotspots** (0.07–0.30 HNT/day at ~$0.51 HNT Oct 2026); some guides $0.20–$1.50/mo urban indoor | **Skip at $0 start.** Payback 10–18 months *only* in high-traffic urban spots in Feb 2026 data; now PoC is retired (see §3). |
| **Helium Mobile 5G hotspot** | **$1,750–$2,400+**, CBRS, outdoor mounting | None | $1–$3/mo electricity + host | $10–$80/mo in active areas (estimate); home suburb ~$0; busy venue $10–$30/**day** gross (estimate, see §7) | **Skip from home.** Only a busy venue touches $20/day, and the user has no venue. |
| **Pipe Firestarter node** | Host + storage + public HTTPS hostname, reverse proxy | **10,000 PIPE staked via LovePIPE**, invite-only, no public waitlist | VPS/host $5+/mo | **$0 — "Individual nodes receive no rewards or payouts"** (official docs) | **Skip.** |
| **Akash provider** | Min 8 cores, 16 GB RAM, 150 GB SSD, x86_64 only, Ubuntu, public IP + domain, Kubernetes | ~5 AKT deposit / bid escrow (~0.5 AKT/bid) | $500–$1,000 initial (small home lab) + $30–$50/mo; medium $5,000–$10,000 + $200–$500/mo | CPU $10–$100+/mo, GPU $100–$1,000+/mo *if rented* — but network GPU utilisation was **33.7% in Q1 2026** (84 of 334 GPUs rented), network lease revenue $253,250/quarter across all providers | **Skip.** No spare server, no GPU, utilisation too low. Homenode (beta 25 Feb 2026, RTX 3090/4090/5090/Pro 6000, 30% fee) assumes 80% utilisation — more than double actual network utilisation. |
| **Filecoin storage provider** | Datacentre-grade, sealing hardware | Pledge **~5.4 FIL/TiB locked**; 10 TiB needed to be eligible for block rewards (~100 FIL in older community guidance) | Hardware $5,000+ for a small miner; electricity ~5 W/TiB | ~0.1 FIL/TiB/mo (estimate, May 2026) | **Skip.** Minimum viable scale ~100 TiB; hobby 1–10 TiB "almost never profitable". |
| **Light / bandwidth extension (Grass/Bless/Nodepay)** | Phone / desktop / browser; residential IP | None | **$0** | See §3 — cents to a few $/mo, or points with no conversion | Only $0 category that is not loss-making. |

Sources: Everstake validator costs — https://everstake.com/resources/blog/cost-to-run-validator-node-by-network (index); Solana Compass validator revenue — https://solanacompass.com/staking/how-much-do-solana-validators-make (index); GenLayer docs, updated 25 Nov 2026 — https://docs.genlayer.com/validators/system-requirements (verified live); FLOP economics — https://ask.flop.finance/docs/miner-and-validator-economics (index); Dendra Start — https://dendranetwork.com/start/ (verified live); Pipe docs — https://docs.pipe.network/docs/nodes/mainnet.md (index); Akash hardware — https://akash.network/docs/providers/getting-started/hardware-requirements/ (index); Filecoin methodology, verified 22 May 2026 — https://www.depinly.io/methodology/filecoin (index).

**VPS price floor (for any node that *does* need a server):** Contabo €4.50/mo (4c/6 GB/100 GB NVMe), Hetzner €3.79–€5.49/mo (2c/4 GB), DigitalOcean $4/mo (1c/512 MB), Vultr $3.50/mo IPv6-only — checked Nov 2026. A $4 VPS does **not** meet GenLayer (16 GB), FLOP validator (64 GB), Solana (256 GB) or Ethereum (64 GB/4 TB) specs. — https://digitallab247.com/blog/cheapest-vps-hosting-2026/ (index); https://toolfio.com/blog/best-vps-hosting-providers-2026 (index)

### 3. Specific low-cost / free node options in 2026

| Option | Cost/mo | Earnings (confirmed vs estimate) | Break-even | KYC / US eligibility | Phone-only? | GPU/VPS/stake? | Profitable for this user? |
|---|---|---|---|---|---|---|---|
| **Grass — claim only** | $0 to claim (plus $0.15 Turnkey fee + Solana fee if using in-app wallet) | **Confirmed:** Network Point $0.0049 USDC; Uptime Point $0.00000007 USDC; 1M Network Points/day network-wide; total ~$2.95m over 602 days; ~$0.48/user average across 6.29m users (arithmetic, not per-user promise). GRASS token ~$0.37 on 2 Dec 2026, -37.5% in 30 days | Already $0 cost; claim is pure gain *if* eligible, unless fee > claim (Talika notes a typical small claim was $0.036, below the $0.15 fee) | US **not** in prohibited list (sanctioned states listed: Iran, Russia, Belarus, Afghanistan, Iraq, Syria, Myanmar, Venezuela, Zimbabwe, etc.); VPN geo-evasion = permanent disqualification | **Yes — Android app had 10x Network Points, highest-earning device** | No | **Yes, only as a claim — deadline 22 Jan 2027.** New running earns nothing toward Stage 2; next phase unannounced. |
| **Grass — run now** | $0 | **$0 confirmed for Stage 2; $ unknown for future.** No rate/date announced for post-8 Jun 2026 participation | n/a | Same as above | Yes | No | **No — speculative time only.** |
| **Bless** | $0 (extension/client) | **$0 confirmed in cash.** Incentivised-testnet uptime points; **no published points→BLESS conversion**. BLESS live: ~$0.0157 on 2 Dec 2026, TGE 23 Sep 2025, 10B supply. Secondary claims of $5–$25/mo (FinansTry) and "$90–$180/mo on a $5 VPS" (blog) are **unverified estimates / anecdotes — do not use for break-even** | $0 cost, so any future conversion >$0 is gain; but $0 is the confirmed present value | US is Tier 1 in that secondary estimate; no US block found in official sources checked | Extension is desktop/browser; no phone app confirmed as a node | No GPU; VPS optional and risky (datacentre IP) | **Marginal / lottery ticket.** Only free option still accruing points as of 4 Oct 2026. |
| **Nodepay** | $0 | **~$0.** NC ~$0.00026–$0.00029 on 2 Dec 2026, **-99.9% from ATH $0.3299** (Jan 2025), mcap ~$167k, -61.6% in 30 days. Project pivoted from bandwidth to Signal Engine crowd-prediction tasks | n/a | No US block found | App/extension | No | **No.** |
| **DAWN** | $0 (extension) | **$0 / no token.** Points system pivoted away Sep 2026; extension page no longer mentions points/token; earlier terms said points may never convert. USD.infra vault: 4.64% current APY / 9.3% expected, ~$10.3m TVL (4 Oct 2026) — **but eligible non-US persons only, VPN prohibited, can lose principal** | n/a | **US-blocked for the vault** | Extension is desktop | No | **No — skip.** Do not treat as a points farm. |
| **Gradient** | $0 | **$0. Ended.** Sentry Node Open Beta ended 28 Aug 2025 12:00 UTC; "Sentry Nodes no longer earn new Uptime or Taps rewards"; no token/TGE announced as of 25 Oct 2026 | n/a | n/a | Browser extension | No | **No — skip. Tutorials are outdated.** |
| **Roam** | $0 (app) | Points confirmed: add Wi-Fi 100 once + up to 12/day, check-in 10/day, referral 30. **No published points→ROAM conversion.** ROAM ~$0.009 (May 2026, -98% from $0.41 ATH). *Illustrative arithmetic only:* 660 points/mo (360 Wi-Fi + 300 check-ins) × illustrative 0.0005–0.004 ROAM/point = 0.33–2.64 ROAM ≈ **$0.003–$0.024/mo at $0.009** — not a published rate. Miner routers (Rainier MAX60 / Baker MAX30) cost money and are not $0 | $0 cost, so technically ≥$0, but cents at best | No US block found; eSIM covers 180+ countries | **Yes — phone-first, OpenRoaming** | No (miner hardware optional, paid) | **Marginal — cents.** |
| **Nodle** | $0 (app) | BLE node; rewards by time/Bluetooth/geographic coverage, daily pool shared. *Estimate:* $0.15–$4.50/mo typical, $0.10–$0.50 rural (FinansTry, low confidence). One user review 31 Jul 2026: 13,950 NODL ≈ **$3 in 3–4 years**. US Hot Zones expanded 1 Oct 2026 (USA, Brazil, France, Poland, Romania, Bulgaria) with boosted mission rewards | $0 cost | US publisher, US Hot Zone eligible | **Yes — phone-only by design** | No | **Marginal — $0–$5/mo estimate.** |
| **Helium (phone Mapper only)** | $0 (app) | $0.50–$3.00/mo (estimate, DePINly) for mapping; hotspot earnings in §2 | $0 | US | Yes, app only | No | **Marginal — $0–$3/mo estimate.** |
| **Honeygain / Pawns.app / EarnApp / PacketStream** (non-crypto cash, included because they are the $0 bandwidth alternative) | $0 | **Confirmed published rates:** Honeygain ~$0.10/GB, $20 min payout; PacketStream $0.10/GB, $5 min; Pawns $5 min, per-GB rate *not published for users* ($0.20/GB is the SDK/dev rate); EarnApp up to $10/IP/mo in US. *Estimates:* 1 device $5–$15/mo Honeygain; combined stack $10–$25/mo (secondary reviews) | At $0.10/GB: $5 needs 50 GB shared; $20 needs 200 GB | US Tier 1 (highest rates); PayPal/Venmo/ACH | Pawns iOS+Android; Honeygain Android (iOS via JumpTask mode in some guides — verify in app) | No | **Best ongoing $0 earner — yes, small profit.** |
| **Ritual** | $0 | $0 confirmed; no token/mainnet date | n/a | No US block found (founded in New York) | No — developer/testnet, Discord-gated | No GPU for testnet participation | **No for profit.** |
| **GenLayer** | VPS cost (see §2) | $0 confirmed | Never at $0 start | No US block stated | No | Server + test GEN | **No.** |
| **Dendra** | $0 node / GPU for miner | Node $0; miner rate unpublished | n/a | No US block found | Phone roles planned, not live | GPU for miner | **No.** |
| **FLOP** | GPU rent / validator host | $0 confirmed (no token) | Never at $0 start | No US block found | No | GPU + stake | **No.** |

Sources: Grass official — https://www.grass.io/learn/how-your-stage-2-rewards-allocation-works/ (verified live); Talika — https://www.talika.ai/signal/depin-data-networks-what-contributors-got-paid-2026 (index); Blockvar comparison — https://blockvar.com/en/posts/idle-depin-projects-comparison/ (verified live); DAWN — https://blockvar.com/en/posts/what-is-dawn-network-validator-extension-rewards/ (index); Gradient — https://boxmining.com/gradient-network-token-airdrop-guide/ (index); Roam methodology, verified 21 May 2026 — https://www.depinly.io/methodology/roam (index); Nodle docs — https://docs.nodle.com/nodle-app (index); Honeygain bandwidth apps — https://www.honeygain.com/blog/bandwidth-sharing-apps/ (index); Helium — https://millionminer.com/news/helium-mining-2026-complete-operator-guide (index) and https://www.bogusapy.com/2026/11/how-to-earn-hnt-helium-hotspots-after.html (index).

**Key dates:** Grass claim closes **22 Jan 2027**; Galxe last join **5 Dec 2026**, claim until **15 Dec 2026**; Gradient ended **28 Aug 2025**; DAWN vault live **22 Sep 2026**; Dendra mainnet **1 Dec 2026 12:00 UTC**; FLOP testnet opened **24 Nov 2026**, mainnet targeted Q1 2027; Helium PoC retired **Jul 2026** (HIP-149 passed 6 Jul 2026); Ritual Genesis 1000 opened **24 Jun 2026**.

### 4. Infrastructure-as-a-service / selling infrastructure

**Feasible without capital: almost nothing that pays.**

- **Selling RPC endpoints:** The market is Alchemy (Free 30M CU/mo; PAYG $0.52/1M CU), QuickNode ($49/mo entry; 10M credits 1-month trial), GetBlock (free 50k CU/day; $49/mo), Infura (Core free; Developer $50/mo), Chainstack ($49/mo). A $0 user can *use* the free tiers to build, but cannot *sell* an endpoint competitively: buyers need uptime/SLA, archive/trace, low latency, and support. Self-hosting a node to resell still needs the hardware in §2 (Ethereum full node: 64 GB RAM / 4 TB NVMe; Solana: 256 GB RAM). No buyer, no income. Pipe's own RPC pricing shows the price level: $20/30 days for ~5.7M calls — i.e. the whole market is low-price, high-volume, incumbent-dominated. — https://www.syntaqx.com/books/hosting-and-cloud/blockchain-nodes-and-validators (index); https://simpleswap.io/blog/best-rpc-node-providers-in-2026-7-platforms-compared-for-production-apps (index); https://pipe.network/pricing (index)
- **Indexers:** Same problem, plus building an indexer is skilled developer work; running one for others needs a synced node + database + hosting, and customers use The Graph / Alchemy's indexed APIs for free or cheap. No $0 path to paid customers was verified.
- **Storage:** Filecoin (§2) needs ~100 TiB and pledge; Pipe Firestarter needs 10,000 PIPE + invite and pays $0; Fil One / S3-style storage is a *buyer* product ($4.99/TB/mo), not a seller path for a phone user.
- **Compute:** Akash (§2) needs a server/Kubernetes/GPU and faces 33.7% GPU utilisation; Render / io.net / etc. all need a GPU the user does not have. No GPU = no compute to sell.
- **Home resources:** The only home resource that *does* sell at $0 is idle residential bandwidth (Honeygain/Pawns/Grass/Bless) and, in theory, idle phone BLE/Wi-Fi (Nodle/Roam) — see §3. Selling home bandwidth via a VPS does not work (datacentre IP filtered).
- **What *is* feasible without capital:** Use free tiers to *learn/build* (Oracle Always Free, Alchemy free RPC, n8n self-hosted) and sell the *skill* (building monitoring/alerting workflows for others) — that is freelance work, not passive node income, and is outside the "no trading, profit after costs" crypto-node scope. It is the only infrastructure path where $0 input can plausibly become $ output, and it requires programming time, not a node.

### 5. Automation tools a programmer could build — save time, do not fake activity

| Tool to build | How (free stack) | Cost | What it must NOT do |
|---|---|---|---|
| **Claim-deadline / snapshot alert bot** | n8n schedule trigger → fetch official docs pages (Grass, Galxe, Ritual, GenLayer) → hash text → Telegram/Discord alert on change; calendar entry for 22 Jan 2027, 15 Dec 2026 | $0 on Oracle Always Free (2 OCPU/12 GB Arm, cut 15 Jun 2026; idle-reclaim rule: <20% CPU/network/memory over 7 days) or $4–$6/mo VPS | Must not click "claim" or sign for the user |
| **Airdrop / quest radar** | n8n every 6h → DefiLlama API (tokenless projects) + airdrops.io RSS → LLM scoring (Gemini free tier) → digest for scores ≥6, with official link only; dedup 48h | $0 free tiers | Must not auto-complete quests, auto-follow, or submit transactions |
| **Price / wallet watcher** | CoinGecko `/simple/price` (no key) or Jupiter API → fire-once alert, re-arm on cross-back; Solana wallet watcher via public RPC, alert on balance move past threshold, with tx link | $0 | Read-only; no keys, no seed phrases, no signing in the workflow |
| **Task router / $/hour triage sheet** | Google Sheets + n8n: list open quests, published reward, gas, KYC, deadline; rank by (reward − gas) / minutes; auto-drop anything below floor or past deadline | $0 | Must not auto-submit or auto-claim |
| **Node-health monitor** (only if user already runs a node) | Uptime Kuma / Beszel on Oracle free tier; alert on downtime | $0 | Must not spoof uptime, fake device, or run multiple nodes from one host to farm |
| **Change watcher for ToS / reward rules** | Hash official docs/terms pages every 6h; alert on change (this is how Gradient/DAWN/Pipe pivots would have been caught early) | $0 | — |

Sources: n8n workflows — https://dev.to/relaybrook/crypto-price-alerts-with-n8n-and-coingecko-no-api-key-free-workflow-1hp8 (index); https://community.n8n.io/t/5-telegram-alert-n8n-workflows-in-one-bundle-monitoring-leads-crypto/308586 (index); Oracle free tier — https://dev.to/travenwest/what-you-can-self-host-on-oracle-cloud-free-tier-2026-3gfd (index).

**Phone-only feasibility of building:** n8n self-hosting needs a server (Oracle free tier signup needs a card for verification in most cases — verify at signup; do not enter payment if the mission is $0 and the user cannot). A phone can *receive* alerts and *use* the radar, but building/maintaining it is desktop work. A programmer with no server can still use n8n Cloud free trial / GitHub Actions (free tier) for scheduled read-only checks — verify current free-tier limits before relying on it.

**Full-cost note on §5 tools:** n8n / Uptime Kuma earn **$0 directly**. On a Pi the user fires up just for this, that is ~$0.65/month electricity for $0 income — net-negative in cash, positive only in time saved / claims not missed. Run them on a machine that is already on for another reason, or on a free tier, not on a dedicated powered-up laptop ($3.89–$6.48/month at 30–50W).

---

## 6. Hardware update — Pi / old laptops / ESP32 / cheap servers, at FULL cost

**Rule for this section (user update, 2 Dec 2026):** home computers will be fired up just for this; they are **not** already on 24/7. Count **full electricity**, not sunk cost. Electricity baseline: US average **18.16¢/kWh (Aug 2026, EIA)**. Formula: 1W running 24/7 = 0.72 kWh/month × $0.18 ≈ **$0.13/month per watt** (≈ $0.0043/day per watt). Use the user's actual $/kWh and measured watts if known — the watts below are published measurements, not the user's meter readings.

### 6.1 Electricity baselines (arithmetic from published watts)

| Machine | Watts (published) | Full cost 24/7 at $0.18/kWh | Per day |
|---|---|---|---|
| **Raspberry Pi 4 4GB** | idle 2.9W, mixed 4.3W, full 6.8W | $0.38–$0.88/mo | $0.013–$0.029/day |
| **Raspberry Pi 5 4GB** | idle 3.0W, mixed 5.5W, full 8.8W | $0.39–$1.14/mo; mixed ~$0.71/mo | $0.013–$0.038/day; mixed ~$0.024/day |
| **Old laptop, low / idle** | 5–30W idle | $0.65–$3.89/mo | $0.02–$0.13/day |
| **Old laptop, typical 30W** | 30W | **$3.89/mo** | **$0.13/day** |
| **Old laptop, standard 50W** | 50W | **$6.48/mo** | **$0.22/day** |
| **Old laptop / desktop, 100W** | 100W | **$12.96/mo** | **$0.43/day** |
| **ESP32** | 1.5–2W | $0.19–$0.26/mo | $0.006–$0.009/day |
| **Cheap internet server / VPS, if rented for this** | — | $3.50–$6/mo (VPS floor, §2) | $0.12–$0.20/day |

Sources: Pi watts + US 18.16¢/kWh — https://raspberry.tips/en/raspberry-pi-power-cost-calculator-what-does-your-pi-really-cost (index); laptop watts — https://howmanywatts.org/how-many-watts-does-a-laptop-use/ and https://www.wattstokwh.com/appliance/laptop/ (index). Charger rating is a ceiling, not continuous draw.

### 6.2 Hardware feasibility matrix (resource needs, Pi / ESP32 / old laptop / existing server)

| Option | Exact resource needs | Pi? | ESP32? | Old laptop / cheap x86 server? | Monthly cost (full) | Earnings | Net after full cost |
|---|---|---|---|---|---|---|---|
| **Bandwidth stack: Honeygain / Pawns / Traffmonetizer / Bitping / Repocket / MystNodes** | Light: <1 core, <1 GB RAM in practice (no official spec published for most); residential IP; uncapped broadband. MystNodes: official ARM builds for Pi 3/4/5, Docker/Linux/Windows/macOS. | **YES — best Pi use.** Byte-Yield Docker stack runs this set on ARM64 Pi. | **NO** — no ESP32 client. | **YES**, if laptop is low-power and screen off; **NO on a datacentre server/VPS IP** (filtered, $0.02–$0.05/GB vs $0.15–$0.25/GB residential). | Pi ~$0.65/mo; laptop 30W $3.89/mo, 50W $6.48/mo; VPS $3.50–$6/mo | $10–$25/mo combined stack (estimate); MystNodes always-on home node $8–$25/mo (official blog, estimate) | **Pi: +$9–$24/mo (+$0.31–$0.81/day). Laptop 30W: +$6–$21/mo. Laptop 50W: +$4–$19/mo. Laptop 100W: −$3 to +$12/mo (can be negative). VPS: −$3 to +$4.50/mo.** |
| **Grass (run now)** | Light bandwidth node, likely <1 GB RAM / 1 core (unconfirmed, no official Pi spec). PiLoader: arm64 native, runs official extension, Pi 3/4/5 64-bit. Unofficial Docker `mrcolorrain/grass` is multi-arch — **warning: unofficial, needs Grass user/password in env vars, security risk**. | **YES** via PiLoader; use official client, not the unofficial Docker image with credentials. | **NO** | **YES** (desktop app / extension) | Pi ~$0.65/mo; laptop $3.89–$6.48/mo | **$0 confirmed for future; no rate announced** | **Negative** (cost, $0 income) until/unless a future rate is announced. Claim only (§3). |
| **Bless** | Browser extension / Chromium container; no official ARM spec found. Byte-Yield runs Bless via Chromium on ARM64 Pi. | **POSSIBLE** via Chromium container, not officially specified. | **NO** | **YES** (desktop/browser) | Pi ~$0.65/mo; laptop $3.89–$6.48/mo | **$0 confirmed; no conversion** | **Negative now** (cost, $0 confirmed income). |
| **MystNodes / Mysterium** | Official Pi 3/4/5 builds; $0.04–$0.30/GB by service type (official blog). | **YES** | **NO** | **YES** | As bandwidth stack above | $8–$25/mo always-on home node; $2–$8/mo casual laptop (official blog, estimates) | **Pi: +$7–$24/mo. Laptop 30W: +$4–$21/mo.** |
| **Bitcoin Core full node** | 750 GB disk min, 2 GB RAM recommended (4–8 GB in practice), 740 GB initial download, ~150 GB upload/mo (5 GB/day). Sync 3–5 days on Pi 5 vs 10–14h desktop; 5–15W. | **YES (Pi 5; Pi 4 with ≥4 GB + ≥750 GB disk)** | **NO** | **YES** | Pi ~$0.65–$1.95/mo; laptop $3.89–$6.48/mo | **$0 — no reward for running a full node** | **Negative.** Sovereignty only. |
| **Ethereum full node (no stake)** | ethereum.org min: 2+ cores, **16 GB RAM (32 GB recommended)**, **4 TB NVMe** (1.7–2.2 TB full node Sep 2026; 400–650 GB with rolling expiry), 25+ Mbps. Ethereum-on-ARM min 8 GB RAM / 2 TB SSD, rec 16 GB / 4 TB NVMe, 4 cores ARM64 (8 rec); Geth sync <1 day on Pi 5 16GB per that documentation. | **Pi 5 16GB: YES (borderline). Pi 4 8GB: NO** vs official 16 GB min. | **NO** | **YES if ≥16 GB RAM + 2–4 TB SSD** | Pi ~$0.65/mo; laptop $3.89–$6.48/mo + SSD cost if not owned | **$0 without 32 ETH** | **Negative.** |
| **Helium DIY IoT hotspot (Pi)** | Pi 0/2/3/4 + RAK2287 LoRa concentrator + antenna, gateway-rs + packet forwarder, balena; onboarding via Helium CLI Wallet, 100,000 Data Credits (~$1) + SOL fees. | **YES, with concentrator/antenna purchase** (not $0 if not already owned) | **NO** | **YES** (same concentrator) | Pi ~$0.65/mo + hardware $200–$799 | $1–$5/mo (see §2); PoC retired 6 Jul 2026, data-transfer only | **Negative for years** after hardware purchase. |
| **Anyone Protocol relay** | Any device ≥2 GB RAM, consistent up/down, Docker amd64+arm64, ~1 GB memory, port TCP 9001 forwarded, min 10 Mbps. | **YES** | **NO** | **YES** | Pi ~$0.65/mo; laptop $3.89–$6.48/mo | **$0 without stake; $0–$50/mo (unverified estimate) only after 100 ANYONE locked per relay ≥180 days** | **Pi with stake: −$0.65 to +$49/mo (estimate, stake cost unvalued). Without stake: negative.** |
| **Wingbits ADS-B** | Pi 4+ + RTL-SDR + 1090 MHz antenna, Docker. SkyHex NFT needed for full rewards. | **YES (Pi 4+)** | **NO** | **YES** | Pi ~$0.65/mo; DIY hardware ~$200–$400, WB200 ~$495, MGW310 ~$1,095 | **$36–$72/mo (estimate only, token price not fixed, not verified Dec 2026)** | **Pi, if estimate true: +$35–$71/mo before hardware payback; hardware payback 3–11 months at $72/mo, 6–11 months at $36/mo.** |
| **Titan Network** | No official Docker; native Windows/macOS/Android; min storage 50 GB; no GPU. | **Pi via unofficial Chromium only** | **NO** | **YES (native app)** | Laptop $3.89–$6.48/mo | **$0–$30/mo (estimate); CashPilot grade F (1/20); no task assigned = $0** | **−$6.48 to +$26/mo; often negative.** |
| **GenLayer validator** | 16 GB RAM, **128 GB swap**, 8 cores/16 threads, **AMD64 only (ARM not supported)**, 128 GB+ SSD, 100 Mbps. | **NO** | **NO** | **YES if ≥16 GB RAM + 8 cores x86** — hardware is not the blocker; $0 pay + 42,000 test GEN + no mainnet date are | VPS/server €10–€30+/mo | **$0 confirmed** | **Negative.** |
| **FLOP / Solana / Ethereum validators** | FLOP: ≥16 GB VRAM GPU. Solana: 12 cores / 256 GB RAM. Ethereum validator: 32 ETH. | **NO** | **NO** | **NO** — old laptop / cheap server does not change the GPU/stake barrier | See §2 | $0 / model only | **Skip.** |
| **Dendra full node** | No GPU, Linux/Docker/Compose. Miner: NVIDIA GPU. | **POSSIBLE** (Linux/Docker, no GPU) | **NO** | **YES** | Pi ~$0.65/mo; laptop $3.89–$6.48/mo | **$0 by design** | **Negative.** |
| **Duino-Coin (ESP32)** | ESP32, 170–180 kH/s, 2 threads, 1.5–2W. Kolka target **10 DUCO/day** (v4.0, target not a guarantee). DUCO ~$0.0000643 (Sep 2026 screenshot). | n/a (Pi can run it too, but pointless) | **YES — the only ESP32-native earner found** | n/a | ESP32 $0.19–$0.26/mo | **$0.019/mo** (10 × $0.0000643 × 30, arithmetic) | **−$0.17 to −$0.24/mo (−$0.006 to −$0.008/day). Net loss under full-cost rule.** Educational only. |
| **The Orchard (ESP32-S3 sensor)** | ESP32-S3 environmental sensor, $JUICE Chia CAT, pre-alpha Jun 2026, Genesis Pass NFT required. | n/a | **YES (hardware), earnings $0** | n/a | ESP32 $0.19–$0.26/mo + NFT cost unknown | **$0 confirmed; no price/earnings published** | **Negative / speculative.** |
| **n8n / monitoring / radar (§5)** | n8n, Uptime Kuma run on Pi 4/5. | **YES — cheapest host if Pi already owned, but see full-cost rule** | **NO** | **YES** | Pi ~$0.65/mo vs $4–$6/mo VPS | **$0 direct** | **Negative in cash** (−$0.65/mo Pi; −$3.89–$6.48/mo laptop) — value is time saved / claims not missed, not income. |

Sources: hardware note — Pi watts https://raspberry.tips/en/raspberry-pi-power-cost-calculator-what-does-your-pi-really-cost; laptop watts https://howmanywatts.org/how-many-watts-does-a-laptop-use/ and https://www.wattstokwh.com/appliance/laptop/; Bitcoin Core https://www.sovrentech.io/blog/do-you-need-hardware-to-run-a-crypto-node and https://cloudminecrypto.com/learn/bitcoin-node; Ethereum https://ethereum.org/developers/docs/nodes-and-clients/run-a-node/ and https://ethereum-on-arm-documentation.readthedocs.io/en/latest/running-a-node/layer-1.html; Grass on Pi https://piloader.com/modules/grass and https://hub.docker.com/r/mrcolorrain/grass; Bless/Byte-Yield https://github.com/tadeh85/byte-yield/blob/HEAD/README.md; Helium Pi https://docs.helium.com/iot/packet-forwarders/balena/; Anyone https://www.anyone.io/mine and https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/anyone-protocol.md; Wingbits https://www.zeebrain.com/post/wingbits-explained and https://dev.to/helena_chandler_da00f81a3/tutorial-building-a-flight-tracking-node-with-wingbits-and-sdr-352j; Titan https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/titan.md; Duino-Coin https://deepwiki.com/duino-coin/duino-coin/1.1-supported-hardware and https://github.com/Gooseboy2234/Clarification-duino-coin; Orchard https://www.theorchard.network/; ESP32 mining https://androidexperto.com/crypto-mining-with-esp32/ — all index, read 2 Dec 2026.

**Hardware conclusions:** (1) The Pi is the only machine whose full electricity cost (~$0.02/day) is small enough that the tiny bandwidth earnings stay net-positive. (2) An old laptop is only worth powering up 24/7 for bandwidth if it draws ≤30W and earnings are at the high end — measure its actual idle watts (screen off) before committing; at 50–100W it eats most or all of the earnings. (3) A cheap internet server does **not** help DePIN earnings — datacentre IP is the problem, not the CPU. Its legitimate use is §5 tooling / learning, which earns $0. (4) ESP32 has essentially no income use: Duino-Coin is net-negative under full cost, and every other ESP32 crypto use found is educational, pre-alpha, or $0. (5) Nothing on Pi / ESP32 / old laptop changes the GPU, stake, or validator barriers in §2.

---

## 7. The $20–30/day test — can any home automated / node option reach it?

**Target:** $20/day = $600/month; $30/day = $900/month **net** after full electricity + VPS + stake/fees. All net figures below use the full-cost rule in §6 (Pi ~$0.65/mo, laptop 30W $3.89/mo, 50W $6.48/mo, ESP32 ~$0.22/mo, VPS $3.50–$6/mo, all at $0.18/kWh).

### 7.1 Ranked by net daily profit (best first) — home hardware only

| Rank | Option (home hardware) | Gross/day | Full cost/day | Net/day | % of $20 target | Can it reach $20–30/day? |
|---|---|---|---|---|---|---|
| 1 | **Bandwidth stack, one home IP, on Pi** (Honeygain+Pawns+EarnApp+Traffmonetizer+MystNodes) | $0.33–$0.83 | $0.02 | **+$0.31 to +$0.81** | 1.5–4% | **No — 25–60× short.** |
| 2 | **Wingbits ADS-B, Pi 4+ + SDR/antenna** (estimate only) | $1.20–$2.40 | $0.02 (+ $200–$400 hardware, NFT) | **+$1.18 to +$2.38** | 6–12% | **No — 8–17× short**, and the $36–$72/mo is an unverified estimate at an unfixed token price. |
| 3 | **Anyone relay, Pi, with 100 ANYONE staked 180 days** (estimate only) | $0–$1.67 | $0.02 (+ stake, unvalued) | **−$0.02 to +$1.65** | 0–8% | **No — 12× short at best; $0 without the stake.** |
| 4 | **Bandwidth stack, old laptop 30W** | $0.33–$0.83 | $0.13 | **+$0.20 to +$0.70** | 1–3.5% | **No — 29–100× short.** |
| 5 | **Titan, old laptop** (estimate only) | $0–$1.00 | $0.13–$0.22 | **−$0.22 to +$0.87** | 0–4% | **No — and can be net-negative.** |
| 6 | **Bless** (unverified $5–$25/mo; $90–$180/mo claim also unverified) | $0–$0.83 (or $3–$6 if the unverified claim were true) | $0.02 (Pi) | **−$0.02 to +$0.81** (max +$5.98 on the unverified claim) | 0–4% (30% on unverified claim) | **No — $0 confirmed; even the unverified best case is 3–7× short.** |
| 7 | **Nodle / Roam / Helium Mapper (phone)** | $0–$0.15 | $0 (phone already on) | **$0–$0.15** | 0–0.8% | **No.** |
| 8 | **Grass (run now)** | $0 confirmed (future rate unannounced) | $0.02 (Pi) | **−$0.02** | 0% | **No.** |
| 9 | **Bitcoin / Ethereum full node; n8n monitoring** | $0 | $0.02 (Pi) / $0.13–$0.22 (laptop) | **−$0.02 to −$0.22** | 0% | **No — net-negative by design.** |
| 10 | **Duino-Coin, ESP32** | $0.0006 | $0.006–$0.009 | **−$0.006 to −$0.008** | 0% | **No — net-negative.** |
| — | **Bandwidth stack on cheap server / VPS (datacentre IP)** | $0.10–$0.27 | $0.12–$0.20 | **−$0.10 to +$0.15** | 0–0.8% | **No — and Grass/Bless score 0 on a VPS IP.** |

### 7.2 Why the gap is structural, not a tuning problem — break-even math

- **Bandwidth at $0.10/GB (Honeygain, published):** $20/day needs **200 GB/day (6,000 GB/month)**; $30/day needs **300 GB/day (9,000 GB/month)**. Published/reported reality: a single device earns $0.29–$0.45/day (Honeygain review, https://ilmilog.com/honeygain-app-review/ — index, 2 Dec 2026: single device $0.30–$1.00/day, $20 payout in 3–6 months on one device; ~$0.45/day one device, $0.80 two devices in a medium US city), and Honeygain's own guide notes "some services count connections by IP address, so running the app on multiple devices using the same IP won't necessarily increase what you earn" (https://www.honeygain.com/blog/bandwidth-sharing/ — index). MystNodes' own blog puts an always-on home node at **$8–$25/month ($0.27–$0.83/day)** and a multi-node operator *across different locations/connections* at $25–$100+/month ($0.83–$3.33/day) (https://www.mystnodes.com/blog/how-much-can-you-earn-sharing-bandwidth — index). One home = one paid IP; the demand is the bottleneck, not the number of Pis.
- **Grass pool:** the entire network was paid **$4,900/day** (1M Network Points/day × $0.0049 USDC, Stage 2). The top 150,000 users received ~90% of traffic, so their average was **$0.029/day**; the all-user average was **$0.48 over 602 days = $0.0008/day** (Talika, https://www.talika.ai/signal/depin-data-networks-what-contributors-got-paid-2026 — index). To gross $20/day at that rate a single home would need 4,082 Network Points/day (816/day with the 5× desktop multiplier) — **136× the top-group average of ~6 points/day** — and Stage 2 has ended with no future rate announced.
- **Ethereum staking:** at ~2.5%/yr, $20/day ($7,300/yr) needs **~$292,000 staked**. Solana/FLOP as in §2 — capital, not income.
- **Automated quests:** legitimate automation earns **$0 directly** (§1, §5). The only way automation could multiply quest/node income to $20/day is multi-accounting, proxies/VPNs, VMs or CAPTCHA solving — i.e. the exact behaviours flagged as bannable in §1, with Grass allowing permanent disqualification/clawback for VPN geo-evasion. **Flagged: any "$20/day automated" pitch that requires those methods requires violating a platform's terms.**

### 7.3 The only two options that touch $20/day — and why neither works from home

| Option | What it would take to reach $20–30/day | Why it fails for this user |
|---|---|---|
| **Helium Mobile hotspot in a busy commercial venue** | Payer rate $0.10/GB, deployers targeted 80% after HIP-150 → $0.08/GB; **$20/day needs 250 GB/day, $30/day needs 375 GB/day** of carrier traffic. Secondary estimate: a genuinely busy indoor venue (grocery store, gym, transit spot) moving hundreds of GB/day "can gross on the order of $10–30 a day" (https://www.bogusapy.com/2026/11/how-to-earn-hnt-helium-hotspots-after.html — index). HIP-150 multiplier capped at 5, only for Helium Plus sites, applied for by Nova Labs, not guaranteed, revocable on 30 days' notice (https://www.helium.com/blog/hip-150-higher-earnings — index). | Needs a **$1,750–$2,400+ hotspot, CBRS, venue access and a negotiated multiplier**. A home hotspot in a quiet suburb "moves almost no carrier traffic and earns almost nothing". The user has a home, not a stadium/grocery store. **Not home-feasible.** |
| **Renting out a GPU (H100 / RTX 4090)** | H100 SXM on Akash: $2.56/h = $61.44/day at 100% rented (https://miningboard.com/rental-markets/akash — index) → **~$20.70/day gross at the Q1 2026 network utilisation of 33.7%** (84 of 334 GPUs rented; https://hoge.gg/akash-2026-gpu-supply-provider-squeeze/ — index), before electricity/hosting. RTX 4090: $9.46/day profit at $0.10/kWh assuming 100% rented, $8.05/day at 85% uptime (https://miningboard.com/rigs/nvidia-rtx-4090 — index); realistic net **~$52/month ($1.73/day)** at ~40% utilisation after electricity, depreciation and fees (https://dev.to/klukyanov/renting-gpus-for-crypto-i-did-the-math-on-self-hosting-glm-52-3dg5 — index). | **The user has no GPU.** An RTX 4090 costs ~$1,800 (35-month payback at $52/mo net) and still does not reach $20/day realistically; an H100 costs thousands / ~$1,800/mo to rent. Render's $120–$150/day RTX 4090 claims (https://altcoininvestor.com/rent-out-gpu-for-income/ — index) **conflict** with the MiningBoard $9.46/day figure and with 33.7% utilisation — treat as unverified operator reports, do not use for break-even. |

**Bottom line on the target:** do not plan around $20–30/day from home automation/nodes on this hardware. The realistic ceiling from home is **~$0.30–$2.40/day net** (bandwidth stack on a Pi at the low end, Wingbits at the high end on an unverified estimate), i.e. **~$10–$70/month**. If $20–30/day is a hard requirement, the honest answer is that it needs something outside this mission — a GPU, a commercial venue, or paid work (e.g. selling the §5 programming skill as freelance work) — not more Pis, more accounts, or more automation of the same nodes.

---

## Ranked shortlist by net profit after costs (best first) — revised for hardware owners, full electricity counted

| Rank | Option | Monthly cost (full) | Monthly earnings (label) | Net/mo | Net/day | Why this rank |
|---|---|---|---|---|---|---|
| 1 | **Claim Grass Stage 2 USDC (if already eligible)** | $0 (+$0.15 fee if in-app wallet) | One-off: ~$0.48 average (arithmetic); individual range $0.036–$49+ per Network Point math | One-off gain, deadline 22 Jan 2027 | One-off | Only *confirmed* cash; $0 cost |
| 2 | **Bandwidth stack (Honeygain+Pawns+EarnApp+MystNodes) on a Raspberry Pi, home residential IP** | ~$0.65/mo electricity (Pi, full cost) | **$10–$25/mo (estimate)** | **+$9 to +$24** | **+$0.31 to +$0.81** | Best net/day of any home option; Pi electricity is the only hardware cost small enough not to eat the earnings |
| 3 | **Bandwidth stack on an old laptop (30W, screen off)** | $3.89/mo electricity | $10–$25/mo (estimate) | +$6 to +$21 | +$0.20 to +$0.70 | Same earnings as Pi, higher electricity; only if the laptop actually draws ≤30W — measure it |
| 4 | **Wingbits ADS-B on Pi 4+ (if SDR/antenna already owned)** | ~$0.65/mo electricity | **$36–$72/mo (estimate only, unfixed token price)** | +$35 to +$71 before hardware | +$1.18 to +$2.38 | Highest *estimated* net/day, but the estimate is unverified and hardware is $200–$400 if not already owned; ranked below bandwidth because the earnings are not confirmed |
| 5 | **Bless (free extension, still accruing points)** | $0 on a machine already running for (2); ~$0.65/mo if a Pi is powered just for it | **$0 confirmed; future conversion unknown** | $0 now, speculative upside | $0 | Only free points project still accruing (4 Oct 2026); do not power a machine just for Bless |
| 6 | **Anyone relay on Pi (only with 100 ANYONE staked ≥180 days)** | ~$0.65/mo + stake (unvalued) | **$0–$50/mo (unverified estimate)** | −$0.65 to +$49 | −$0.02 to +$1.65 | Stake-gated; $0 without stake |
| 7 | **Nodle (phone BLE)** | $0 | **$0.15–$4.50/mo (estimate)**; some users ~$3 in 3–4 years | ~$0–$5 | $0–$0.15 | Phone-native, $0 cost |
| 8 | **Roam (phone Wi-Fi check-ins)** | $0 | **~$0.003–$0.024/mo (illustrative arithmetic, not a published rate)** | ~$0 | ~$0 | Phone-native, $0 cost, but cents |
| 9 | **Helium Mapper (phone app only)** | $0 | **$0.50–$3.00/mo (estimate)** | ~$0–$3 | $0–$0.10 | $0 cost, but no hotspot purchase |

*No ranked option above earns $20–30/day. Ranks 2–3 are the only ones that are net-positive after full electricity on hardware the user already owns; ranks 5–9 are effectively $0–$5/month. That is the finding, not a failure to find a better option — the better-paying options all need capital, a GPU, or a commercial venue.*

## Skip list — and why

- **Any paid VPS for DePIN farming** ($4–$6/mo) — datacentre IP filtered/scored 0, plus ban risk; cost > earnings.
- **Firing up a 50–100W old laptop / desktop 24/7 just for bandwidth nodes** — $6.48–$12.96/mo electricity eats most or all of the $10–$25/mo gross; at the low end it is net-negative. Use a Pi (~$0.65/mo) instead, or measure the laptop's actual idle watts first.
- **Firing up any machine just for a $0-earning node** (Bitcoin/Ethereum full node, Dendra full node, Grass/Bless now, n8n monitoring) — $0 income minus $0.65–$6.48/mo electricity = net-negative in cash. Run these only on a machine already on for another reason, or not at all.
- **ESP32 crypto mining (Duino-Coin)** — $0.019/mo gross vs $0.19–$0.26/mo electricity = net-negative under the full-cost rule. Educational only.
- **Helium hotspot purchase** ($200–$2,400) — $1–$5/mo IoT, PoC retired Jul 2026, data-only rewards, IoT network burned ~$246/day total. Helium Mobile only pays $10–$30/day in a busy commercial venue the user does not have.
- **Ethereum validator** (32 ETH) / **Solana validator** (~$44–$49k/yr) — capital / stake, not income.
- **GenLayer validator** — 16 GB/8-core server + 42,000 GEN, no mainnet date, $0 pay; **Pi cannot run it (AMD64 only)**.
- **Ritual** — gated testnet, no token/mainnet date, airdrop for past activity only.
- **FLOP miner/validator** — ≥16 GB VRAM GPU + ≥10,000 FLOP stake, H100 ~$1,800/mo, no token/price, testnet only.
- **Dendra miner** — NVIDIA GPU required; **Dendra full node earns $0 by design**.
- **DAWN** — pivoted to a **non-US-only** vault; extension no longer a points farm.
- **Gradient** — rewards ended 28 Aug 2025; tutorials outdated.
- **Pipe Firestarter** — 10,000 PIPE + invite-only + **$0 rewards by design**.
- **Nodepay bandwidth farming** — pivoted; NC -99.9% from ATH.
- **Akash / Filecoin / RPC / indexer selling** — needs server/GPU/stake/customers; utilisation / pledge makes hobby scale loss-making.
- **Any bot that auto-claims, auto-quests, multi-accounts, uses proxies/VPN/VMs, or solves CAPTCHAs** — ban / void / clawback risk; also a security risk (key/cookie theft). This includes any scheme to reach $20/day by multiplying accounts/IPs.
- **Paid "DePIN stacking" courses / $5 VPS $90–$180/mo Bless claims** — unverified anecdotes; the only verified Bless fact is uptime points with no conversion.
- **Buying a GPU to rent it out for $20–30/day** — RTX 4090 realistically nets ~$52/mo ($1.73/day) at ~40% utilisation; even the 100%-rented headline is $9.46/day. It does not reach the target, and costs ~$1,800.

## Could not verify / open questions

- **Bless points→BLESS conversion rate and any $/month figure** — no official conversion published as of 4 Oct 2026; secondary $5–$25/mo and $90–$180/mo figures conflict and are unverified.
- **Grass post-Stage 2 reward rules / rate** — not announced as of Oct–Dec 2026; running Grass now may earn nothing.
- **Roam / Nodle exact $/month for a specific US location** — depends on local demand, IP quality, and unpublished pool splits; only points rates are published.
- **Nodepay Signal Engine task pay rates** — pivot confirmed, pay rates not verified.
- **Ritual / GenLayer mainnet and TGE dates** — not announced as of Dec 2026.
- **FLOP token price / validator seat odds** — no token exists; seat allocation is testnet-ranked, not guaranteed.
- **Wingbits $36–$72/mo and Anyone $0–$50/mo estimates** — single-guide / CashPilot estimates, token prices unfixed, not verified Dec 2026; Wingbits also needs a SkyHex NFT for full rewards (price not verified) and Anyone needs 100 ANYONE (price not verified).
- **Render $120–$150/day RTX 4090 claims** — conflict with MiningBoard's $9.46/day (100% rented) and with Akash's 33.7% GPU utilisation; not used for break-even.
- **The user's actual electricity $/kWh and each old laptop's measured idle watts** — all full-cost figures above use the US average $0.18/kWh and published watts; the user's meter may differ, and a laptop's draw must be measured (screen off) before committing to 24/7 running.
- **US tax treatment of any of these rewards** — not researched; Grass itself notes rewards "may have tax implications" and is not tax advice.
- **Oracle Always Free signup requirements (card/verification) for a $0 user** — not verified live; check at signup without entering payment details beyond what Oracle requires.

## Sources

- Grass official Stage 2 — https://www.grass.io/learn/how-your-stage-2-rewards-allocation-works/ — verified live, 2 Dec 2026
- Talika Grass revenue/payouts — https://www.talika.ai/signal/depin-data-networks-what-contributors-got-paid-2026 — index, 2 Dec 2026 (article 24 Sep 2026)
- Cryptensive Grass review — https://www.cryptensive.com/projects/reviews/grass/ — index, 2 Dec 2026 (updated 2 Dec 2026)
- Blockvar idle-DePIN comparison — https://blockvar.com/en/posts/idle-depin-projects-comparison/ — verified live, 2 Dec 2026 (updated 4 Oct 2026)
- Blockvar why nodes get banned — https://blockvar.com/en/posts/why-depin-node-accounts-get-banned/ — index, 2 Dec 2026
- Grass airdrop / US eligibility summary — https://airdrops.io/grass/ — index, 2 Dec 2026
- Airdrop ban guide — https://www.airdropsfree.com/blog/avoid-getting-banned-airdrop-campaigns — index, 2 Dec 2026
- Airdrop lawful guide — https://www.hotcoinex.com/en_US/learn/airdrop-farming-guide/ — index, 2 Dec 2026
- Galxe winding down — https://flexe.io/blog/crypto-quest-platforms/ — index, 2 Dec 2026 (checked 11 Nov 2026)
- DAWN — https://blockvar.com/en/posts/what-is-dawn-network-validator-extension-rewards/ — index, 2 Dec 2026 (updated 4 Oct 2026)
- Gradient — https://boxmining.com/gradient-network-token-airdrop-guide/ — index, 2 Dec 2026
- Bless — https://blockvar.com/en/posts/what-is-bless-network-nodes-bless-token/ — index, 2 Dec 2026
- Nodepay NC price — https://www.crypheat.com/c/nodecoin — index, 2 Dec 2026
- BLESS price — https://www.crypheat.com/c/bless-2 — index, 2 Dec 2026
- GRASS price — https://www.crypheat.com/c/grass — index, 2 Dec 2026
- Roam methodology — https://www.depinly.io/methodology/roam — index, 2 Dec 2026 (verified 21 May 2026)
- Nodle docs — https://docs.nodle.com/nodle-app — index, 2 Dec 2026
- Nodle earnings estimate — https://www.finanstry.com/nodle-network-earnings-real-payout-rates-battery-drain-cashout-guide/ — index, 2 Dec 2026
- Honeygain bandwidth apps — https://www.honeygain.com/blog/bandwidth-sharing-apps/ — index, 2 Dec 2026 (checked 15 Oct 2026)
- Helium — https://millionminer.com/news/helium-mining-2026-complete-operator-guide — index, 2 Dec 2026; https://www.bogusapy.com/2026/11/how-to-earn-hnt-helium-hotspots-after.html — index, 2 Dec 2026
- Dendra Start — https://dendranetwork.com/start/ — verified live, 2 Dec 2026; Roadmap — https://dendranetwork.com/roadmap/ — index, 2 Dec 2026
- FLOP economics — https://ask.flop.finance/docs/miner-and-validator-economics — index, 2 Dec 2026; https://fluxme.io/blog/how-to-mine-flop-gpu-requirements-testnet-airdrop — index, 2 Dec 2026
- GenLayer system requirements — https://docs.genlayer.com/validators/system-requirements — verified live, 2 Dec 2026 (updated 25 Nov 2026)
- Ritual — https://hoge.gg/ritual-crypto-ai-infrastructure-explained/ — index, 2 Dec 2026; https://www.airdropsea.app/guides/ritual-airdrop-guide — index, 2 Dec 2026
- Solana / Ethereum validator costs — https://everstake.com/resources/blog/cost-to-run-validator-node-by-network — index, 2 Dec 2026; https://solanacompass.com/staking/how-much-do-solana-validators-make — index, 2 Dec 2026
- Pipe mainnet nodes — https://docs.pipe.network/docs/nodes/mainnet.md — index, 2 Dec 2026
- Akash hardware — https://akash.network/docs/providers/getting-started/hardware-requirements/ — index, 2 Dec 2026; https://ownyourmind.ai/use/how-to-run-an-akash-provider/ — index, 2 Dec 2026
- Filecoin methodology — https://www.depinly.io/methodology/filecoin — index, 2 Dec 2026 (verified 22 May 2026)
- VPS prices — https://digitallab247.com/blog/cheapest-vps-hosting-2026/ — index, 2 Dec 2026; https://toolfio.com/blog/best-vps-hosting-providers-2026 — index, 2 Dec 2026
- Oracle Always Free — https://dev.to/travenwest/what-you-can-self-host-on-oracle-cloud-free-tier-2026-3gfd — index, 2 Dec 2026
- RPC providers — https://www.syntaqx.com/books/hosting-and-cloud/blockchain-nodes-and-validators — index, 2 Dec 2026; https://simpleswap.io/blog/best-rpc-node-providers-in-2026-7-platforms-compared-for-production-apps — index, 2 Dec 2026
- n8n crypto alerts — https://dev.to/relaybrook/crypto-price-alerts-with-n8n-and-coingecko-no-api-key-free-workflow-1hp8 — index, 2 Dec 2026; https://community.n8n.io/t/5-telegram-alert-n8n-workflows-in-one-bundle-monitoring-leads-crypto/308586 — index, 2 Dec 2026
- Hardware — Pi power — https://raspberry.tips/en/raspberry-pi-power-cost-calculator-what-does-your-pi-really-cost — index, 2 Dec 2026
- Hardware — laptop power — https://howmanywatts.org/how-many-watts-does-a-laptop-use/ and https://www.wattstokwh.com/appliance/laptop/ — index, 2 Dec 2026
- Hardware — Bitcoin Core — https://www.sovrentech.io/blog/do-you-need-hardware-to-run-a-crypto-node and https://cloudminecrypto.com/learn/bitcoin-node — index, 2 Dec 2026
- Hardware — Ethereum nodes — https://ethereum.org/developers/docs/nodes-and-clients/run-a-node/ and https://ethereum-on-arm-documentation.readthedocs.io/en/latest/running-a-node/layer-1.html — index, 2 Dec 2026
- Hardware — Grass on Pi — https://piloader.com/modules/grass and https://hub.docker.com/r/mrcolorrain/grass — index, 2 Dec 2026
- Hardware — Bless/Byte-Yield on Pi — https://github.com/tadeh85/byte-yield/blob/HEAD/README.md — index, 2 Dec 2026
- Hardware — Helium Pi hotspot — https://docs.helium.com/iot/packet-forwarders/balena/ — index, 2 Dec 2026
- Hardware — Anyone relay — https://www.anyone.io/mine and https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/anyone-protocol.md — index, 2 Dec 2026
- Hardware — Wingbits — https://www.zeebrain.com/post/wingbits-explained and https://dev.to/helena_chandler_da00f81a3/tutorial-building-a-flight-tracking-node-with-wingbits-and-sdr-352j — index, 2 Dec 2026
- Hardware — Titan — https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/titan.md — index, 2 Dec 2026
- Hardware — Duino-Coin / ESP32 — https://deepwiki.com/duino-coin/duino-coin/1.1-supported-hardware and https://github.com/Gooseboy2234/Clarification-duino-coin and https://androidexperto.com/crypto-mining-with-esp32/ — index, 2 Dec 2026
- Hardware — The Orchard — https://www.theorchard.network/ — index, 2 Dec 2026
- $20–30/day test — Honeygain per-IP limit + $0.29/day — https://www.honeygain.com/blog/bandwidth-sharing/ — index, 2 Dec 2026
- $20–30/day test — Honeygain $0.10/GB, $0.30–$1.00/day single device — https://ilmilog.com/honeygain-app-review/ — index, 2 Dec 2026
- $20–30/day test — MystNodes earnings — https://www.mystnodes.com/blog/how-much-can-you-earn-sharing-bandwidth — index, 2 Dec 2026
- $20–30/day test — Helium Mobile busy venue $10–$30/day — https://www.bogusapy.com/2026/11/how-to-earn-hnt-helium-hotspots-after.html — index, 2 Dec 2026
- $20–30/day test — HIP-150 multipliers — https://www.helium.com/blog/hip-150-higher-earnings — index, 2 Dec 2026
- $20–30/day test — RTX 4090 AI rental $9.46/day — https://miningboard.com/rigs/nvidia-rtx-4090 — index, 2 Dec 2026
- $20–30/day test — RTX 4090 realistic ~$52/mo net — https://dev.to/klukyanov/renting-gpus-for-crypto-i-did-the-math-on-self-hosting-glm-52-3dg5 — index, 2 Dec 2026
- $20–30/day test — Akash H100 $2.56/h, utilisation 33.7% — https://miningboard.com/rental-markets/akash and https://hoge.gg/akash-2026-gpu-supply-provider-squeeze/ — index, 2 Dec 2026
- $20–30/day test — Render $120–$150/day claim (conflicts, not used for break-even) — https://altcoininvestor.com/rent-out-gpu-for-income/ — index, 2 Dec 2026

*No page encountered in this research instructed the researcher to do anything outside the mission; no such instruction was followed.*
