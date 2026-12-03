# $20–30/day test + full-cost rule — read 2026-12-02 (index unless noted)

## Cost rule (user update, 2 Dec 2026)
Home computers will be fired up JUST for this — NOT already on 24/7. Count FULL electricity, not sunk cost. A setup counts as profitable only if earnings beat full cost of powering that machine + VPS/stake/fees.
Electricity baseline used: US avg 18.16¢/kWh Aug 2026 (EIA, via Pi calculator source in notes/hardware-pi-esp32.md). Use $0.18/kWh for arithmetic; formula: 1W 24/7 = 0.72 kWh/mo × $0.18 = $0.13/mo per watt; per day = watts × 24 × $0.18 / 1000.
- Pi 5: 3.0W idle / 5.5W mixed / 8.8W full → $0.39 / $0.71 / $1.14 per month; $0.013 / $0.024 / $0.038 per day.
- Old laptop: 30W 24/7 = $3.89/mo ($0.13/day); 50W = $6.48/mo ($0.22/day); 100W = $12.96/mo ($0.43/day). Idle 5–30W, typical 30–45W, standard 50–100W (sources in hardware note).
- ESP32: 1.5–2W = $0.19–$0.26/mo ($0.006–$0.009/day).
- Cheap internet server / VPS if rented/renewed for this: $3.50–$6/mo (VPS floor in report §2); if already paid and running, marginal $0 — but datacentre IP still kills DePIN earnings.

## Target arithmetic
$20/day = $600/mo; $30/day = $900/mo. Net $20–30/day means gross must exceed that by electricity/VPS/fees.

## New sources read 2 Dec 2026 (index)
- Honeygain: https://www.honeygain.com/blog/bandwidth-sharing/ — "some services count connections by IP address, so running the app on multiple devices using the same IP won't necessarily increase what you earn"; Reddit user ~$0.29/day (~$9/mo). Honeygain pays ~$1 per 10 GB shared (https://www.honeygain.com/blog/data-selling-websites/). Review: single device $0.30–$1.00/day, $20 payout takes 3–6 months on one device; medium US city ~$0.45/day one device, $0.80 two devices; $0.10/GB, $20 = ~200 GB (https://ilmilog.com/honeygain-app-review/).
  → At $0.10/GB, $20/day needs 200 GB/day = 6,000 GB/mo; $30/day needs 300 GB/day = 9,000 GB/mo. No realistic residential demand figure anywhere near that.
- MystNodes (official): https://www.mystnodes.com/blog/how-much-can-you-earn-sharing-bandwidth — $0.04–$0.30/GB by service; casual laptop $2–8/mo; always-on home node (Pi / old laptop, 24/7) $8–25/mo; multi-node across different locations/connections $25–100+/mo. Reward system extra requires holding 100+ MYST.
  → Always-on home node $8–25/mo = $0.27–$0.83/day. Even multi-location top $100/mo = $3.33/day.
- Grass pool: https://www.talika.ai/signal/depin-data-networks-what-contributors-got-paid-2026 — $4,900/day network-wide (1M Network Points/day × $0.0049), 150,000 users got ~90% of traffic. Arithmetic: top-150k average share = 900k pts × 0.9? No: 90% of $4,900 = $4,410/day ÷ 150,000 = $0.029/day average among the top group; all-user average $0.48 over 602 days = $0.0008/day. To gross $20/day at $0.0049/pt needs 4,082 pts/day (816 base pts/day with 5× desktop multiplier) = 0.41% (0.082% with multiplier) of the entire daily 1M pool — 136× the top-group average of ~6 pts/day. Stage 2 ended 8 Jun 2026; no future rate announced.
- Helium Mobile busy venue: https://www.bogusapy.com/2026/11/how-to-earn-hnt-helium-hotspots-after.html — payer $0.10/GB, deployers targeted 80% after HIP-150; "genuinely busy indoor venue — grocery store, gym, transit spot — moving hundreds of GB a day can gross on the order of $10–30 a day. A home hotspot in a quiet suburb moves almost no carrier traffic and earns almost nothing." Home IoT $0–3/mo. HIP-150: https://www.helium.com/blog/hip-150-higher-earnings — multiplier capped at 5, sites enrolled in Helium Plus eligible to apply, multipliers not guaranteed, revocable on 30 days' notice. Hotspot $1,750–$2,400+ (report §2).
  → $20/day at $0.08/GB deployer share (80% of $0.10) needs 250 GB/day; $30/day needs 375 GB/day. Only exception that touches the target — and it needs a venue the user does not have, not a home.
- GPU rental (user has NO GPU — included only to show the gap): https://miningboard.com/rigs/nvidia-rtx-4090 — RTX 4090 AI rental $9.46/day profit at $0.10/kWh ($10.35 income − $0.89 elec), $8.05/day at 85% uptime; assumes 100% rented for headline. https://dev.to/klukyanov/renting-gpus-for-crypto-i-did-the-math-on-self-hosting-glm-52-3dg5 — RTX 4090 ~$6/day gross at 100% utilisation, realistic net ~$52/mo ($1.73/day) at ~40% utilisation after elec/depreciation/fees; $1,800 card, 35-month payback. Akash Q1 2026 GPU utilisation 33.7% (84 of 334 rented), lease revenue $253,250/qtr (https://hoge.gg/akash-2026-gpu-supply-provider-squeeze/). Akash H100 SXM $2.56/h = $61.44/day at 100% rented (https://miningboard.com/rental-markets/akash) → at 33.7% utilisation ~$20.70/day gross, before elec/hosting, and H100 costs thousands / ~$1,800/mo to rent. Render $120–$150/day RTX 4090 claims (https://altcoininvestor.com/rent-out-gpu-for-income/, https://www.biacryptotrading.com/2026/10/earn-passive-income-render-network-rndr-guide-2026.html) conflict with MiningBoard $9.46/day and with 33.7% utilisation — treat as unverified operator reports / illustrative, DO NOT use for break-even.
- Duino-Coin ESP32 under full-cost rule: gross 10 DUCO/day × $0.0000643 = $0.00064/day = $0.019/mo; electricity 1.5–2W = $0.19–$0.26/mo ($0.006–$0.009/day). Net ≈ −$0.17 to −$0.24/mo. Even Facebook Jul 2026 figure 18.7 DUCO/day ~$0.0023/day is still below electricity $0.006–$0.009/day. Net loss if powered just for this.

## Per-option $20–30/day verdict (gross → net/day after full electricity)
- Bandwidth stack, one home IP, Pi: gross $10–$25/mo ($0.33–$0.83/day) − Pi $0.65/mo = net $0.31–$0.81/day. 1.5–4% of target; 25–60× short.
- Bandwidth stack, old laptop 30W: gross $0.33–$0.83/day − $0.13/day = $0.20–$0.70/day. At 50W: $0.11–$0.61/day. At 100W: −$0.10 to +$0.40/day (can be net-negative at low end).
- Bandwidth stack, cheap server/VPS (datacentre IP): gross $3–$8/mo MystNodes estimate − $3.50–$6 VPS = −$0.10 to +$0.15/day, plus Grass/Bless score 0. Not a way to multiply: one home IP = one paid IP.
- Grass (if it ever paid again at Stage 2 rate): see pool arithmetic above; $0.03/day top-group average, $0.0008/day all-user average. Cannot reach $20/day from one home.
- Bless: $0 confirmed; even unverified $5–$25/mo = $0.17–$0.83/day, unverified $90–$180/mo = $3–$6/day — still 3–7× short, and unverified.
- Wingbits (Pi + SDR/antenna $200–$400, SkyHex NFT for full rewards): estimate $36–$72/mo = $1.20–$2.40/day − Pi $0.02/day = $1.18–$2.38/day. 6–12% of target; 8–17× short. Estimate only.
- Anyone (Pi, with 100 ANYONE locked ≥180 days): estimate $0–$50/mo = $0–$1.67/day − $0.02/day = max ~$1.65/day; $0 without stake. 12× short at best.
- Titan (old laptop): $0–$30/mo = $0–$1.00/day − $0.13–$0.22/day elec = −$0.22 to +$0.87/day; no task = $0.
- Nodle/Roam/Bless points: $0–$0.15/day. ~$0.
- Helium IoT home: $1–$5/mo = $0.03–$0.17/day − hotspot cost. Helium Mobile home: ~$0. Busy venue only: $10–$30/day gross — NOT home-feasible.
- Bitcoin/Ethereum full node (no stake): $0/day − Pi $0.02/day or laptop $0.13–$0.22/day = net negative. Sovereignty only.
- n8n / monitoring / radar on Pi: $0/day direct − $0.02/day = net negative if Pi fired up just for this; saves time only.
- ESP32 Duino-Coin: net −$0.006 to −$0.008/day (see above). Net loss.
- GPU rental: user has no GPU. RTX 4090 best verified-ish $9.46/day at 100% rented, realistic ~$1.73/day — still below $20/day even WITH a $1,800 GPU. H100 at 33.7% utilisation ~$20.70/day gross is the only other touch, before costs, and needs an H100.
- Validators: ETH 32 ETH at ~2.5%/yr → $20/day ($7,300/yr) needs ~$292,000 staked at 2.5%. Solana/FLOP as in report §2 — capital, not income.
- Automated quests / auto-claims / multi-accounting to reach $20/day: requires violating ToS (Sybil, proxies, VPN, CAPTCHA solving) — ban/clawback risk, flagged in report §1. No legitimate automation path reaches $20/day; legitimate automation earns $0 directly.
