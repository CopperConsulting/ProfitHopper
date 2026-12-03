# Liquidations — per-protocol (index, secondary + primary docs where noted)
- Aave V3: liquidationCall, HF<1, close 50% / 100% at HF<=0.95 or <$2,000, bonus ~5% WETH, 4.5% USDC, 6% wstETH (Coindaro table read from Aave Eth Core contract 29 Oct 2026). Protocol fee takes part of bonus.
  Aave forum 30 Aug 2026 (governance.aave.com/t/aave-v3-v4-liquidation-bot/25565): author traced auction, winning liquidator retained under $2 after paying builder; bots bidding higher and higher, barely capturing bonus. SVR Atlas 2s / mainnet up to 12s to bid.
  MEVDAO Oct 2026 (vendor): Aave builders capture 90-98% of bonus — VENDOR ESTIMATE, not published protocol rate.
- Aave V4: dynamic bonus, rises linearly HF 1.0 to healthFactorForMaxBonus, at HF 1.0 = V3 value, max = 1.11x V3 (governance.aave.com ARFCs, Mar-Jun 2026). Target HF restores borrower.
- Compound V3 Comet: absorb() all-or-nothing, absorb revenue 0 (Dune https://dune.com/1inch/compound-liquidators); profit in buyCollateral() at storefront discount, e.g. WETH ~4% below oracle (storefront 60% x 7% penalty, per crypto-investing secondary). No close factor.
- Morpho Blue: liquidate(MarketParams, borrower, seizedAssets, repaidShares, data), LIF = min(1.15, 1/(1-0.3*(1-LLTV))) — ~1.044 at 86% LLTV, ~1.017 at 94.5%. Zero-fee native flash callback onMorphoLiquidate (MEVDAO guide). Singleton 0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb.
  DefiLlama Morpho Blue Dec 2 2026: TVL $9.538b, collateral liquidated 30d $259.99m (Base $232.3m, Eth $21.14m), Q4 2026 liquidation fees $13.69m (gross, not keeper net).
  MEVDAO 30-70% net kept on long-tail — VENDOR ESTIMATE.
- SparkLend: Aave V3 fork, same 50%/100% close, per-asset bonus. Seismograph: last 30d $1.4M, 145 positions, updated 2026-12-01. https://cryptograph.club/liquidations/spark/
- Euler V2: liquidate(violator, collateral, repayAssets, minYieldBalance) on debt EVault; reverse Dutch auction, discount 0 at threshold, rises linearly to vault maxLiquidationDiscount; liquidator takes over debt, receives collateral at discount.
- Curve LlamaLend: soft liquidation via LLAMMA, no keeper, no penalty; hard liquidate() only if health <0 / price below range. Discount per market, e.g. 2.8% liquidation / 4.8% loan discount in svZCHF/crvUSD proposal (gov.curve.finance).
- FraxLend: verified live docs https://docs.frax.com/protocol/subprotocols/fraxlend/technical (last updated 23 Jan 2025) — any user can repay all/part when LTV > max LTV (typically 75%), receive collateral + liquidation fee, default 10%, via liquidationFee(). DefiLlama: Fraxlend liquidation fee Q4 2026 $1.14K — tiny flow.
- dYdX v4: NO keeper — validators run off-chain orderbook, liquidations automatic/deterministic in block production, no separate keeper tx (stoicmarkets summary of v4 design; index).
- Liquity V2: Stability Pool absorbs first; keeper gas comp 0.0375 WETH + min(0.5% trove collateral, 2 units), borrower penalty ~5%, LTV max 90.91% ETH / 83.33% wstETH/rETH.
- Maker/Sky: Dog.bark(ilk, urn, keeper) -> Clipper Dutch auction, keeper flat tip + proportional chip, chop penalty e.g. 13% / 1.13 example, OSM 1h delay, Flapper/Flopper surplus/debt auctions.
