# Chainlink SVR Searcher Onboarding — Ethereum + Atlas
URLs:
- https://docs.chain.link/data-feeds/svr-feeds/searcher-onboarding-ethereum
- https://docs.chain.link/data-feeds/svr-feeds/searcher-onboarding-atlas?network=ink
Read: 2026-12-02, Ethereum page verified live in research browser (tab t2); Atlas via index search.
- SVR = private oracle-update channel via Flashbots MEV-Share; searchers backrun price update in same block, highest bid wins, part of bid shared with DeFi protocol + Chainlink.
- Eth mainnet SVR supports: Aave V3, Aave V4, Compound V3, Morpho, Venus.
- Onboard: email devrel@smartcontract.com (per live page note).
- Atlas (non-Eth): Base, Arbitrum, BNB, Monad, Arc, Ink, Robinhood Chain. Recommended bonds: Arbitrum 0.1 ETH, Base 0.1 ETH, BNB 1 BNB, Arc ~200 USDC, Ink 0.1 ETH, Monad ~10,000 MON, Robinhood 0.1 ETH. Atlas v1.6.4.
- Atlas protocols by chain include Fluid, Tydro etc.
- CRE deploy access: https://docs.chain.link/cre/guides/operations/deploy-access — deploying workflows requires approval, org-level, run `cre account access`; simulate needs no approval. (index, 2026-10-09 update)
