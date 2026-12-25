# PakPriceSentinel

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24229151.svg)](https://doi.org/10.5281/zenodo.24229151)
[![tests](https://github.com/MHKhan50/pakistan-essential-price-shock-early-warning-v0.1.0/actions/workflows/tests.yml/badge.svg)](https://github.com/MHKhan50/pakistan-essential-price-shock-early-warning-v0.1.0/actions/workflows/tests.yml)

**Leakage-safe, cross-city early warning of essential-item price shocks in Pakistan**  
Version: `0.2.0` · Research prototype · 4 December 2026

## Research objective

Test whether a lightweight model trained across Pakistan Bureau of Statistics (PBS) city–item price series can forecast next-week increases in essential-item prices, and whether calibrated prediction intervals can support a useful two-level watch/alert system. The primary research question is:

> Can pooled learning across PBS city–item panels improve one-week-ahead price-change forecasts and price-shock detection over simple historical baselines, while preserving chronological evaluation and uncertainty reporting?

The default event definition is a **5% or greater week-on-week price increase** for the same item in the same city. This is an experimental threshold, not an official PBS or food-security classification. Sensitivity runs at 3% and 10% are recommended before any policy interpretation.

## Why this matters in Pakistan

PBS reports the weekly Sensitive Price Indicator (SPI) using 51 essential items observed in 50 markets across 17 cities. Its weekly city/item annexures create a practical basis for monitoring short-term price movements. Food affordability is a real policy concern: the IPC analysis released on 17 April 2026 classified about 7.5 million people (21% of the analysed population) in Phase 3 or above for December 2025–March 2026. FEWS NET's June 2026 outlook also describes poor households' exposure to food-price volatility and constrained purchasing power. This project studies **market price signals only**; it does not infer household food insecurity or IPC phases from prices.

## Research contribution (prototype claim, not a novelty guarantee)

1. A reproducible city–item panel preparation pipeline that excludes non-average, missing, unavailable and reported-zero price cells rather than treating zero as a real price.
2. A pooled ridge forecaster using only lagged within-series returns, evaluated against zero-change and group-median baselines.
3. A chronological train/calibration/test protocol with split-conformal residual intervals and two-level `NORMAL` / `WATCH` / `ALERT` outputs.
4. City/item-level prediction exports and metrics for forecast error, event detection, empirical interval coverage and false watches.

This is a research prototype, not a deployed early-warning service. A formal literature review is still required before claiming a novel contribution.

## Data provenance and scope

The reproducible downloader fetches the `weekly_spi_city_item_prices.csv` file curated by OpenDoc Pakistan from PBS weekly SPI Excel annexures. The dataset card documents a weekly city/item series from **23 October 2025 through 2 July 2026** and describes its source files and parsing process. The source file is pinned to a specific Hugging Face file revision and SHA-256 checksum in `scripts/fetch_data.py`.

- Official PBS Price Statistics page: <https://www.pbs.gov.pk/price-statistics/>
- Curated dataset card and provenance: <https://huggingface.co/datasets/opendoc-pakistan/pakistan_inflation_and_prices>
- Exact source CSV: <https://huggingface.co/datasets/opendoc-pakistan/pakistan_inflation_and_prices/resolve/54c5231/data/processed/weekly_spi_city_item_prices.csv>

**Important data caveats:** the pinned city/item file is a historical snapshot ending 2 July 2026, not a live feed. PBS has since published newer weekly SPI releases; the project does not silently merge them. The curated dataset's card displays `cc-by-4.0`, but its own provenance section says PBS does not state an explicit open redistribution licence for the underlying official source data. See `DATA_LICENSE.md`; do not assume PBS data are CC-BY or public domain.

No external price observations are bundled in this repository. The included synthetic generator is for tests and software smoke runs only; its output is explicitly labelled synthetic and must never be described as observed Pakistani market prices.

## Requirements

- Python 3.9 or newer
- Standard library only; no NumPy, pandas, scikit-learn, GPU or cloud account required
- Designed for small local runs, including a MacBook Air M4 with 16 GB memory

## Quick start

From the repository root:

```bash
python3 --version
python3 -m unittest discover -s tests -v
python3 -m scripts.generate_synthetic --out data/synthetic/demo_prices.csv --weeks 52 --cities 4 --items 6 --seed 20261109
python3 -m scripts.prepare_data --input data/synthetic/demo_prices.csv --out data/processed/demo_prices_clean.csv
python3 -m scripts.run_experiment --input data/processed/demo_prices_clean.csv --out results/synthetic_smoke
```

The synthetic run validates the pipeline mechanics only. Do not use its scores as evidence about Pakistan's real price dynamics.

## Official-source data workflow

```bash
python3 -m scripts.fetch_data --out data/raw/weekly_spi_city_item_prices.csv
python3 -m scripts.prepare_data --input data/raw/weekly_spi_city_item_prices.csv --out data/processed/weekly_prices_clean.csv
python3 -m scripts.run_experiment --input data/processed/weekly_prices_clean.csv --out results/official_spi
```

The fetch step verifies the pinned file checksum and fails closed if the downloaded bytes differ. If Python's download is refused or returns different bytes, download the same URL with `curl -L` and check it with `shasum -a 256` (expected `010b8bf4…`). If the upstream curator replaces the file, review its provenance and update the pinned revision/checksum deliberately rather than bypassing verification.

## Outputs

`results/<run-name>/` contains:

- `metrics.csv` — model-level forecast and shock-detection metrics;
- `predictions.csv` — per city/item/date forecasts, conformal bounds and alert state;
- `summary.json` — run configuration, temporal split boundaries and observation counts.

Models:

- `zero_change`: predicts zero next-week log return;
- `group_median`: predicts the training-only median return for the same city/item, falling back to the training global median for unseen groups;
- `pooled_ridge`: a single ridge model trained across all city/item panels using seven lag-derived features.

The `WATCH` state is raised when the upper prediction bound reaches the configured shock threshold. `ALERT` is raised when the lower bound reaches it. These are research labels, not operational advice.

## Results on official PBS data (v0.2.0)

First run of the full pipeline on the pinned PBS weekly SPI city–item file: 51 items in 17 cities, 30,240 clean weekly prices, 22,464 forecast examples over 26 forecast weeks. Chronological split: fit on origins up to 26 February 2026, calibrate on 5 March – 2 April, test on **6 untouched weeks, 9 April – 14 May 2026 (5,184 city–item forecasts)**. Conformal intervals target 90% coverage.

**Forecast error** (one-week-ahead log return; lower is better)

| Model | MAE | RMSE | 90% interval coverage | Mean interval width |
|---|---|---|---|---|
| zero_change | **0.0151** | **0.0514** | 0.907 | 0.108 |
| group_median | 0.0162 | 0.0532 | 0.903 | 0.115 |
| pooled_ridge | 0.0190 | 0.0525 | 0.911 | 0.120 |

![Forecast error and interval coverage](figures/forecast_errors.png)

**Shock detection** (`WATCH` when the upper bound reaches the threshold)

| Threshold | Shocks in test | Model | Watch precision | Watch recall | False watches per 100 |
|---|---|---|---|---|---|
| 3% | 347 (6.7%) | zero_change | 0.067 | 1.000 | 93.3 |
| | | pooled_ridge | 0.052 | 0.726 | 89.2 |
| 5% | 243 (4.7%) | zero_change | 0.047 | 1.000 | 95.3 |
| | | group_median | 0.040 | 0.819 | 91.1 |
| | | pooled_ridge | 0.025 | 0.449 | 82.9 |
| 10% | 97 (1.9%) | all three | 0.000 | 0.000 | 0.0 |

No model raised a single `ALERT` (lower bound above the threshold) at any threshold. Full tables: `results/official_spi_t0.03/`, `t0.05/` and `t0.10/` (`metrics.csv`, `summary.json`). Predictions are not committed because they contain PBS-derived prices.

What the numbers say:

- **The pooled ridge does not beat the simplest baseline.** Predicting "no change" has the lowest error. The median weekly price change in the test weeks is exactly 0%: most SPI prices stay the same from one week to the next, and four weeks of past returns carry little information about the next one.
- **The intervals are honest but too wide to warn.** Coverage is close to the 90% target for every model, but the interval half-width (about 5.4–6.0% in log terms) is larger than a 3% or 5% shock, so `WATCH` fires for almost every series and means nothing. At 10% it never fires. This is a calibration success and a warning failure.
- **Many shocks are not market dynamics.** The items with the most 5% shocks in the test weeks were Hi-Speed Diesel (33% of city-weeks), wheat flour bags and tomatoes (25% each), and petrol and onions (17%). Fuel prices are set by government notification, and seasonal vegetables jump with supply; neither is visible in an item's own recent returns.

So v0.2.0 is a **negative result**: on this snapshot, lagged own-price features are not enough for weekly shock warning in Pakistan. It sets the bar any richer model has to clear. Next steps: add administered-price calendars (fuel notifications), cross-item and cross-city signals, and multiple rolling-origin folds over newer PBS releases, and report recall at a fixed false-watch budget instead of a fixed interval.

## Reproducibility and evaluation

The data pipeline keeps only rows with `price_type=avg`, `availability_status=reported`, and a finite positive `price_pkr`. It rejects duplicate city–item–week keys. Forecast examples require six consecutive weekly observations: four lagged weekly returns, the current price and the next week's price. Missing weeks are not interpolated. PBS releases sometimes move by a day around public holidays, so consecutive releases 6 to 8 days apart count as consecutive weeks; a longer gap (a missing release) breaks the window.

The default experiment sorts unique forecast-origin weeks and uses the earliest 60% for fitting, the next 20% for residual calibration, and the final 20% for the untouched test. All features are historical at forecast time. The ridge model is fitted on the training block only; conformal residual quantiles are estimated on the subsequent calibration block only. No random row split is used.

See `docs/research_protocol.md`, `docs/data_dictionary.md`, `docs/source_register.md` and `docs/limitations.md` before interpreting results. Report all three baselines, the exact data period, missingness, shock prevalence, threshold sensitivity and city/item disaggregation. A single temporal holdout is an initial benchmark, not sufficient evidence of robust generalisation; later work should use multiple rolling-origin folds and additional PBS releases.

## Tests

```bash
python3 -m unittest discover -s tests -v
```

Tests use temporary synthetic fixtures. They do not download data or require network access.

## Licence and citation

- Source code: MIT (`LICENSE`).
- Underlying PBS observations: see `DATA_LICENSE.md`; this repository does not redistribute the PBS-derived CSV.
- Citation metadata: `CITATION.cff`.

## Research integrity

Do not claim that synthetic observations are real, that model outputs establish causal drivers, or that a market-price alert measures household hunger. Do not claim operational accuracy until the official-source pipeline has been run, results have been independently checked, and out-of-time evaluation has been repeated on newer releases.

## Authors

**Muzammal Hussain**

Software engineer, data scientist and AI researcher based in Glasgow, United Kingdom (ORCID: [0009-0001-2570-5686](https://orcid.org/0009-0001-2570-5686)).
