# RWA — Real World Assets (added 2026-12-03, index searches)

## Market size / categories
- Castle Labs RWA Report 2026, data snapshot June 2026: https://castlelabs.io/research/reports/real-world-assets — $28.2B tokenised RWAs, peak $31.8B, up from $4.3B Jan 2025. Public debt ~$17B (~60%), commodities $5.34B (almost all gold), private credit $4.23B, public equities >$2B, reinsurance $370M (7-15% target), private equity/venture $181M, real estate $96M (~4% typical).
- CrediLabs / RWA.xyz Nov 7 2026: https://www.credilabs.io/blog/what-are-real-world-assets-rwa-crypto — distributed $39.36B, represented $391.97B; Treasuries $14.11B distributed, private credit $8.22B, commodities $5.35B; avg 7-day yield 3.60%.
- Transak: https://transak.com/blog/what-is-rwa-tokenization — Treasuries ~$15B, private credit ~$5B, commodities ~$2.7B, real estate under $100M; private credit yields 8-15% (highest, with underwriting risk); Maple >$4B, Centrifuge >$1.1B active loans at 8-12%.

## Tokenized Treasuries — yields, minimums, KYC/US
- GlobalTokenize Mar 2026: https://globaltokenize.com/blackrock-buidl-vs-ondo-vs-superstate/ — BUIDL min $5M, ~4.8% APY Q1 2026; Ondo OUSG $500 DeFi / $100k direct, ~4.6%; Superstate USTB $1,000, ~4.7%. All three accredited-only in US under Reg D.
- Decentralised.news 2026: https://decentralised.news/tokenized-us-treasuries-best-on-chain-yield-products-compared-in-2026 — BUIDL $2.45B AUM, $5M min, 3.5-4% APY; USYC $2.6B, $100k min, ~3.5%; USDY $1.4B TVL, 3.55%, non-US persons; OUSG $692M, $5,000 min, 3.49%, accredited; Franklin BENJI/FOBXX $1.98B AUM, $20 min, 3.52% TTM, broadest retail access. 7-day APY universe avg 3.53%.
- Spark comparison: https://www.spark.money/tools/stablecoin-treasury-bill-token-comparison — USDY ~4.65%, $100k primary, KYC, non-US primary; OUSG ~4.0%, $100k, qualified purchasers ($5M+ investments); BENJI ~3.5%, $20 min, KYC, SEC-registered mutual fund; BUIDL ~4.0%, $5M, Reg D 506(c).

## Real estate / commodities / invoices
- CoinPaprika Sep 2026: https://coinpaprika.com/education/invest-tokenized-real-estate — RealT entered voluntary liquidation 2 Jul 2026 after ~$140M raised, ~700 Detroit properties; distributions suspended Feb 2026. Lofty surviving US-retail platform, $50 min Algorand, ~$5.2M cumulative rent to 40k+ investors, no SEC filing for retail (regulatory risk). rwa.xyz Sep 2026: ~$226M distributed across 105 real-estate assets, ~19,000 addresses. Lofty stated 9.2% avg yield, round-trip exit ~5.5-8%.
- CrowdfundingPicks: https://crowdfundingpicks.com/real-estate-crypto-crowdfunding-how-to-invest-in-property-with-tokens/ — RealT 700+ properties ~$130M, liquidated Jul 2026; Lofty 160+ properties ~$89M, $50 min, 5% sourcing + 1% annual fee; HoneyBricks $1,000 min, accredited, Reg D; Securitize >$22B RWAs mid-2026.
- Commodities: mostly gold — Tether Gold XAUT, Paxos Gold PAXG, price only (no yield), per Castle Labs.
- Private credit / invoices: Centrifuge Tinlake, Maple — see Transak/Castle above; 4.5-5% Maple syrupUSDC/USDT per Castle, 8-12% Centrifuge per LedgerMind (secondary, wide range — flag).

## RWA infrastructure roles
- Chainlink: https://chain.link/press-releases/hanwha-investment-securities-and-chainlink-form-strategic-partnership-to-tokenize-connect-and-collateralize-real-world-assets-worldwide (Oct 30 2026) — Chainlink data standard + CCIP as official oracle/interop infra for Hanwha RWA platform; pricing/NAV data, CCIP cross-chain. Also https://chain.link/article/live-rwa-prices-tokenized-assets (Feb 11 2026) — Data Feeds, Data Streams, Proof of Reserve, CRE, lifecycle origination/minting/pricing/redemption.
- Chronicle Proof of Asset for BUIDL: https://neuralwired.com/2026/08/26/blackrock-buidl-proof-of-reserves/ — Securitize + Chronicle announced Mar 26 2026, holdings-level data on-chain for BUIDL.
- Securitize: transfer agent for BUIDL, >$22B RWAs, NYSE: SECZ from Jul 2 2026 (per CrowdfundingPicks/Principia). Regulated stack: SEC transfer agent, broker-dealer, FINRA ATS, etc. — not a $0 open role.
- RWA chains: Plume $185.5M distributed, 259,674 holders Sep 20 2026; MANTRA $371,270 distributed same date; Ondo Jul 2026 decision not to build a chain in traditional sense — https://labs.protokol.com/research/real-world-assets/blockchains-of-choice ; https://defi-intel.com/guides/real-world-asset-tokenization-2026-guide/ — Plume EVM RWA L2, MANTRA Cosmos RWA L1, Ondo Chain announced Feb 2025, Polymesh, Provenance.
- No published $0 infrastructure role in RWA found: oracle operators are selected/institutional (Chainlink), custodians are qualified custodians (BNY Mellon), tokenization platforms are regulated (Securitize). $0 angles are only adjacent: running nodes/indexing/monitoring for RWA chains (Plume/MANTRA — same economics as any EVM/Cosmos validator/indexer, see main report), building dashboards/tools, or holding BENJI/Lofty with small capital (not $0, KYC, yields ~3.5-9%).

## Verdict for target profile
- Holding RWA yield: NOT $0; mostly accredited + KYC + US-excluded (USDY) or $5M/$100k minimums; only BENJI ($20, KYC, SEC-registered) and Lofty ($50, no SEC filing) are low-minimum US-retail-accessible, yields ~3.5% and ~9% stated respectively.
- Running RWA infra: no open $0 operator role; institutional/permissioned.
