# Data Warehouse Schema

[[Home]] > Data Warehouse Schema

The Gold layer lives in **Azure SQL serverless Gen5** (`sqlserver-bellevue-grp3.database.windows.net` / database `DevDB`). The authoritative DDL is [`sql/deploy_schema.sql`](https://github.com/sandersdHES/ADF_DataCycleProject/blob/main/sql/deploy_schema.sql) — idempotent, safe to re-run at any time.

---

## Key design conventions

- **Integer surrogate keys for date and time.** `DateKey = yyyyMMdd` (INT); `TimeKey = hour × 60 + minute` (SMALLINT). Makes fact/dim joins cheap and partition-friendly.
- **Computed columns are SQL-persisted**, not computed in Spark. Notebooks omit them from INSERT column lists and let the engine calculate them on write.
- **No lineage columns.** Fact tables are append-only with no `LoadBatchId` or `IngestedAt`. Watermark re-runs are safe but audit trails rely only on DB timestamps.

---

## Schema map

```
dim_date ─────────────────┐
dim_time ─────────────────┤
dim_inverter ─────────────┼── fact_solar_inverter
dim_inverter_status ──────┘

dim_date ─────────────────┐
dim_time ──────────────── fact_solar_production
                          fact_energy_consumption
                          fact_environment

dim_weather_site ─────────┐
dim_measurement_type ─────┼── fact_weather_forecast
dim_date ─────────────────┘

dim_room ─────────────────┐
dim_division ─────────────┼── fact_room_booking
dim_date ─────────────────┘

dim_prediction_model ─────┐
dim_date ─────────────────┼── fact_energy_prediction
dim_time ─────────────────┘

ref_electricity_tariff     (SCD2 reference table)
```

---

## Dimension tables

### `dim_date`
Minimal shell — `DateKey INT (PK)`, `FullDate DATE`, `Year`, `Month`, `MonthName`, `Day`, `DayOfWeek`, `IsWeekend`. Populated separately (not by these notebooks).

### `dim_time`
`TimeKey SMALLINT (PK)`, `Hour`, `Minute`, `TimeOfDay`. Populated separately.

### `dim_inverter`
`InverterKey INT IDENTITY (PK)` | `InverterID INT UNIQUE` | `InverterName` | `RatedPower_kWp` | `StringCount` | `RoofSection` | `InstallDate` | `IsActive`

Auto-populated from Solar Silver on each run. New inverters are inserted automatically.

### `dim_inverter_status`
`StatusKey TINYINT IDENTITY (PK)` | `StatusCode INT UNIQUE` | `StatusLabel` | `StatusCategory` | `IsFailure` | `RequiresMaintenance`

Seeded with sentinel `StatusCode = 99 (Unknown)` — used as fallback in `fact_solar_inverter` when a status code has no lookup match.

### `dim_weather_site`
`SiteKey INT IDENTITY (PK)` | `SiteName NVARCHAR(255) UNIQUE`

Guaranteed to contain `"Sierre"` (synthetic) on every run.

### `dim_measurement_type`
`MeasurementKey INT IDENTITY (PK)` | `MeasurementCode` | `MeasurementName` | `Unit`

### `dim_division` / `dim_room`
Both auto-populated from Bookings Silver. New divisions and rooms are inserted on detection.

### `dim_prediction_model`
`ModelKey INT IDENTITY (PK)` | `ModelCode NVARCHAR(50) UNIQUE` | `ModelName` | `ModelVersion` | `FeatureList` | `Notes`

Populated from `config/ml_models_config.json`. Metadata (features, notes) is updated when KNIME reports changes.

### `ref_electricity_tariff` (SCD2)
`TariffKey INT IDENTITY (PK)` | `TariffCode` | `TariffValue_CHF_per_kWh` | `EffectiveFrom DATE` | `EffectiveTo DATE` | `IsCurrent BIT`

On tariff change: old row `EffectiveTo = today-1` + `IsCurrent = 0`; new row inserted with `EffectiveFrom = today` + `IsCurrent = 1`.

> ⚠️ The current tariff of **0.15 CHF/kWh** is also hard-coded in SQL computed columns and `config/electricity_tariff_config.json`. All three sources must be updated together. See [[Known Limitations and Roadmap]].

---

## Fact tables

### `fact_solar_inverter`
Grain: `(DateKey, TimeKey, InverterKey)`
Columns: `DateKey`, `TimeKey`, `InverterKey`, `StatusKey`, `Pac_W`, `DaySumEnergy_Wh`, `ETotal_kWh`, `Temperature_C`

### `fact_solar_production`
Grain: `(DateKey, TimeKey)`
Columns: `DateKey`, `TimeKey`, `TotalPac_W`, `DeltaEnergy_Kwh`, **`RetailValue_CHF` (computed: `DeltaEnergy_Kwh × 0.15 PERSISTED`)**

### `fact_energy_consumption`
Grain: `(DateKey, TimeKey)`
Columns: `DateKey`, `TimeKey`, `ConsumptionCounter`, `DeltaEnergy_Kwh`, **`CostCHF` (computed: `DeltaEnergy_Kwh × 0.15 PERSISTED`)**

### `fact_environment`
Grain: `(DateKey, TimeKey)`
Columns: `DateKey`, `TimeKey`, `Temperature_C`, `Humidity_Pct`

Built via FULL OUTER JOIN of temperature and humidity Silver tables — one row is kept even if only one sensor reported.

### `fact_weather_forecast`
Grain: `(DateKey, TimeKey, SiteKey, MeasurementKey, PredictionHorizon)`
Columns: `DateKey`, `TimeKey`, `SiteKey`, `MeasurementKey`, `PredictionHorizon`, `ForecastValue`, `ForecastUnit`

### `fact_room_booking`
Grain: Surrogate `BookingKey IDENTITY (PK)`; natural uniqueness on `(DateKey, StartTimeKey, RoomKey, ReservationNo)`
Columns: `BookingKey`, `DateKey`, `StartTimeKey`, `EndTimeKey`, `RoomKey`, `DivisionKey`, `ProfessorMasked`, `UserMasked`, `Subject`, `RecurrenceStart`, `RecurrenceEnd`, **`IsRecurring` (computed: `CASE WHEN RecurrenceStart IS NOT NULL THEN 1 ELSE 0 END PERSISTED`)**

### `fact_energy_prediction`
Grain: `(DateKey, TimeKey, ModelKey, PredictionRunDateKey)`
Columns: `PredictionKey IDENTITY (PK)`, `DateKey`, `TimeKey`, `ModelKey`, `PredictionRunDateKey`, `PredictedValue`, `ActualValue` (backfilled by stored proc)

---

## Analytical views

Three views expose pre-joined analytics for Power BI / SAC:

| View | Purpose |
|---|---|
| `vw_inverter_status_breakdown` | Daily inverter status distribution — `PctOfDayReadings` per status category |
| `vw_inverter_performance` | Actual AC power vs. rated capacity per inverter per day |
| `vw_prediction_accuracy` | MAPE of predicted vs. actual energy per model — populated as `sp_backfill_prediction_actuals` runs daily |

---

## Stored procedure

`dbo.sp_backfill_prediction_actuals @TargetDate DATE`

Called by `ml_load_predictions.py` once per distinct `DateKey` in the prediction batch. Joins `fact_solar_production` and `fact_energy_consumption` actuals back onto `fact_energy_prediction` rows, enabling `vw_prediction_accuracy` to report MAPE for past predictions.

---

*For how data flows into this schema, see [[Databricks Notebooks]]. For the ML prediction table specifically, see [[ML Lifecycle]].*
