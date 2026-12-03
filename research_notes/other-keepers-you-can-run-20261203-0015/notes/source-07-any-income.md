# Source 07 — ANY income, every chain: staking, lending, LP, airdrops, bounties, DePIN, services (2 Dec 2026)

Searched 2–3 Dec 2026. This note covers the "not just keeper/mining" expansion. Rates are snapshots, not guarantees; token price moves dwarf most yields (BTC -34% YoY, DOGE -60% 1y per CoinGecko snapshot 2 Dec 2026).

## 1. Staking / validating (capital-required, PoS) — point figures 23 Nov 2026, StakingRewards via BlockchainReporter / Bitcoin.com
- Cosmos ATOM 19.53% reward, inflation 12.68%, real +6.85pts, 63.6% staked, 21d unbond, no protocol minimum. https://blockchainreporter.net/best-crypto-to-stake/ ; https://www.bitcoin.com/wallet/staking/
- Toncoin TON 16.21%, inflation 3.99%, real +12.22pts, 50 TON in pools.
- Solana SOL 4.96% (other sources 6–7% mid-2026; Datawallet Dec 2: 6–7%, JitoSOL 30d 4.87%), inflation 3.55%, real +1.41, 66.7% staked, 2–3d unbond, min 1 SOL native. https://www.datawallet.com/crypto-staking-calculator
- Avalanche AVAX 5.12% (Datawallet: 4–6%, sAVAX 4.75%), 25 AVAX to delegate, 14d min.
- Ethereum ETH 2.53% (Datawallet Dec 2: 3–4%; Lido stETH 7d avg 2.35–2.44%), inflation 0.86%, real +1.67, 36.4% staked, 32 ETH solo (up to 2,048 ETH per validator post-Fusaka), queue ~728k ETH 23 Nov.
- Cardano ADA 2.11% (Datawallet: 2.5–4%), inflation 1.87%, real +0.24, 56.5% staked, no lockup, 2 ADA refundable key deposit.
- Polkadot DOT ~10–14% in mid-2026 guides (Screk, Nov 2026) — point figure not in the 23 Nov table; treat as range only.
- Running your own validator vs delegating: solo ETH validator ~2.9% before fees vs exchange staking 1.7–2.6% after fees (Solangle). Validator operation needs uptime, slashing risk (ETH: only ~0.04% validators ever slashed), hardware/server ~$50–200/mo — delegating from $0 extra hardware is the realistic route for one person.
- Chainlink staking v0.2: community 1 LINK min / 15,000 max, node operators 1,000–75,000 LINK, ~4.32% effective rate, 45M LINK cap, slashing 700 LINK per valid ETH/USD alert, alerter reward 7,000 LINK (Everstake/Figment, 2026). Only ETH/USD feed secured at launch; node-operator seats are effectively professional. See summary §5.

## 2. Lending / liquidity (capital-required)
- BTC: DeFi lending ~0–0.2%; Nexo up to 4.7% flex / 5.7% fixed (DeFiRate 2 Dec 2026). https://defirate.com/lend/bitcoin/
- Stablecoin lending (Aave/Morpho on Eth/Base): borrow rates 3.8–6.4% DeFi; supplying stables typically low-single-digit % — no single published supply APY verified in this research; do not quote one.
- LP / AMM: fees scale with volume share; impermanent loss is the risk. No published $/mo for a solo LP found anywhere in this research.
- Stacks Zest: borrow 3.46% variable APR against sBTC, max LTV 60% (BorrowOnBitcoin). Granite: US-excluded.
- Sovryn (Rootstock): RBTC lending ~0.9% APY (Panaprium mid-2026).

## 3. Airdrops / testnets / quests
- No guaranteed payout; historical big ones (UNI, ENS, ARB, JUP) paid $500–$20,000+ per active wallet (JFX Signals guide). Active farmers of 10–20 protocols/yr "commonly bank $500–$2,000 annually" (ArbiScreen) — secondary estimate, high variance, Sybil-filter risk, gas costs. https://arbiscreen.com/how-to-earn-crypto/without-investment
- Testnet faucets: free test tokens only, $0 real value; their value is airdrop eligibility.
- Learn-and-earn: $20–$80 total across courses on one exchange (JFX Signals). Exchange sign-up bonuses: $10–$50/referral typical (same source).

## 4. Bounties / tasks (skill, $0 capital)
- Immunefi: Q1 2026 paid $7.87M across 1,104 accepted reports (~$7.1k median per accepted report); critical up to $10M (Wormhole-class); tiers $1k low → $10k medium → $100k high → $1M+ critical. KYC at payout; mainnet testing = permanent ban. 30+ researchers >$1M cumulative. https://www.gigs.sh/p/immunefi ; Sky bounty: critical contract up to $10M, min $150k, paid DAI/USDS, no ID check to get paid (bugbounty.fyi, copied from Immunefi 20 Nov 2026). Compound: critical up to $1M, min $50k, paid COMP, ID needed.
- Superteam Earn (Solana bounties): USDC/SOL, human KYC for sponsored rewards (earningpaths.dev, 18 Nov 2026).
- x402 (Coinbase CDP): sell API calls for USDC on Base, no KYC, no platform payout balance — you are paid per call. L402 (Lightning): same idea in sats. https://earningpaths.dev/overview

## 5. DePIN — sell bandwidth / storage / compute (hardware you own)
- CoinGecko guide (Apr 2026): Helium (wireless), Filecoin (storage), Render (GPU), Grass (bandwidth), Bittensor (AI). https://www.coingecko.com/learn/depin-crypto-decentralized-physical-infrastructure-networks
- ExchangeFinder 2026: bandwidth/CDN nodes (Grass, AIOZ, Theta, Pipe) "a few dollars to ~$15/month each"; GPU compute RTX 4090 ~$90–$210/mo when utilised; Helium hotspot $20–$100/mo location-dependent (Medium Feb 2026: $400–600 hardware, $20–50/mo typical, break-even 8–24 mo). AltcoinInvestor: Helium underserved areas $50–$200/mo, many urban hotspots $2–$10/mo; Filecoin has largest utilisation gap (exabytes of capacity, little demand); Filecoin needs server + FIL stake, Storj friendlier for small setups. https://exchangefinder.org/best-depin-passive-income ; https://altcoininvestor.com/depin-networks-earn-crypto/
- Grass: $5–$15/mo passive, free browser extension (multiple secondary sources). Pawns.app: sell bandwidth, PayPal/crypto payout.
- Verdict: DePIN is the only "run a box, get paid" category besides mining that is genuinely $0-capital if you already own the hardware — but it pays $5–15/mo per app, not a salary.

## 6. Faucets / microtasks / play-to-earn / content / referrals
- Faucets: independent 2026 testing found < $0.05/hr effective; occasional claims $0.01–$0.10/day, $0.30–$3/mo; faucet+surveys/offers $0.25–$3+/day, $7.50–$90+/mo (EntraCrypto, illustrative ranges). Cointiply/Fire Faucet/FaucetCrypto pay out in BTC/LTC/DOGE etc. Any site asking for a deposit to "unlock withdrawals" = red flag. https://entracrypto.com/crypto-faucets-how-much-can-you-earn/
- All free methods combined (sign-up + learn-and-earn + airdrops + referrals + faucets) for a US user over a few weeks: $30–$200 total (JFX Signals, estimate). https://blog.jfxsignals.com/how-to-get-free-crypto-instantly/
- Creator/content, referrals, affiliate: platform-dependent, no crypto-specific published rate found; exchange referrals typically $10–$50 per referred user.
- Getting paid in crypto for work: freelancing (Superteam, gigs), selling goods/services for BTC/XMR — real income, rate is your market rate, not a protocol yield.
- Forks: no 2026 fork paying BTC/LTC/DOGE/XMR holders was found. Do not budget fork income.

## 7. Chain-by-chain ANY-income matrix (condensed; keeper detail in report §§1–3 and source-08)
- Ethereum: staking 2.5% (32 ETH solo), liquid staking, Aave/Morpho lending, LP, MEV/liquidations, bounties, airdrops. Richest menu.
- Arbitrum/Base/Optimism/Polygon/BNB/Avalanche: same DeFi menu on L2s (liquidations, LP, lending), lower gas; staking only native L1 (AVAX 5.1%); Base: Coinbase Borrow, Morpho.
- Solana: staking ~5–7%, JitoSOL, Drift/Kamino/MarginFi liquidations, Jito bundles, DePIN, Superteam bounties.
- Cosmos (ATOM/OSMO/INJ etc.): staking 14–19% nominal (real +7 after inflation), IBC relayer (no per-packet pay published — usually validator/grant-funded), validators need top stake.
- Tron: JustLend SBM liquidations (Compound fork) + Energy Rental liquidations (min 20 TRX reward, penalty max(delegated×0.008%, 20 TRX); 418 orders liquidated in TronRelic 30d sample, 52,733 TRX liquidation fees in that sample — secondary, sample window). TRX staking/voting exists but rate not verified here — do not quote. https://tronrelic.com/resource-markets/justlend ; https://docs.justlend.org/developers/supply_and_borrow_market/sbm/
- Stellar: NO mining, NO staking, NO keeper found. Income: hold XLM, LP on Stellar DEX (fees, tiny), bounties/grants only. State explicitly: no protocol-paid role.
- Cardano: staking 2.1% (no lockup), stake-pool operation (capital + pledge, rewards ~2–3% — operator margin is the pool fee, not verified as $/mo). No mining, no keeper.
- Sui/Aptos/Near/Ton: PoS staking (TON 16.2% nominal per 23 Nov table); validator/delegator roles; keeper/liquidation roles not researched in depth — NOT verified, do not present as found. Flag as gap.
- Bitcoin L2s (Stacks/Rootstock/Babylon/Citrea/Merlin/BOB): see source-06. Babylon 0.04–0.52% APR in BABY; Stacks ~3% BTC staking (pooled route for US individuals in Dec 2026); Rootstock ~0.9% lending.
- Litecoin/Dogecoin/Monero: see source-06 — node $0, mining net-negative at 18¢, no native staking/DeFi.
- Long-tail EVM (Sonic, Berachain, Monad, MegaETH, Botanix, Ink, Arc, Linea, Scroll, zkSync, Starknet, Blast, Mantle): lending/perp liquidations exist where Aave/Morpho/GMX forks deploy, but no chain-specific keeper programme with published pay was verified in this research — do not invent one. GMX V2 keepers are permissioned RoleStore roles (see source-08); Synthetix/Gains flagger roles are per-protocol, not per-chain.
