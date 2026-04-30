# ML Lifecycle

[[Home]] > ML Lifecycle

The pipeline produces daily energy consumption and solar production forecasts via two **Gradient Boosted Tree (GBT) regressors** deployed on a KNIME Server. The full cycle spans both daily trigger windows.

---

## Overview

```
07:15  PL_Ingest_Bronze
         └── ml_export_to_knime.py
               writes ──▶ mldata/knime_input/
                           ├── solar_production_features.csv
                           └── consumption_features.csv

09:30  PL_Upload_Pred_Gold
         ├── Run_Knime (KNIME REST)
         │     ├── Data_Preparation   (unconditional)
         │     ├── Model_Selection    (Mondays only)
         │     ├── Solar predictor    ┐ parallel
         │     └── Consumption pred.  ┘
         │           writes ──▶ mldata/knime_output/
         │                       ├── production_predictions.csv
         │                       └── consumption_predictions.csv
         │
         └── ml_load_predictions.py
               reads ──▶ mldata/knime_output/
               writes ──▶ fact_energy_prediction (Gold SQL)
               calls ──▶ sp_backfill_prediction_actuals
```

---

## Models

| Model | Target | Algorithm | Training window |
|---|---|---|---|
| `PV_PROD_V1` | `production_delta_kwh` | GBT regressor (100 trees, lr=0.1, max_depth=5) | 2023-02-20 → 2023-04-19 |
| `CONS_V1` | `consumption_delta_kwh` | GBT regressor (100 trees, lr=0.1, max_depth=5) | 2023-02-20 → 2023-04-19 |

Training is done manually inside **KNIME Analytics Platform** — the models are deployed to the KNIME Server as REST endpoints and are not retrained automatically.

---

## KNIME workflow source files

The `.knwf` workflow files for all four REST deployments are version-controlled in [`knime/`](https://github.com/sandersdHES/ADF_DataCycleProject/tree/main/knime) in the main repository. This makes the KNIME Server fully reproducible from the repo: deploy each workflow via KNIME Analytics Platform and re-register it as a REST endpoint using the deployment IDs below.

| Source file | REST deployment | Purpose |
|---|---|---|
| `knime/Data_Preparation.knwf` | `Data_Preparation` | Loads feature CSVs, prepares data for inference |
| `knime/Model_Selection.knwf` | `Model_Selection` | Re-evaluates which model version is active |
| `knime/REST_Interface_Solar.knwf` | `Solar predictor` | Runs `PV_PROD_V1` GBT inference |
| `knime/REST_Interface_Cons.knwf` | `Consumption predictor` | Runs `CONS_V1` GBT inference |

---

## KNIME REST deployments

| Step | Deployment ID | Source workflow | Cadence | Purpose |
|---|---|---|---|---|
| `Data_Preparation` | `rest:e481f0fd-89ba-409a-aaa2-d8a648956949` | `Data_Preparation.knwf` | Every run | Loads feature CSVs and prepares data for inference |
| `Model_Selection` | `rest:509f9c76-1fd3-444d-80a6-4df7848b1621` | `Model_Selection.knwf` | **Mondays only** | Re-evaluates which model version to use as active |
| `Consumption predictor` | `rest:348633fa-f10f-4a27-99de-11e1707190cb` | `REST_Interface_Cons.knwf` | Every run | Runs `CONS_V1` inference, writes `consumption_predictions.csv` |
| `Solar predictor` | `rest:eb96aa91-239b-4cf2-8c7e-a8a40516d4f3` | `REST_Interface_Solar.knwf` | Every run | Runs `PV_PROD_V1` inference, writes `production_predictions.csv` |

The Consumption and Solar predictors run **in parallel** after `Data_Preparation` completes.

`Model_Selection` is gated by `@pipeline().TriggerTime.DayOfWeek == 1` (Monday) in ADF.

**Authentication:** KNIME user `N8XZA3zjIJVLk-P2XxLKBkLv1_aT-bX302wwgIGOmrY` using `knime` / `knimeappid` / `knimeappsecret` pulled from Key Vault.

---

## Feature sets

### Solar production features (`solar_production_features.csv`)

| Feature | Source |
|---|---|
| Irradiance | `fact_weather_forecast` (Sierre synthetic site) |
| Temperature | `fact_environment` |
| Hour, Minute | Temporal |
| Month | Temporal |
| DayOfWeek, IsWeekend | Temporal |
| QuarterHour (0–3 within hour) | Temporal |

### Consumption features (`consumption_features.csv`)

| Feature | Source |
|---|---|
| Temperature | `fact_environment` |
| Humidity | `fact_environment` |
| Precipitation | `fact_weather_forecast` |
| `room_occupation_pct` | Computed from `fact_room_booking` (see below) |
| `is_academic_day` | Calendar logic |
| Hour, Minute, Month, DayOfWeek, IsWeekend, QuarterHour | Temporal |

**Weather interpolation:** Forecast data arrives at 3-hour granularity. `ml_export_to_knime.py` forward-fills via a window function onto a 15-minute grid to align with production/consumption samples.

**Room occupation:** Each booking is exploded into 15-minute slots. `room_occupation_pct = distinct_rooms_occupied / total_rooms` per slot.

---

## Gold load & accuracy tracking

After KNIME writes prediction CSVs, `ml_load_predictions.py`:

1. **Resolves model keys** from `dim_prediction_model` using `ModelCode` (`PV_PROD_V1`, `CONS_V1`)
2. **Clamps negatives** — `MAX(predicted, 0)` (physical constraint)
3. **Deletes today's run** — `DELETE FROM fact_energy_prediction WHERE PredictionRunDateKey = <today>` (idempotency)
4. **Inserts** the cleaned batch via JDBC
5. **Calls `sp_backfill_prediction_actuals`** once per distinct `DateKey` in the batch — this stored proc joins yesterday's actuals from `fact_solar_production` and `fact_energy_consumption` onto earlier prediction rows, populating `ActualValue`
6. **Updates `ml_models_config.json`** in ADLS if KNIME metadata (features, notes) changed

**MAPE tracking:** `vw_prediction_accuracy` in Gold SQL joins `PredictedValue` vs `ActualValue` across all past `PredictionRunDateKey` values, providing a running MAPE per model.

---

## Configuration

`config/ml_models_config.json` (also in ADLS `config/` container) stores model metadata read by `silver_gold_dimensions.py` to seed `dim_prediction_model`. It is written back by `ml_load_predictions.py` whenever KNIME reports new feature lists or notes.

---

*For the notebook implementation details, see [[Databricks Notebooks]]. For the Gold schema for predictions, see [[Data Warehouse Schema]].*
