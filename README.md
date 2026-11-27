# 🌦️ 10-Year Historical Weather Pattern Analysis

An end-to-end time-series data pipeline and Exploratory Data Analysis (EDA) project built in Python (`pandas` & `matplotlib`). This project ingests 10 years of daily meteorological data via REST API, resolves common date-parsing and time-zone alignment pitfalls, and identifies seasonal rainfall patterns alongside multi-year temperature shifts.

---

## 🎯 Project Objectives

* **Automated Data Ingestion:** Fetch 10 years (~3,652 daily records) of historical reanalysis weather data directly from the [Open-Meteo Historical Weather API](https://open-meteo.com/) without relying on pre-cleaned static CSVs.
* **Date-Field Cleaning & Auditing:** Convert raw string timestamps into strict `datetime64` objects, handle malformed entries safely, enforce local timezone boundaries, and verify calendar continuity against missing days.
* **Seasonal vs. Secular Trend Analysis:** Separate recurring annual cycles (average monthly rainfall accumulation) from long-term shifts (annual mean temperature changes).

---

## 🛠️ Tech Stack

* **Environment:** Google Colab / Jupyter Notebook
* **Language:** Python 3
* **Libraries:** `pandas`, `requests`, `matplotlib`

---

## 📂 Repository Structure

```text
├── weather_pattern_analysis.ipynb   # Main Google Colab notebook with step-by-step pipeline
├── README.md                        # Project documentation
└── outputs/                         # Generated charts (optional)
```

---

## 🔄 Data Pipeline Workflow

### 1. API Extraction
Queries the Open-Meteo ERA5 archive endpoint for daily mean temperature (`temperature_2m_mean`) and total daily precipitation (`precipitation_sum`) configured to the target city's local timezone (`Asia/Kolkata` by default) so 24-hour daily totals do not split across UTC midnight boundaries.

### 2. Data Wrangling & Date Validation
* **Type Enforcement:** Parses raw string dates using `pd.to_datetime(..., format="%Y-%m-%d", errors="coerce")` to prevent alphabetical sorting errors and catch corrupt records as `NaT`.
* **Completeness Audit:** Generates a synthetic reference calendar via `pd.date_range()` and runs `.difference()` against the `DatetimeIndex` to verify zero silently skipped calendar days.
* **Feature Engineering:** Extracts `year`, `month_num` (for chronological sorting), and `month_name` (for readable chart labels).

### 3. Aggregation & Pattern Detection
* **Wettest Month Calculation:** Sums daily rainfall by `(year, month)` first to capture true monthly accumulation, then averages across the 10-year window.
* **Temperature Trend Analysis:** Uses time-series resampling (`resample("YE").mean()`) to track annual mean temperature shifts across the decade.

### 4. Visualization
Generates a dual-panel Matplotlib figure comparing:
1. **Bar Chart:** Average monthly rainfall distribution (seasonal cycle).
2. **Line Plot:** Annual mean temperature trajectory over 10 years.

---

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com/) and upload `weather_pattern_analysis.ipynb` (or copy the code cells into a new notebook).
2. *(Optional)* Update the configuration variables in Step 1 to analyze any city worldwide:

```python
LATITUDE = 12.9716
LONGITUDE = 77.5946
START_DATE = "2016-01-01"
END_DATE = "2025-12-31"
```

3. Run all cells (`Runtime` → `Run all`). No API key or external dataset download is required.

---

## 💡 Key Analytical Takeaways

* **Chronological vs. Alphabetical Grouping:** Grouping solely by month names (`Jan`, `Feb`, `Mar`) sorts alphabetically (`Apr`, `Aug`, `Dec`). Retaining a numeric month key (`1–12`) preserves true seasonal order.
* **Cumulative vs. Rate Metrics:** Averaging daily rainfall directly per month understates total precipitation; aggregating monthly totals per year before averaging accurately reflects expected monthly rainfall.
* **Timezone Alignment:** Aligning API queries to local timezones prevents late-night precipitation events from splitting across two separate calendar days.
