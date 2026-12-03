# Gap-fill — unknown-unknown crypto infra categories (added 2026-12-03, index searches)

Method: Messari Theses 2026 sectors (https://onekey.so/blog/ecosystem/messari-2026-research-trends-across-seven-crypto-sectors/), CoinGecko narratives 2026 (http://coingecko.com/learn/crypto-narratives?cgAndroidWebView=true — Stablecoins/Stablechains, RWA, AI x Crypto, AI x DePIN, Quantum, Prediction Markets, Perp DEXs, Privacy/ZK, ETFs/DATcos), CoinGecko categories (Infrastructure $19.6B, DePIN $7.35B, Oracle $7.61B, Cross-chain Communication $8.22B, Tokenized Treasuries $8.02B, etc. via https://coinclass.com/category / https://blockdeck.app/categories), plus targeted searches per category below. Categories already in earlier work: RPC, validator, indexer, oracle (Chainlink/Pyth/API3), relayer/IBC/Wormhole, sequencer, MEV, keeper/monitoring, snapshot/testnet, DePIN storage/compute/bandwidth/sensor, VPS/hosting, public-goods, data APIs.

## NEW — not in earlier work

### 1. Lightning Network routing (Bitcoin)
- EarnifyHub Apr 20 2026: https://earnifyhub.com/crypto-web3/bitcoin-lightning-network-earn-routing-2026 — 87k+ public channels, 5,400+ BTC capacity, avg fee 0.03-0.1%; 5,000-50,000 sats/month per $1,000 capacity (their claim); small node 0.1-0.5 BTC: 2,000-15,000 sats/mo; 0.1 BTC net $2.80-7.70/mo at BTC $70k; 0.5 BTC $14-49/mo; 2 BTC $84-294/mo; 10 BTC $490-1,890/mo. Small nodes <$50/mo, not worth it for profit alone.
- Spark: https://www.spark.money/research/lightning-node-profitability-routing-analysis — mid-2026 ~4,871 BTC public capacity, ~41k channels, ~17,400 nodes; Block 9.7% APR on ~184 BTC (captive Cash App traffic, not replicable); LQWD 8.9% in 60-day test on 47.1 BTC but $17,600 trailing-12mo revenue; mid-size 10 BTC node ~30,000 sats/day (~$300/mo) near break-even after costs.
- Amboss Nov 24 2026: https://amboss.tech/blog/lightning-routing-fees-explained — median fee 50 ppm (0.005%/hop), median base 1 sat, 65,098 channel policies Nov 2 2026; median stayed 50-71 ppm Nov 2025-Nov 2026.
- Fit: $0 hardware (Pi runs LND/Core) but capital is BTC locked in channels — NOT $0; 0.1 BTC ~$7k at $70k. No KYC (self-custody). Pi-suitable.

### 2. Intent solvers / fillers / resolvers (CoW, UniswapX, 1inch Fusion, Across relayers)
- Eco Sep 15 2026 checked: https://eco.com/support/en/articles/14728990-best-solver-networks-for-stablecoins-2026 — 7 networks; solvers front own capital on destination, claim escrow after proof; Across relayers ~2 sec fills; UniswapX fillers Dutch auction; CoW solvers batch auction, bonded, rewarded in COW weekly; 1inch Fusion resolvers Dutch auction, staking threshold removed Q4 2025 (per GitHub landscape https://github.com/jeremylongshore/irsb/blob/HEAD/000-docs/014-RL-RSRC-on-chain-work-coordination-landscape.md).
- Spark: https://www.spark.money/tools/intent-based-trading-protocol-comparison — CoW $2.2B/mo volume May 2026, cumulative >$200B, 16.8% DEX aggregator share.
- Fit: NOT $0 — needs inventory capital + gas + speed/latency; professional market-makers dominate. No published per-solver $/mo found. No KYC in protocol, but capital-gated.

### 3. ZK prover networks (Succinct, Boundless, Nexus, Brevis ProverNet, Lagrange)
- Succinct: BingX https://bingx.com/en/price/succinct — provers stake min 1,000 PROVE, bid in sealed-bid auctions, paid in PROVE; mainnet Aug 5 2025. Gate https://www.gate.com/news/detail/13450437 — staking/delegation via iPROVE/stPROVE; testnet stages with stars/points.
- Boundless: https://thecoingazette.com/boundless-ends-zk-proving-as-zkc-becomes-an-ai-access-coin/ — Nov 3 2026: new proof requests end Nov 5 2026, proving rewards stop, final staking epoch ends Jan 1 2027, ZKC becomes AI-access credits Jan 2 2027. DO NOT present as live earning route.
- Nexus: https://cryptoincomehub.com/airdrops/nexus-airdrop-2026-prover-network-points-claim-safety/ — Testnet III Jun 2025, 2.6M accounts, 820k nodes peak, 190 countries; browser node or CLI, 1,000 points = 1 NEX token (subject to change); mainnet + NEX live May 19-20 2026. Post-mainnet prover pay not published in sources found — flag.
- Brevis ProverNet: https://cryptonews.net/news/blockchain/32102353/ — marketplace, USDC settlement, prover staking/slashing on mainnet, >250M proofs claimed.
- Lagrange: https://www.gate.com/learn/articles/what-is-lagrange-la/10553 — 85+ institutional operators on EigenLayer, 4% annual inflation to provers by proofs generated, fees in LA; operator role institutional.
- Fit: CPU proving possible on some networks (Nexus browser/CLI, some Bittensor subnets), but competitive, GPU-heavy for most, stake-gated (1,000 PROVE), no published $/mo. Boundless closed Nov 2026.

### 4. Data availability operators (Celestia, EigenDA, Avail, NEAR DA, Ethereum blobs/PeerDAS)
- Chainscore: https://chainscorelabs.com/comparisons/data-availability-celestia-vs-eigenda-vs-avail/da-decentralization-and-incentives/celestia-vs-eigenda-vs-avail-data-availability-sampling-das-incentives — Celestia validators ~100, TIA staking, paid for blobspace; EigenDA operators restake ETH/LST via EigenLayer; Avail validators AVAIL for DA+consensus, light clients incentivised.
- FinWiki Q2 2026: https://finwiki.zksc.io/en/systems/data-availability-celestia-eigenda-blob-comparison/ — cost/GB-day: blobs $0.10-0.30, Celestia $0.02-0.05, EigenDA $0.06-0.15, Avail $0.04-0.08, NEAR DA $0.01-0.03; Celestia ~100 validators.
- Fit: validator role = capital (TIA/AVAIL stake, delegation competition) + server; light-client DAS = $0, no pay published. EigenDA = restaking operator (see EigenLayer, ~0.05-0.10%/yr extra). Not $0 income.

### 5. Shared / based sequencers & preconfirmations (Espresso, Taiko, Astria — dead)
- Eco: https://eco.com/support/en/articles/14798711-ethereum-l2-sequencers-centralized-today-decentralized-tomorrow — every major L2 still centralised sequencer Apr 2026; Espresso HotShot for Superchain, production expected 2026.
- WebThreePedia: https://www.webthreepedia.com/reports/comparative-analysis-l2-sequencers-hold-48b-behind-single-points-of-failure — Astria shut down Dec 2 2025, block 15,360,577, $18M raised, no adoption; Espresso mainnet Feb 12 2026, ~100 permissioned nodes, $ESP airdrop early 2026, Mainnet 1 permissionless PoS targeted late 2026; Taiko sole based rollup in production.
- Orochi: https://orochi.network/blog/Deep-Dive-into-Layer-2-Sequencers-the-Centralization-Challenge — Espresso Mainnet 0 ~100 permissioned nodes, >20M tx, >$300M TVS, ~6 sec confirmations.
- Fit: NOT open $0 — Espresso Mainnet 0 permissioned; no per-operator pay published. Watch Mainnet 1.

### 6. ZK coprocessors (Lagrange, Brevis) — see §3; also AVS list
- FinWiki restaking matrix: https://finwiki.zksc.io/en/systems/restaking-avs-landscape-matrix-eigenlayer-vs-symbiotic/ — ~40 AVSs; EigenDA ~$120M ARR est., Hyperlane ~$30M, Espresso ~$15M, Lagrange ~$8M, Witness Chain; operator rewards AVS charges, +1-3%/yr on base ETH (their estimate — conflicts with fee-based 0.05-0.10% in main report, flag).

### 7. Babylon / Bitcoin staking & finality providers
- Web3Wagmi Oct 2026: https://blog.web3wagmi.com/babylon-guide — $363M BTC locked, ~40,800 BTC Oct 2026, peak ~61k BTC early 2026; BABY ~$0.008572; min stake 0.005 BTC, max 5,000 BTC, 64,000 blocks (~444 days), slashing 0.1%, unbonding 301 blocks.
- Coinpedia Nov 10 2026: https://coinpedia.org/information/best-bitcoin-staking-platforms-in-2026-btc-rewards-custody-and-risks-compared/ — Babylon 0.04-0.52% APR in BABY (higher with BABY co-staking); Stacks ~3% in BTC; Core up to 0.79% in CORE.
- Fit: finality provider = operator role, capital/reputation-gated, no per-operator $ published; delegating needs BTC (0.005 BTC min, not $0). No KYC (self-custody).

### 8. Bittensor subnets (decentralised AI — miner/validator, some CPU-only)
- GreyAreaLabs Nov 23 2026: https://greyarealabs.co/2026/11/23/bittensor-mining-explained/ — no phone mining; register hotkey, run subnet AI service, paid in subnet alpha only while scoring keeps a slot (256 default); registration Oct 21 2026: ≤0.0005 TAO on 46/128 subnets, median ~0.046 TAO, peak 14.39 TAO (SN82); immunity 4,096 blocks ~13.7h; hardware: no GPU for some data/trading subnets, 8 high-end GPUs for Targon.
- Enigma SN63: https://taoscale.com/blog/subnets/enigma-sn63 — miners need 1 CPU core + 8GB RAM, no GPU; validators need 96GB RTX PRO 6000 GPU; emissions go to treasury prizes, not regular miner income.
- Fit: SOME CPU-only subnets fit no-GPU, $0-ish (registration burn ~0.046 TAO median — small but not $0, plus server). No published $/mo per miner. Validator role mostly GPU/stake-gated.

### 9. Decentralised social / messaging infra (Farcaster Hubble, Nostr relays, Waku)
- QuickNode: https://www.quicknode.com/guides/social/how-to-build-a-farcaster-frame — Hubble free to run, needs ETH + Optimism RPC, DigitalOcean 16GB/4vCPU/200GB example (not free); serves HTTP API port 2281; no protocol pay.
- Nodequor: https://nodequor.io/services — managed Farcaster $18.99/mo, Waku $7.99/mo (cost, not income).
- Fit: $0 protocol income — public good; income only if selling API access to others (see paid RPC/API). No KYC.

### 10. Account-abstraction bundlers / paymasters (ERC-4337, EIP-7702)
- ERC-4337 spec: https://ercs.ethereum.org/ERCS/erc-4337 — bundlers package UserOps, earn gas spread between user payment and on-chain cost; paymasters prepay gas.
- Defi-Intel 2026: https://defi-intel.com/guides/account-abstraction-explained-2026-guide/ — bundler earns gas spread; providers in 2026: Alchemy, Pimlico, Biconomy, ZeroDev, Coinbase, Stackup, Candide, Etherspot (Eco https://eco.com/support/en/articles/15254049-best-erc-4337-infrastructure-2026-alchemy-pimlico-biconomy-zerodev).
- Fit: $0 to run a bundler in principle (open alt-mempool), but revenue = tiny gas spread, dominated by incumbent providers; no published independent-bundler $/mo found. Selling paymaster-as-a-service to apps is the for-others version.

### 11. Cross-chain messaging workers — LayerZero DVN / Executor, Hyperlane validator/relayer, Axelar validator
- LayerZero docs: https://docs.layerzero.network/v2/workers/build-dvns and https://docs.layerzero.network/v2/workers/overview — DVN owners deploy contract per chain, get paid per assignJob via fee; Executor paid by sender in source native token, pays destination gas. No published $/mo or fee schedule.
- Pixelplex glossary Oct 2026: https://000-pixelplex-io-uat.pixelplexlabs.com/glossary/relayer/ — table: LayerZero DVN verifies, Executor delivers, sender pays Executor; Hyperlane anyone can relay, sender chooses relayer to pay; Axelar validators vote, anyone can execute, senders prepay gas via Gas Receiver, relayer service free.
- Fit: DVN = build reputation + get selected by apps; not $0 income for unknown operator. Hyperlane relayer/validator = most permissionless, pay per message, no published $/mo. Axelar validator = stake-gated PoS.

### 12. Oracle — RedStone, Chronicle, OEV (missed in earlier oracle section which covered Chainlink/Pyth/API3 only)
- Finance Loop Sep 2026: https://www.finance-loop.net/top-oracle-networks/ — TVS: Chainlink $39.0B/534 protocols, Chronicle $5.1B/13, RedStone $4.3B/90; Chronicle operators paid via service agreements, no token; RedStone RED staked via EigenLayer, primary oracle for BUIDL ($1.8B+ Feb 2026).
- Hoge OEV: https://hoge.gg/oracle-extractable-value-oev-recapture-2026/ — OEV auctions in 2026, RedStone/Chronicle OEV modules emerging; API3 OEV recapture.
- Fit: Chronicle/RedStone node operators are institutional/service-agreement, not open $0. API3 Airnode = data provider runs own node (see main report).

### 13. Privacy / confidential compute (Nillion Blacklight, Zama FHE)
- CryptoIncomeHub Oct 2026: https://cryptoincomehub.com/airdrops/nillion-testnet-2026-privacy-compute-verifier-tasks/ — Blacklight live Feb 2 2026, mainnet on Ethereum L1 Oct 5 2026, min stake 70,000 NIL, rewards from 0.5% annual inflation pool. No $/mo published.
- Fit: capital-gated (70k NIL), not $0, not Pi (TEE verification).

### 14. Walrus storage (Sui) — new storage not in earlier Filecoin/Storj/Sia sweep
- 4Pillars: https://validated.4pillars.io/protocols/walrus — storage nodes stake WAL, rewards per epoch (~2 weeks) from storage fees, only while node in Current Committee; current APY ~0.3% (storage-demand-driven, not inflation); unbonding up to 2 epochs (~1 month); slashing active.
- YieldScope Dec 2 2026: https://yieldscope.io/en/asset/wal/ — WAL staking avg 2.4% APY across 5 venues, best 6.02% Binance Earn.
- Fit: operator = stake + storage server, not $0; delegating needs WAL capital. APY ~0.3% operator-side per 4Pillars vs 2.4% venue avg — flag conflict (different bases).

### 15. Security income — bug bounties / audit contests (adjacent infra, fits Solidity programmer, $0)
- Slop/Sus Cat Mar 19 2026: https://slop.sus.cat/tools/hackathons-2026/webapp/reports/deep-dive-audit-contests.html — Code4rena pools typically $10k-200k USDC, 3-7 days, zero platform fees since Zellic acquisition; solo unique high-severity in $100k contest can pay $30k-50k; Immunefi max bounties $5-15M, total payouts $100M+ (2025), largest single $10M Wormhole.
- SmartContractsHacking Dec 2 2026: https://smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties — Cantina $200k-2M+ pools, Code4rena $50k-500k, Sherlock $50k-300k, Immunefi up to $15M/critical.
- Fit: BEST $0 fit for this profile (Solidity/Foundry, no capital, no KYC for most contests — payout in crypto, though some platforms/KYC for large payouts — flag unverified). Income is lumpy/power-law, not $/mo salary; 2-4 months study before first real earnings per guide.

### 16. Incentivised testnets / node-for-airdrop (Monad, MegaETH — mostly closed)
- Zipmex: https://zipmex.com/blog/how-to-farm-airdrops-in-2026/ — Monad claim Oct 14-Nov 3 2025, 4.73B MON to 289k accounts, 3.33B claimed by 76k wallets; MegaETH TGE Apr 30 2026, 53% KPI rewards, 15% community (Echo/Fluffle/public sale), no open airdrop to general testnet users; Linea Sep 10 2025.
- AirdropTracker Oct 30 2026: https://www.airdroptracker.io/ecosystem — Monad testnet reset Dec 16 2025, no rewards announced; MegaETH Terminal Season 1 over, no Season 2 announced.
- Nexus: mainnet May 2026 (see §3).
- Fit: $0, but 2025-26 headline testnets are CLOSED; expect $0 from farming them now. New testnets appear continuously — check official pages, not Telegram/Instagram urgency posts.

### 17. Lightweight compute nodes — Spheron Fizz, Flux Cumulus (CPU, low barrier)
- Spheron docs: https://foundation-docs.spheron.network/fizz/reward-details — Fizz: Docker+binary, 4+ CPU, 8GB RAM, optional GPU; liveness points FN per era (24h), 50% uptime min; CPU multiplier cut 1x to 0.2x in new phase (5 FN/CPU/era) per https://foundation.spheron.network/knowledge-gallery/migration-to-the-new-phase-the-road-ahead-for-fizz-and-provider-nodes ; registration paused during migration.
- Flux: https://fluxme.io/blog/how-much-does-a-flux-node-earn — Nov 10 2026 block 3,113,118: Cumulus 0.775 FLUX/day, 23.2/mo, 283/yr, collateral 1,000 FLUX, ~28.3% APR (their arithmetic); Nimbus 5.429/day, Stratus 12.583/day; per-block 0.9/3.15/8.1 FLUX. FreelanceSites: Cumulus 1,000 FLUX, 2 cores, 8GB RAM, 220GB SSD.
- Fit: Flux Cumulus fits old laptop/server (2 cores/8GB) but needs 1,000 FLUX collateral (not $0); Fizz fits CPU but points, no $ value published, registration paused. No FLUX $ price quoted — do not convert to $/mo without price.

### 18. Other categories checked and ruled out / already covered
- Avalanche subnets: Dev.to claim $2,000-8,000/mo fixed compensation for subnet validators — secondary vendor-style claim, no primary source found, flag; subnet validator needs 2,000 AVAX (Cryptonews table) — capital-gated.
- Polkadot: 12.09% staking (Cryptonews Mar 2026) — capital, not infra operation for $0.
- Arweave/AO: miners paid from endowment, SPoRA requires storing recall blocks; no published $/mo for small miner; AO compute anyone with CPU/GPU can provide (secondary 99Bitcoins via APED review https://aped.ai/reviews/arweave) — flag unverified.
- IPFS pinning: no native pay; commercial pinning $5-20/mo for a collection is a COST to users, income only if selling pinning service (see VPS/hosting).
- Dune/Flipside data bounties, governance delegate pay, DAO grants: no 2026 published per-person $/mo found in this sweep — note as unchecked, not as $0.
- x402 / agentic payments (CoinGecko narrative): infrastructure for AI agents paying with stablecoins — 2026 theme, no operator $/mo published found; building x402 paywalls/tools is a for-others dev angle, not node income.
- Stablecoin/stablechain infra: running a stablecoin issuer node/validator is institutional; no $0 role found.
- Prediction-market infra (Polymarket): UMA OO voters — UMA OO V2 narrowed proposers to 37 pre-approved addresses Nov 2025 (per Hindenrank https://hindenrank.com/blog/how-does-across-work); Polymarket help centre Jun 24 2026: no token/no airdrop, rewards in pUSD. Not $0 open.
