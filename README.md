# Bitcoin Mining Difficulty and the Break-Even Electricity Price

A rolling history blend reduced mean absolute error from **2.369 to 2.340 percentage points** versus extending the observed mining pace. The difference was **0.029 pp (1.23%)** across **291** midpoint forecasts from 2016 through 30 November 2026 UTC. The models tied through 2022. All observed gains came from 2023 onward.

Open [index.html](index.html) in a browser after downloading the repository to explore the year and epoch selectors. The report works offline. [Forecast performance screenshot](report/forecast-performance.png) · [Electricity break-even screenshot](report/electricity-break-even.png)

## Forecast results

| Model | Difficulty MAE (pp) | Mean absolute relative hash-rate error | Coverage of nominal 80% interval |
| --- | ---: | ---: | ---: |
| Flat | 5.095 | N/A | 84.9% |
| Pace | 2.369 | 4.67% | 88.7% |
| Rolling history blend | **2.340** | **4.61%** | 89.7% |
| Expanding history blend | 2.369 | 4.67% | 88.7% |
| 50/50 ensemble | 2.349 | 4.63% | 88.3% |

Each forecast uses the blocks observed by the epoch midpoint. The rolling model blends the observed hash-rate estimate with recent completed epochs. Training, validation, and refitting use outcomes available by their respective dates. The expanding model and ensemble are exploratory comparisons on the same test history. The expanding fit assigned zero weight to history in every test year.

The small average gain leaves substantial risk when block pace changes abruptly. On 3 July 2021, difficulty fell **27.94%** after the rolling model forecast a **17.37%** drop. Blocks in the remainder of that epoch arrived every **15.66 minutes** on average, versus **12.11 minutes** projected. [Forecast versus realised chart](output/figures/difficulty_forecast_vs_realised.png) · [Annual MAE gain chart](output/figures/difficulty_mae_gain_by_year.png)

## Electricity break-even

At the 20 November 2026 forecast origin, an Antminer S21 had an estimated electricity-only break-even price of **€62.87/MWh**, with a nominal 80% band of **€60.89–€64.87/MWh**. At a **€65/MWh** tariff, the forecast implied a margin of **−€0.18/day** after electricity and before hardware, hosting, and overhead.

The scenario fixes BTC at **€60,000**, fees at **0.10 BTC/block**, the pool fee at **2%**, and uptime at **100%**. The S21 runs at a nominal **200 TH/s** with **3.5 kW** wall draw. The band reflects difficulty uncertainty under those assumptions. [2026 break-even chart](output/figures/s21_electricity_break_even_2026.png) · [Bitmain S21 specifications](https://support.bitmain.com/hc/en-us/articles/23794895251609-S21-Specification)

## Data and reproduction

The snapshot contains **1,306 required block headers**. The notebook reproduced **435 of 435** recorded retargets and verified **1,455** forecast rows, one per origin and model. The release includes the executed notebook, dated derived results, and provenance manifest. Raw API responses stay in the local cache. [Reproduction guide](REPRODUCE.md) · [Sources and methodology](SOURCES_AND_METHODS.md) · [Notebook](bitcoin_mining_difficulty.ipynb) · [Results CSV](output/bitcoin_forecast_results_2026-11-30.csv) · [Snapshot manifest](data/header_snapshot_manifest.json)

I ran the notebook and reviewed its outputs. I used Codex for help with code, validation checks, and report preparation.
