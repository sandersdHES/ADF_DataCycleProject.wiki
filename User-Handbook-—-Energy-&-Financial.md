# User Handbook — Energy & Financial Overview

[[Home]] > User Handbook — Energy & Financial Overview

End-user guide for the **Energy & Financial Overview** Power BI dashboard.  
File: `dashboards/Dashboard - Energy & Financial.pbix`  
Target audience: Data analysts, building managers.

> Canonical source: [`docs/USER_HANDBOOK_ENERGY_FINANCIAL.md`](https://github.com/sandersdHES/ADF_DataCycleProject/blob/main/docs/USER_HANDBOOK_ENERGY_FINANCIAL.md). The repo version has the same content with locally hosted screenshots.

![Energy & Financial Overview — full dashboard](https://raw.githubusercontent.com/sandersdHES/ADF_DataCycleProject/main/docs/assets/energy-financial/dashboard-overview.png)

---

## 1. Data Controls & Navigation

Two controls at the top of the page drive every visual simultaneously.

### Date Range Selector

Click the start and end date fields to restrict the observation window. All charts and KPI cards update automatically.

- **Data source:** `FullDate` from `vw_daily_energy_balance`
- **Tip:** Narrow to a single month for short-term analysis; open to a full year for strategic reporting.

### Granularity Selector

Three tile buttons — **Daily**, **Monthly**, **Weekly** — control the time resolution of the bar chart. Only one can be active at a time.

| Button | Best used for |
|---|---|
| **Daily** | Spotting anomalies or events on a specific day |
| **Weekly** | Comparing workload patterns by calendar week |
| **Monthly** | Strategic and financial reporting |

---

## 2. KPI Summary Cards

Five colour-bordered cards give an instant snapshot of the selected period. All use DAX measures from `_Measures → Home KPI`.

![KPI summary cards](https://raw.githubusercontent.com/sandersdHES/ADF_DataCycleProject/main/docs/assets/energy-financial/kpi-cards.png)

| Card | Border | What it shows | Measure | Source |
|---|---|---|---|---|
| **Total Production** | 🟢 Green | Total solar energy generated (kWh) | `Total Production kWh` | `fact_solar_production → DeltaEnergy_Kwh` |
| **Total Consumption** | 🔵 Blue | Total building energy consumed (kWh) | `Total Consumption kWh` | `fact_energy_consumption → DeltaEnergy_Kwh` |
| **Net Energy Balance** | 🔴 Red | Production minus Consumption (kWh) — negative = grid purchase | `Net Energy Balance kWh` | derived |
| **Cost Avoided** | 🟩 Dark green | CHF saved by using solar instead of grid (at 0.25 CHF/kWh) | `Cost Avoided CHF` | `ref_electricity_tariff → PricePerKwh_CHF` |
| **Net Financial Impact** | 🟠 Orange | Overall CHF result (savings minus grid costs) — negative = net cost | `Net Financial Impact CHF` | derived |

> If **Total Consumption** is significantly higher than **Total Production**, the building is drawing most of its energy from the grid.

---

## 3. Daily Production vs Consumption (Bar Chart)

Compares solar production (green) against building consumption (blue) over time. X-axis = year + calendar week; Y-axis = kWh.

![Production vs Consumption bar chart](https://raw.githubusercontent.com/sandersdHES/ADF_DataCycleProject/main/docs/assets/energy-financial/production-vs-consumption.png)

**Data sources:**

| Axis | Field | Table |
|---|---|---|
| Y — green | `TotalProduction_Kwh` | `vw_daily_energy_balance` |
| Y — blue | `TotalConsumption_Kwh` | `vw_daily_energy_balance` |
| X | `Year` + `WeekOfYear` | `dim_date` (joined via `FullDate`) |

**How to read it:**

| Situation | Meaning |
|---|---|
| Green > Blue | Building was self-sufficient; may have exported energy |
| Blue > Green | Building purchased additional energy from the grid |
| Sharp green drop | Possible inverter fault or adverse weather — check [[User Handbook — Solar Dashboard]] |
| Blue spike | Increased occupancy or equipment running outside normal hours |
| Persistent gap | Structural grid dependency — worth noting in reports |

---

## 4. CHF Financial Breakdown (Donut Chart)

Splits the financial picture into three segments showing where money was saved and where it was spent.

![CHF Financial Breakdown donut chart](https://raw.githubusercontent.com/sandersdHES/ADF_DataCycleProject/main/docs/assets/energy-financial/chf-financial-breakdown.png)

| Colour | Segment | Measure | Source folder |
|---|---|---|---|
| 🟢 Green | **Savings** — CHF value of solar energy used directly instead of grid | `Cost Saved on Production CHF` | `_Measures → Energy & Financial` |
| 🔴 Red | **Grid cost** — CHF spent purchasing energy from the grid | `Grid Purchase Cost CHF` | `_Measures → Energy & Financial` |

> **Tooltip:** Hovering over either segment also shows `Tariff CHF per kWh` (from `_Measures → Shared / Global`) — the electricity rate used in both calculations.

In an ideal scenario the green segment dominates. If red dominates, the building is purchasing more energy than it is saving — which reflects the current data and accurate consumption readings.

---

## 5. Energy Pattern by Time of Day (Area Chart)

The area chart shows how both energy consumption and solar production are distributed across the hours of the day. **This chart is not affected by the Date Range filter** — it aggregates across all available data.

![Consumption by Time of Day area chart](https://raw.githubusercontent.com/sandersdHES/ADF_DataCycleProject/main/docs/assets/energy-financial/consumption-by-hour.png)

| Series | Field | Source |
|---|---|---|
| Consumption | `DeltaEnergy_Kwh` | `fact_energy_consumption` |
| Production | `DeltaEnergy_Kwh` | `fact_solar_production` |
| X-axis | `Hour` | `dim_time` |

| Pattern | Meaning |
|---|---|
| Rise from ~5h–6h | Building becomes active in the morning |
| Peak around 9–10h | Busiest hours of operation |
| Gradual decrease afternoon | Reduced activity through the day |
| Near-zero from 0h–5h | Building mostly inactive at night |
| Production peak mid-day | Solar generation peaks when irradiance is highest (typically 10h–14h) |

> **Operational insight:** If the consumption peak shifts to an unusual hour or a secondary spike appears mid-day, this may indicate equipment running outside normal schedules or an automated system activating unexpectedly. Cross-reference with the bar chart and the Date Range filter to identify the specific day.

---

## 6. ML Prediction Comparison

Two additional card visuals at the bottom right compare the ML model's forecasts against actual measured values for the selected period.

| Card | Measure | What it shows |
|---|---|---|
| **Actual Consumption kWh** | `Actual Consumption kWh` | Total consumption recorded by the meter |
| **Predicted Consumption kWh** | `Predicted Consumption kWh` | KNIME GBT model's forecasted consumption |
| **Actual Production kWh** | `Actual Production kWh` | Total solar production recorded by inverters |
| **Predicted Production kWh** | `Predicted Production kWh` | KNIME GBT model's forecasted production |

> **Note:** These cards draw from the `fact_energy_prediction` table, which is populated by the ML pipeline. If no prediction run exists for the selected date range, the cards will be blank.

---

## Connecting Power BI with your own login

Each user has a personal SQL login (e.g. `teacher.jdupont`, `director.alopez`). What you see is automatically filtered by your role and division.

1. Open `dashboards/Dashboard - Energy & Financial.pbix` in Power BI Desktop.
2. Go to **Home → Transform data → Data source settings**.
3. Select `sqlserver-bellevue-grp3.database.windows.net / DevDB` → **Edit Permissions → Edit…**
4. Switch the credential type to **Database** and enter your personal login + password.
5. Click **OK**, close, and **Refresh** the report.

> If visuals show "permission denied" or unexpectedly empty data, confirm with your administrator that your login is mapped to the correct division in `ref_user_division_access`.

See [[Security and User Management]] for the full role catalog and provisioning guide.

---

*For the underlying data pipeline, see [[Databricks Notebooks]]. For the Gold schema powering these measures, see [[Data Warehouse Schema]]. For tariff configuration, see [[Secrets and Configuration]].*
