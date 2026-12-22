# Weather Conditions and Air Pollution in Ankara: An Hourly PM2.5 Analysis (2024–2026)

This repository contains the code, data summaries, final report, research poster, and presentation slides for the **SENG425 – Data Science** final project at Ankara Yıldırım Beyazıt University. The project analyzes how meteorological conditions relate to hourly fine particulate matter ($\text{PM}_{2.5}$) concentrations in Ankara between **1 January 2024 and 20 December 2026**.

## Overview & Research Questions

The study combines two independent REST API data sources and applies exploratory data analysis, statistical resampling, and chronological machine learning regression to answer three questions:

1. How did hourly $\text{PM}_{2.5}$ levels change across 2024, 2025, and 2026 when compared over identical calendar windows?
2. Which meteorological conditions accompany elevated $\text{PM}_{2.5}$ episodes?
3. Can supervised machine learning models estimate contemporaneous (same-hour) $\text{PM}_{2.5}$ more accurately than a historical Month–Hour Baseline?

## Key Findings

* **Fair Three-Year Comparison (Jan 1 – Dec 20, 8,496 matched hours/year):**
  * **2024:** 19.44 $\mu\text{g/m}^3$
  * **2025:** 21.93 $\mu\text{g/m}^3$
  * **2026:** 17.41 $\mu\text{g/m}^3$ (**20.6% lower than 2025**)
  * Seven-day block bootstrap 95% CI for `2025 − 2026`: **[+2.13, +6.72] $\mu\text{g/m}^3$**
* **Seasonal Variation:** Winter 2025 averaged **41.16 $\mu\text{g/m}^3$** compared to **10.59 $\mu\text{g/m}^3$** in Summer 2025.
* **High-Pollution Profile ($\text{PM}_{2.5} \ge 42.3\ \mu\text{g/m}^3$, pre-2026 P90 threshold):** Elevated hours accounted for 7.50% of 2024, 12.57% of 2025, and 7.07% of 2026, coinciding on average with 4.29 °C temperature, 79.93% relative humidity, and 5.57 km/h wind speed.
* **Machine Learning Results (Blind 2026 Holdout):**
  * **Random Forest** (selected strictly via historical CV MAE, not test MAE) achieved **Test MAE = 6.002 $\mu\text{g/m}^3$**, **RMSE = 8.913 $\mu\text{g/m}^3$**, and **R² = 0.659**.
  * This represents a **24.02% reduction in MAE** relative to the historical Month–Hour Baseline (7.899 $\mu\text{g/m}^3$).

## Data Sources & Methodology

* **Open-Meteo Historical Weather API (ERA5):** Temperature (2m), relative humidity (2m), wind speed (10m), precipitation, and sea-level pressure.
* **Open-Meteo Air Quality API (CAMS Europe):** Hourly $\text{PM}_{2.5}$ (target) plus descriptive pollutants ($\text{PM}_{10}$, $\text{NO}_2$, $\text{O}_3$, $\text{SO}_2$), which were excluded from ML inputs to prevent target-proxy leakage.
* **Preprocessing:** 26,040 complete hourly records (`Europe/Istanbul`) with zero missing values across all ten raw variables. No target fabrication or interpolation was used.
* **Validation:** Chronological split using 2024–2025 (17,544 hours) for training/CV and 2026 (8,496 hours) as the holdout window, with 3 expanding `TimeSeriesSplit` folds and a 24-hour gap.

## Repository Contents

* `SENG425_NurmirayKalkan_23050921003_ProjectCode.ipynb` – End-to-end executable notebook (data collection, EDA, modeling, and export).
* `docs/` – PDF versions of the final report, research poster, and presentation slides.
* `tables/` – Summary CSV/JSON outputs (model metrics, seasonal errors, pairwise bootstrap comparisons).
* `DATA_SOURCES.txt`, `environment.json`, `RESEARCH_METADATA.json` – Provenance and reproducibility metadata.

## How to Run

1. Open `SENG425_NurmirayKalkan_23050921003_ProjectCode.ipynb` in Google Colab or Jupyter.
2. Run all cells sequentially to fetch the API data, train all seven model configurations, and regenerate the evaluation tables and figures.

## Limitations

* Air-quality values are **CAMS gridded model estimates**, not direct ground-truth station measurements.
* The final 141 hours of weather data (15–20 Dec 2026) use a recent-weather API supplement.
* Correlations describe linear associations, not causation.
* Models perform **contemporaneous (same-hour) estimation**, not next-day forward forecasting.
