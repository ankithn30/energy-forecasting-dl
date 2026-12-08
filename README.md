# energy-forecasting-dl

**OPIM 5509 (Introduction to Deep Learning) final project.** Your own Keras model forecasts **Connecticut's electricity
load for the next 24 hours, every hour**, on Google Cloud. A class leaderboard scores it live. Built for Dr. Dave's
course at UConn. Every student forks this repo into their **own** energy project on Google Cloud.

(OPIM 5512 uses a different repo, [`energy-forecasting`](https://github.com/drdave-teaching/energy-forecasting), with
scikit-learn models. The two courses never share a repo, a function or a leaderboard.)

## ForecastKnight: notebook results

I trained and deployed Keras models to forecast Connecticut's electricity demand for the next 24 hours, refreshed hourly on Google Cloud. The models use the prior week of load, calendar features, and weather for Bradley International Airport. I trained on **2023–2024**, tuned on **2025**, and evaluated on a separate **2026** holdout.

### 2026 holdout scores

Skill is measured against **same hour yesterday**; higher is better. Point models use **MAE skill**, while interval models use **CRPS skill**. Coverage is the share of hours when actual demand fell inside the nominal 80% interval.

| Notebook / model | Weather | MAE skill | CRPS skill | Hours inside the 80% range |
| --- | --- | ---: | ---: | ---: |
| [FP1: Basic 64-unit LSTM](FINAL_AnkithNagabandi_FP1_Basic_LSTM_Forecast.ipynb) | Observed | 52.5% | — | No range |
| [FP1b: Tuned Conv1D + GRU128](Notebooks/FINAL_AnkithNagabandi_FP1b_Tune_Your_LSTM.ipynb) | Observed | 59.4% | — | No range |
| [FP2: Final Conv1D + BiGRU128, widened 1.6×](Final_AnkithNagabandi_FP2_Probabilistic_LSTM.ipynb) | Observed | — | 71.7% | 73.0% |
| FP2b: Calibrated LSTM reference (offline) | Observed | — | 71.4% | 66.5% |
| FP2b: Tuned Conv1D + GRU64, widened 1.3× (offline) | Observed | — | 73.2% | 70.4% |

- **FP1b tuning:** Across six rounds, the best point model lowered 2025 validation MAE from **92.7 to 87.3 MW**. In the matched FP1b comparison, 2026 MAE skill rose from **56.4% to 59.4%**. The 52.5% above is from the standalone FP1 run.
- **FP2 model selection:** The final BiGRU lowered 2025 validation CRPS from **67.6 to 64.4 MW** versus the calibrated LSTM at nearly the same coverage. Widening the BiGRU interval **1.6×** increased average width from **214 to 343 MW** and raised coverage from **61.0% to 80.6%**. The 2026 holdout CRPS was **75.8 MW**.
- **FP2b experiment:** In a separate offline comparison, tuning lowered 2026 CRPS from **76.1 to 71.3 MW**. The FP2b candidate was not deployed.

### Live results

In the [class leaderboard](https://storage.googleapis.com/opim5509-dl-leaderboard-f26/index.html) window ending Dec. 4, 2026, ForecastKnight recorded **55.1% CRPS skill** and **87% coverage** using National Weather Service forecasts. ISO New England scored **60.5%** skill, the class median **72.3%**, and same hour yesterday **0%**. The separate Part 2 ranges view reported an **80 MW average miss** and a **319 MW average interval width**.

Live skill was **16.6 percentage points** below the 2026 holdout. Both the weather inputs and evaluation periods changed, so the gap does not isolate the effect of forecast weather. I would use ISO New England as the primary forecast and use ForecastKnight's upper bound to flag hours that warrant a closer reserve review.

## What runs every hour (Eastern time)

| Minute | Cloud Function | Source | Writes to `gs://<bucket>/energy/` |
|---|---|---|---|
| :05 | `scraper-weather-obs` | Iowa State Mesonet, Bradley Airport (BDL) reports | `datasets/bdl_weather_obs_master.csv` (one row per UTC hour) |
| :05 | `scraper-weather-forecast` | [forecast.weather.gov](https://forecast.weather.gov/MapClick.php?lat=41.9389&lon=-72.6832&FcstType=digital), Bradley | `datasets/bdl_weather_forecast_master.csv` (every snapshot: this hour + the next 24, with the NWS issue time) |
| :15 | `scraper-isone` | ISO New England web services, Connecticut zone (4004) | `datasets/ct_load_hourly_master.csv` (official metered, ~2.5 days late), `datasets/ct_load_5min_hourly_master.csv` (live, averaged per hour), `datasets/isone_ct_forecast_master.csv` (ISO-NE's own forecast) |
| :20 | `forecast-24h-dl` | your Keras model in `models/model.keras` + `models/model_card.json` | `forecasts/latest.csv` (24 rows: `target_hour_utc`, `predicted_low_mw`, `predicted_load_mw`, `predicted_high_mw`), `forecasts/history/`, `datasets/forecasts_master.csv`, `forecasts/run_summary.json` |

`forecast-24h-dl` needs the other three: the live load from `scraper-isone` and the weather forecast. `scraper-weather-obs`
is optional: nothing reads it yet, but it keeps a record of the real weather (one of the "Your turn" ideas in FP1 uses it).
All times are stored in **UTC** (`*_utc` columns = the hour the value begins), so daylight saving never duplicates or
drops a row.

## Set up (once)
Follow the **[OPIM 5509 Energy Project Setup Guide](https://colab.research.google.com/github/drdave-teaching/OPIM5509-notebooks/blob/main/FinalProject/Energy_Project_Setup_5509.ipynb)**:
a new Google Cloud project, **fork this repo**, Workload Identity Federation, 6 repository **variables** (`PROJECT_ID`,
`REGION`, `BUCKET_NAME`, `RUNTIME_SA`, `DEPLOYER_SA`, `WORKLOAD_IDENTITY_PROVIDER`) and 2 repository **secrets** from your
own free ISO Express account (`ISO_NE_USERNAME`, `ISO_NE_PASSWORD`). Without the secrets, `scraper-isone` deploys but
reports `"status": "skipped"`.

Then **Actions → Run workflow** on the four deploy workflows. Get course updates with **Sync fork → Update branch**, then
run "Deploy forecast-24h-dl" again.

## Train and ship a model
Train in Colab with the final project notebooks:
[FP1, a basic LSTM](https://github.com/drdave-teaching/OPIM5509-notebooks/blob/main/FinalProject/FP1_Basic_LSTM_Forecast.ipynb),
then [FP2, an LSTM that gives a range](https://github.com/drdave-teaching/OPIM5509-notebooks/blob/main/FinalProject/FP2_Probabilistic_LSTM.ipynb).
Each one ends by uploading `models/model.keras` and `models/model_card.json` to your bucket. A copy of every model you
ship is kept in `models/history/`.

Every hour `forecast-24h-dl` loads your model and builds its input with the **same function as the notebook**:
`make_window` (one 192-row table: the past week + the next 24 hours; a two-input model with `make_inputs` also works).
The weather is the **National Weather Service forecast** for Bradley that your `scraper-weather-forecast` saves every
hour. The card's `range_method` picks the range:

| `"range_method"` | Model | Low, expected and high |
|---|---|---|
| `"none"` | FP1 (one number per hour) | expected value only |
| `"lstm_quantiles"` | FP2 (20 percentiles per hour) | the model's own 10th, 50th and 90th percentiles |

`"range_widen": 1.3` (optional) stretches the range 30% around the expected value (FP2 picks it on 2025).

**Optional extension: HRRR weather.** `"weather": "hrrr"` in the card uses the newest run of NOAA's HRRR model from
Dr. Dave's class file instead of the NWS forecast. Two range methods use several runs (and always HRRR):
`"lstm_hrrr_runs"` (the spread of the forecasts made with each of the newest `hrrr_runs` runs, default 3) and
`"lstm_quantiles_pooled"` (every run's 20 percentiles pooled into one pile per hour). If the HRRR file is ever missing,
the NWS forecast is used and `range_method` gets `_nws` added to it.

Every run also writes `forecasts/run_summary.json`: the function's name, the Keras version and your network's layers.
The OPIM 5509 leaderboard reads it and only scores forecasts made by `forecast-24h-dl` with a Keras network.

## Optional: your own public dashboard (no points)
[`dashboard/`](dashboard/) is a [Streamlit](https://streamlit.io) app that reads your bucket and shows your next 24 hours,
every model you shipped, your past forecasts against the real load, and your score. One workflow puts it on Google Cloud
Run with no keys. See [dashboard/README.md](dashboard/README.md).

## Data credits
Weather: Iowa State Mesonet (mesonet.agron.iastate.edu), the National Weather Service and NOAA's HRRR model. Load and
forecasts: ISO New England (iso-ne.com, ISO Express web services). Each student uses their own ISO Express account.
