# Reproduce the Bitcoin difficulty and electricity analysis

The [interactive report](index.html) and its [forecast](report/forecast-performance.png) and [electricity](report/electricity-break-even.png) screenshots present the fixed 30 November 2026 UTC snapshot. Open the downloaded HTML in a browser. The report makes no API calls.

## Set up the notebook

Open PowerShell in the repository root with Python 3.14.6 on your PATH. The verified run used Anaconda Python 3.14.6 on Windows. The direct dependency versions are in [requirements.txt](requirements.txt).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name bitcoin-replay --display-name "Python (Bitcoin replay)"
.\.venv\Scripts\python.exe -m notebook bitcoin_mining_difficulty.ipynb
```

In the [notebook](bitcoin_mining_difficulty.ipynb), select **Python (Bitcoin replay)**. Start with a clean kernel and run the cells in order. The small pilot and timestamp-cutoff checks use the public Esplora and mempool.space APIs, including when the historical batch cache is complete. [Esplora API](https://github.com/Blockstream/esplora/blob/master/API.md#blocks) · [mempool.space API](https://mempool.space/docs/api)

## Build or reuse the batch cache

The notebook stores the historical Esplora responses under `data/raw/esplora_batches/`. The original cache was built over two sessions. A clean-kernel rerun passed with the complete original cache. An empty-cache run of the public package remains unverified.

The bulk download cell reuses existing files, saves each new batch as it arrives, and waits two seconds after each new batch. If a network error or HTTP 429 stops it, keep the files, wait for the service to recover or for the displayed `Retry-After` period, and rerun that cell. Continue when it reports **871/871** checked batches. [Blockstream Explorer API](https://blockstream.com/blockchain-data-explorer-api)

The [snapshot manifest](data/header_snapshot_manifest.json) records the source URL, original retrieval time, and SHA-256 hash of each local response envelope. A fresh retrieval writes new timestamps, so use the header and result checks below to compare runs. Redistribution terms for the original cached responses remain unverified. [Blockstream Terms of Use](https://blockstream.com/terms)

## Verify the outputs

| Check | Expected result |
| --- | --- |
| Snapshot cutoff | Block **978,255**, 30 November 2026 at 23:58:21 UTC |
| Required headers | **1,306/1,306**, zero missing heights |
| Retarget replay | **435/435** exact compact-target matches |
| Test origins | **291**, including **24** from January through November 2026 |
| Results CSV | **1,455** unique forecast-height/model pairs, **291** per model |
| Difficulty mean absolute error | Pace **2.3692 pp**, rolling **2.3401 pp**, ensemble **2.3489 pp** |

The notebook regenerates the [results CSV](output/bitcoin_forecast_results_2026-11-30.csv), snapshot manifest, and [research figures](output/figures). The CSV stores difficulty changes as percentages, difficulty errors and widths in percentage points, hash rates in hashes per second, and electricity thresholds in EUR/MWh. The `evaluation` column identifies primary and exploratory results. [Sources and methodology](SOURCES_AND_METHODS.md)
