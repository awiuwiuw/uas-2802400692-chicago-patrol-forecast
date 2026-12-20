# Predictive Analytics for Urban Crime: Incident Trends and Resource Planning

**Andrew Joey Willar** · NIM 2802400692 · Class LA18
Enterprise Analytics (ISYS6933003), BINUS University · UAS take-home project

| | |
|---|---|
| Dashboard (GitHub Pages) | https://awiuwiuw.github.io/uas-2802400692-chicago-patrol-forecast/dashboard/dashboard.html |
| Dashboard (file in this repo) | [`dashboard/dashboard.html`](dashboard/dashboard.html) |
| Notebook | [`notebook/2802400692_analysis.ipynb`](notebook/2802400692_analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/awiuwiuw/uas-2802400692-chicago-patrol-forecast/blob/main/notebook/2802400692_analysis.ipynb) |
| Report | [`report/Report_2802400692_Andrew_Joey_Willar.docx`](report/Report_2802400692_Andrew_Joey_Willar.docx) |
| Slides | [`slides/Chicago_Patrol_Analytics.pdf`](slides/Chicago_Patrol_Analytics.pdf) |

## Case summary

Chicago Police Department district commanders have to split a limited pool of patrol hours across 22 police districts every week. Splitting it equally, or copying last week's activity, ignores how strongly demand differs between districts and how it moves with the season. This project uses 552,983 reported incidents (5 Aug 2024 to 25 Nov 2026) to forecast how many incidents each district will report in the next seven days, and then tests whether that forecast puts patrol hours in the right places. A tuned Random Forest forecasts the seven-day total with an MAE of 15.6 incidents per district-week, 17.2% lower than the naive "same as last week" rule (18.9); Linear Regression is about as accurate (15.3). In a simulation with an illustrative budget of 10,000 patrol hours per week, a forecast-based split puts about 370 hours in the wrong district each week, against 451 when copying last week and 1,235 with an equal split. A surge alert built on the forecast is precise (0.67) but catches only 2 of 31 real surges, so it should prompt a human review rather than trigger extra patrols on its own.

## Dataset

- **Source:** City of Chicago, *Crimes - 2001 to Present* (dataset `ijzp-q8t2`), Chicago Data Portal: https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2
- **Licence:** City of Chicago Data Portal Terms of Use: https://www.chicago.gov/city/en/narr/foia/data_disclaimer.html. The dashboard footer carries the disclaimer the terms require.
- **File used:** `data/raw/chicago_crimes_raw.csv.gz` (13.5 MB), a portal export covering 4 Aug 2024 to 26 Nov 2026 (554,222 rows, 10 columns). The export stopped at 4 Aug 2024 because of a server error; the five error-message lines at the end of the file are removed in preprocessing.
- The portal is updated daily, so a new download would give slightly different numbers. The notebook therefore uses the stored file. If the file is missing (for example in a new Google Drive copy), it first copies the same file from this repository, checked by its SHA-256, and only calls the API if that fails.
- Real, public data. No synthetic or AI-generated records.

## Key questions

1. **Descriptive:** How are reported incidents distributed across districts, months, weekdays and hours, and which crime types dominate?
2. **Predictive:** Can previous incident counts, calendar features and police district forecast the number of reported incidents per district over the next seven days better than a naive "same as last week" rule?
3. **Prescriptive:** If weekly patrol hours are allocated in proportion to the forecast instead of equally or in proportion to last week's counts, how many patrol hours are misallocated, and which districts should be flagged for a surge?

## Dashboard

- Public link (no login): https://awiuwiuw.github.io/uas-2802400692-chicago-patrol-forecast/dashboard/dashboard.html
- File: `dashboard/dashboard.html`. It is a standalone Plotly page with plotly.js embedded, so it also opens offline straight from the repository.
- Sections: **Overview** (4 KPI cards and the recommendation), **Patrol plan** (next-week forecast by district with surge flags, misplaced hours by policy), **Forecast quality** (actual vs forecast with a district filter and 8W/16W/All buttons, error by district, model table) and **History** (monthly trend, crime mix, weekday-hour heatmap).
- Screenshots: `dashboard/screenshots/`.

## How to run the notebook

**Google Colab (how the notebook was built)**
1. Click [Open in Colab](https://colab.research.google.com/github/awiuwiuw/uas-2802400692-chicago-patrol-forecast/blob/main/notebook/2802400692_analysis.ipynb), or upload the notebook to Colab.
2. Put this repository folder in Google Drive as `My Drive/Enterprise Analytics/uas-2802400692-chicago-patrol-forecast/`, with the same subfolders (`notebook/`, `data/raw/`, `data/processed/`, `pipeline/`, `dashboard/`, `report/figures/`).
3. *Runtime > Run all*. The first cell mounts Drive, moves into `notebook/` and installs the versions in `requirements.txt` if Colab has different ones. If it installs anything, the runtime restarts once; then choose *Run all* again.

**Locally**
```bash
pip install -r requirements.txt
cd notebook
jupyter notebook 2802400692_analysis.ipynb     # then Kernel > Restart and Run All
```

All paths are relative (`../data/raw/...`) and the random seed is fixed (`SEED = 42`), so the notebook gives the same numbers each run. It writes `data/processed/`, `pipeline/data_pipeline.png`, `report/figures/` and `dashboard/dashboard.html`.

## Repository structure

```
uas-2802400692-chicago-patrol-forecast/
├── README.md
├── report/
│   ├── Report_2802400692_Andrew_Joey_Willar.docx
│   └── figures/                  report figures written by the notebook
├── notebook/
│   └── 2802400692_analysis.ipynb
├── dashboard/
│   ├── dashboard.html
│   └── screenshots/
├── data/
│   ├── raw/chicago_crimes_raw.csv.gz
│   └── processed/                daily_district_counts.csv, model_dataset.csv
├── pipeline/
│   └── data_pipeline.png
├── slides/
│   └── Chicago_Patrol_Analytics.pdf
└── requirements.txt
```

## Use of AI tools

I used **Claude (Anthropic)**, in the Claude chat interface and in Claude Code in the Claude desktop app, to help write and debug the notebook code (pipeline, preprocessing, models, simulation and dashboard), to suggest methods such as the seven-day target, the chronological split with a gap and the noise-floor check, to rebuild the notebook so it runs in Google Colab, and to draft and edit the language of the report. Every number in the report and on the dashboard comes from running the notebook on the real data file; no data or results were generated by AI. Example prompts and what I changed are listed in Appendix A of the report.
