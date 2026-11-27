# Weather-Pattern-Analysis
Historical Weather Pattern Analysis (10-Year Time-Series EDA)

An end-to-end Python data analysis project built in Google Colab that extracts 10 years of historical weather data via REST API, validates and cleans time-series date fields, and uncovers seasonal rainfall cycles and multi-year temperature shifts.

Project Objectives

API Data Ingestion: Programmatically fetch 10 years (~3,652 daily records) of historical reanalysis weather data without relying on pre-cleaned static CSVs.

Date-Field Wrangling & Validation: Enforce strict datetime schemas, audit calendar continuity to detect missing dates, and engineer chronological grouping features.

Pattern & Trend Analysis: Separate seasonal precipitation patterns (average monthly rainfall accumulation) from long-term climate shifts (annual mean temperature trends).

Data Visualization: Communicate seasonal distributions and multi-year trajectories using clean, dual-panel charts.

Tech Stack

Environment: Google Colab / Jupyter Notebook

Language: Python 3

Libraries: pandas, requests, matplotlib

Data Source: Open-Meteo Historical Weather API (ERA5 Reanalysis Archive)

Project Workflow

Data Extraction (requests):

Queries the Open-Meteo Archive API for daily mean temperature (temperature_2m_mean) and total precipitation (precipitation_sum) aligned to the local timezone (Asia/Kolkata).

Date Cleaning & Integrity Checks (pandas):

Parses raw date strings into datetime64[ns] objects using pd.to_datetime(..., format="%Y-%m-%d", errors="coerce").

Audits for silent gaps by comparing the dataset's DatetimeIndex against a complete synthetic calendar generated via pd.date_range().

Extracts year, month_num (1–12), and month_name (Jan–Dec) to ensure chronological sorting rather than alphabetical sorting.

Aggregation & Resampling:

Computes true monthly rainfall totals per year before averaging across the 10-year window to identify the wettest months.

Uses time-series resampling (.resample("YE")) to track annual mean temperature shifts.

Visualization (matplotlib):

Generates a bar chart of average monthly rainfall alongside a line plot of annual mean temperature trends.

How to Run

Open the .ipynb notebook in Google Colab (or clone this repository locally):

git clone https://github.com/your-username/weather-pattern-analysis.git
cd weather-pattern-analysis


Install required dependencies (pre-installed in Google Colab):

pip install pandas requests matplotlib


(Optional) Update LATITUDE, LONGITUDE, START_DATE, and END_DATE in Step 1 to analyze any city worldwide.

Run all cells sequentially.

Key Takeaways & Challenges Solved

Chronological vs. Alphabetical Sorting: Grouping solely by month names sorts alphabetically (Apr, Aug, Dec). Pairing month_num with month_name preserves calendar order while keeping chart labels readable.

Timezone Alignment: Specifying the local timezone in the API request prevents late-night weather events from splitting across UTC calendar boundaries.

Cumulative vs. Daily Averages: Summing rainfall by (year, month) prior to averaging across years accurately reflects expected monthly rainfall accumulation rather than daily averages.

Future Improvements

Add an Ordinary Least Squares (OLS) linear regression trendline to quantify the exact temperature slope (°C/decade) and statistical significance.

Track extreme weather frequency by counting days exceeding heavy rainfall thresholds (> 50 mm/day) per year.

Scale ingestion to compare multiple cities side-by-side and export cleaned datasets to Parquet format to preserve schema metadata.
