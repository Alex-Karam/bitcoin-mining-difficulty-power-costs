# Bitcoin mining difficulty sources and methodology

## Data snapshot

The Bitcoin mainnet snapshot runs through 30 November 2026 UTC. Its cutoff is block **978,255**, whose header is dated **23:58:21 UTC** that day. A mempool.space timestamp lookup located the block and the Esplora lookup matched its hash. The last resolved adjustment is at block **977,760**. [mempool.space timestamp lookup](https://github.com/mempool/mempool/blob/master/backend/src/repositories/BlocksRepository.ts), [Esplora block API](https://github.com/Blockstream/esplora/blob/master/API.md#blocks)

The [snapshot manifest](data/header_snapshot_manifest.json) records the source URLs, UTC retrieval times, and SHA-256 checksums for 871 local Esplora batch files fetched on 1–2 December 2026. The extract covers **435 epochs** beginning at block 100,800 on 3 January 2011. All **1,306 required heights** were present and every retarget reproduced the recorded target bits. The pilot adjustment at block 100,800 agreed with the mempool.space history to **0.000054 percentage points**. Redistribution terms for the cached batch responses are unverified. [Adjustment history](https://mempool.space/api/v1/mining/difficulty-adjustments), [Blockstream Terms of Use](https://blockstream.com/terms)

## Forecast origin and outcome

For an epoch starting at height `H`, issue the forecast after `H + 1,008` and observe the outcome at `H + 2,016`. Availability within an epoch follows block height. UTC header timestamps measure elapsed time and approximate availability at calendar-year cutoffs. The difficulty change is `100 × (old target / new target − 1)`.

Bitcoin Core uses the **2,015 intervals** from `H` to `H + 2,015`. The replay applies the **3.5–56 day** duration bounds, proof-of-work limit, and compact target encoding. For target `T`, expected hashes per block are `2^256 / (T + 1)`. The realised effective hash rate for the remaining **1,007 intervals** uses their expected work divided by elapsed seconds. Random block arrivals contribute noise to that estimate. [Bitcoin Core retarget rule](https://github.com/bitcoin/bitcoin/blob/master/src/pow.cpp), [Compact encoding](https://github.com/bitcoin/bitcoin/blob/master/src/arith_uint256.cpp), [Block work](https://github.com/bitcoin/bitcoin/blob/master/src/chain.cpp)

## Rolling evaluation

The 2011 epochs provide history. The first window fits on 2012–2014, validates on 2015, and tests on 2016. The window advances by one year through the partial 2026 test. Each fit and selection uses outcomes resolved before its UTC cutoff. The selected specification is refitted on eligible outcomes from the preceding four origin years and held fixed for the test year. All **291 test origins** resolved by the snapshot, including **24** in 2026. [Time-series cross-validation](https://otexts.com/fpp3/tscv.html)

The flat benchmark predicts zero change. Pace extends the observed average block spacing. The rolling challenger blends the midpoint hash rate with the mean rate of the previous 1, 3, or 6 resolved epochs. Train each lookback over history weights from 0% to 30% in five-point steps. Choose the lookback on validation difficulty MAE and refit its weight. Equal errors favour a smaller weight during fitting and a shorter lookback during validation. Report difficulty MAE in percentage points, paired differences versus pace, and mean absolute relative error for models that forecast hash rate.

The exploratory extension expands training and refit back to 2012 and keeps the same validation and test origins. Its 50/50 ensemble averages the rolling and expanding hash-rate forecasts before applying the retarget rule. The extension reuses the already-reviewed test history.

## Prediction intervals

The timing models use a Gamma distribution with mean equal to projected remaining time. Its relative standard deviation is the larger of `1 / sqrt(1,007)` and the root mean square of `actual remaining time / projected remaining time − 1` on the four-year refit sample. The 10th and 90th time percentiles map to the upper and lower difficulty bounds. Flat uses the same sample’s 10th and 90th percentiles of realised difficulty change. Report observed coverage and median width for the nominal 80% intervals. [Block-arrival study](https://arxiv.org/abs/1801.07447), [Gamma quantiles](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.gamma.html)

## Electricity scenario

The scenario uses a Bitmain Antminer S21 at its nominal **200 TH/s** and **3.5 kW** wall draw, consuming **0.084 MWh per day** at 100% uptime. It fixes BTC at **€60,000**, fees at **0.10 BTC per block**, and the pool fee at **2%**. Use the subsidy at the adjustment height. The electricity-only threshold is expected daily revenue after pool fees divided by daily MWh. The threshold interval holds the price and rig assumptions fixed while difficulty varies. [Bitmain S21 specifications](https://support.bitmain.com/hc/en-us/articles/23794895251609-S21-Specification), [Bitcoin subsidy rule](https://github.com/bitcoin/bips/blob/master/bip-0042.mediawiki)

## Reproduce the outputs

Open the [notebook](bitcoin_mining_difficulty.ipynb) from the project root and run all cells from a clean Python kernel. The verified run used Python 3.14.6 with pandas, SciPy, Matplotlib, and Jinja2. The pilot and cutoff checks call the public APIs. The historical extract reads saved batches from `data/raw/esplora_batches` as available.

The clean-kernel run checked **871 batches with zero new batch downloads**, reproduced **435 retargets**, and verified **1,455 rows** in the [dated forecast table](output/bitcoin_forecast_results_2026-11-30.csv). The table has one row per forecast origin and model. The notebook also saves the [forecast chart](output/figures/difficulty_forecast_vs_realised.png).
