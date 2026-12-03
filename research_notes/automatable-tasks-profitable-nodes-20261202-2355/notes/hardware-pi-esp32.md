# Hardware update — Pi / ESP32 / old laptops / existing servers — read 2026-12-02 (index unless noted)
- Pi power: https://raspberry.tips/en/raspberry-pi-power-cost-calculator-what-does-your-pi-really-cost
  Pi4 4GB idle 2.9W, mixed 4.3W, full 6.8W; Pi5 4GB idle 3.0W, mixed 5.5W, full 8.8W. US avg 18.16c/kWh Aug 2026 EIA. Pi5 idle/yr ~$4.70 at 18c (3.0*8.76*0.18). Pi4/5 ~$0.30-0.65/mo at $0.15/kWh (homelabstart).
  Arithmetic: 5W x 720h = 3.6 kWh/mo x $0.18 = $0.65/mo; 3W = $0.39/mo.
- Laptop power: https://howmanywatts.org/how-many-watts-does-a-laptop-use/ ; https://www.wattstokwh.com/appliance/laptop/
  Ultrabook 30-45W typical, standard 50-100W, idle 5-30W depending model. 50W x 8h/day = $26.73/yr at 18.31c; 24/7 at 30W = 21.6 kWh/mo x $0.18 = $3.89/mo; at 50W 24/7 = $6.48/mo. Charger rating is ceiling, not draw.
- Bitcoin Core: https://www.sovrentech.io/blog/do-you-need-hardware-to-run-a-crypto-node ; https://cloudminecrypto.com/learn/bitcoin-node
  750GB disk min, 2GB RAM recommended (4-8GB practice), 740GB initial download, ~150GB upload/mo, 5GB/day. Pi5 build $215-280 new, sync 3-5 days on Pi5 vs 10-14h desktop, draws 5-15W ~$1-5/mo. Earns $0 (no reward for full node).
- Ethereum on Pi: https://ethereum.org/developers/docs/nodes-and-clients/run-a-node/ ; https://ethereum-on-arm-documentation.readthedocs.io/en/latest/running-a-node/layer-1.html
  Min 2+ cores, 16GB RAM (32GB rec stability), 4TB NVMe (1.7-2.2TB full node Sep 2026, 400-650GB rolling expiry), 25+ Mbps. Ethereum-on-ARM min 8GB RAM / 2TB SSD, rec 16GB / 4TB NVMe, 4 cores ARM64 rec 8 cores. Pi5 16GB can sync Geth <1 day per that docs. Pi4 8GB is below ethereum.org min 16GB, below rec. Earns $0 without 32 ETH stake.
- Grass on Pi: https://piloader.com/modules/grass ; https://hub.docker.com/r/mrcolorrain/grass
  PiLoader: Grass arm64 native, runs official extension, Pi 3/4/5 64-bit. Unofficial Docker mrcolorrain/grass multi-arch x86_64+arm64 — WARNING unofficial, requires Grass user/pass in env, security risk, not official. Official Grass has no published Pi resource spec; light bandwidth node, likely <1GB RAM / 1 core in practice — label unconfirmed.
- Bless on Pi: no official ARM spec found. Byte-Yield stack https://github.com/tadeh85/byte-yield/blob/HEAD/README.md runs Bless via Chromium container on ARM64 Pi + AMD64, with Honeygain/Pawns/Traffmonetizer/Bitping/Repocket etc. EarnApp Linux disabled 5 Apr 2026 per that repo. Kaisar removed for security concerns.
- Helium DIY Pi: https://docs.helium.com/iot/packet-forwarders/balena/
  Pi 0/2/3/4 + RAK2287 concentrator, gateway-rs + packet forwarder, balena. Onboarding now via Helium CLI Wallet, 100,000 Data Credits (~$1) + SOL fees per itechguides summary. PoC removed 6 Jul 2026, earnings only data transfer.
- ESP32: https://androidexperto.com/crypto-mining-with-esp32/ ; https://deepwiki.com/duino-coin/duino-coin/1.1-supported-hardware ; https://www.theorchard.network/
  ESP32 mining mainstream = effectively zero, lottery odds. Duino-Coin: ESP32 170-180 kH/s, 2 threads, 1.5-2W, target 10 DUCO/day (v4.0 Kolka, targets not guarantees); older table 40-42 kH/s, 6-9 DUCO/day. Facebook Jul 2026: 18.7 DUCO/day ~$0.0023, ~$0.84/yr. DUCO price in Sep 2026 screenshot $0.0000643. So ESP32 Duino ~$0.06-0.07/mo at 10 DUCO/day x $0.000064 = $0.00064/day = $0.019/mo — arithmetic, tiny.
  Orchard: ESP32-S3 environmental sensor, $JUICE Chia CAT, pre-alpha Jun 2026, first Tree deployed, no price/earnings published, Genesis Pass NFT required — speculative, $0 confirmed.
  Obyte light node can run on ESP32 per HackerNoon — no earnings published.
  Neurai: ESP32 IoT, PoW KAWPOW GPU-friendly, mining on ESP32 not viable.
- Wingbits: https://www.zeebrain.com/post/wingbits-explained ; https://dev.to/helena_chandler_da00f81a3/tutorial-building-a-flight-tracking-node-with-wingbits-and-sdr-352j
  Pi 4+ + RTL-SDR + 1090MHz antenna, Docker. DIY ~$200-400, WB200 ~$495, MGW310 ~$1,095. Earnings estimate in that guide: 24 WINGS/day full hex at $0.10/token = $72/mo, 12/day shared = $36/mo — estimate, token price not fixed, not verified Dec 2026. SkyHex NFT needed for full rewards.
- Anyone relay: https://www.anyone.io/mine ; https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/anyone-protocol.md
  Any device >=2GB RAM, consistent uplink/downlink, Docker amd64+arm64, ~1GB memory, port TCP 9001 forwarded, min bandwidth 10 Mbps. Rewards only after 100 ANYONE locked per relay >=180 days; without stake earns nothing. Estimate $0-50/mo per relay (CashPilot, unverified).
- Titan: https://github.com/geiserx/cashpilot/blob/HEAD/docs/guides/titan.md ; CashPilot ratings
  No official Docker, native Windows/macOS/Android, min storage 50GB, GPU no, estimate $0-30/mo, grade F 1/20, node does not guarantee earnings, no task = $0.
