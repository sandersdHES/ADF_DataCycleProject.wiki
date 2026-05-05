# User Handbook — Room Occupancy Dashboard

> **[← Home](Home)** · User guide for the Room Occupancy & Utilization Power BI dashboard.  
> See also: [Solar Inverter Dashboard](User-Handbook-Solar-Dashboard) · [SAC Dashboard](User-Handbook-SAC-Dashboard) · [Security & User Management](Security-and-User-Management) · [Data Privacy & GDPR](Data-Privacy-GDPR)

This guide explains every visual panel in the **Room Occupancy & Utilization** dashboard, what each number means, and how to interact with the report.

![Room Occupancy & Utilization — full dashboard overview](images/room-occupancy/dashboard-overview.png)

> **Data scope:** All figures cover the **Spring 2023 academic semester** (February – May 2023) only. Bookings outside this period are intentionally excluded to keep statistics consistent with the project's academic scope.

---

## 1. Top Filters

![Top Filters panel](images/room-occupancy/filters-panel.png)

Three drop-down menus at the top of the page let you narrow the entire dashboard to a specific slice of the data.

| Filter | What it does |
|---|---|
| **WeekOfYear** | Restrict the view to a single week of the academic calendar (e.g., week 15). |
| **SchoolName** | Show only rooms belonging to a specific school — the rest of the dashboard instantly updates. |
| **DayName** | Focus on a specific day of the week (e.g., see only what happens on Fridays). |

> **Tip — The Eraser:** Hover over the top-right corner of any filter to reveal a small eraser icon. Click it to clear your selection and return to the full dataset.

---

## 2. The Big Numbers (KPI Cards)

![KPI summary cards](images/room-occupancy/kpi-cards.png)

Three large cards give you the headline figures before diving into any chart.

| Card | What it shows |
|---|---|
| **Occupation Rate Pct** | Average proportion of the 10-hour operating window (08:00–18:00) that rooms were booked, measured only over room-days that had at least one reservation. |
| **Peak Day Occupation** | Which day of the week had the highest average demand (e.g., Monday). |
| **Total Bookings** | Total number of room reservations in the selected period. |

**How occupation rate is calculated:**  
`OccupationPct = TotalBookedMinutes / 600 × 100`  
The denominator is **600 minutes** (the 08:00–18:00 teaching window). A value of 100 % means the room was booked for every available minute of that day. The KPI card averages this rate only across room-days that had at least one booking, so it reflects genuine usage intensity.

---

## 3. Room Occupancy by Hour (Heatmap)

![Room Occupancy by Hour heatmap](images/room-occupancy/room-occupancy-by-hour.png)

A colour-coded matrix that shows which rooms are busy at which hours.

| Element | Meaning |
|---|---|
| **Rows** | Every room in the building (`RoomCode`). |
| **Columns (0 – 23)** | Hour of the day, from midnight (0) to 11 PM (23). |
| **Cell colour** | Darker red = higher share of that hour booked. Calculated as booked minutes within the hour ÷ 60 × 100. |

> **How to use it:** Look for white or very light cells to find free slots. A solid dark-red column means that room is heavily booked throughout the day — consider it a "bottleneck" room.

**Technical note:** This visual is powered by `vw_building_occupation_hourly`, which computes the precise minute-level overlap between each booking's `[StartTimeKey, EndTimeKey)` interval and each one-hour bucket. All other visuals on the page use the daily-grain `vw_building_occupation` view.

---

## 4. Occupancy by Day of the Week

![Occupancy by Day of the Week bar chart](images/room-occupancy/occupancy-by-day.png)

A bar chart showing the average occupation rate for each day of the working week.

- **Reading the bars:** The taller the bar, the busier the building on that day. Labels on top show the exact percentage.
- **Typical pattern:** Mondays and Tuesdays tend to be the busiest; Fridays are usually the quietest.
- **Interactive tip:** Click any bar to filter the entire dashboard — heatmap, time series, KPI cards — to that day. Click again to deselect.

---

## 5. Occupancy Over Time by Division

![Occupancy Over Time by Division line chart](images/room-occupancy/occupancy-over-time.png)

A line chart covering the full Spring 2023 semester, broken out by school division.

- **Coloured lines:** Each colour is a division (e.g., HEG, HETS). Compare which school drives the most room traffic on a given week.
- **Spikes:** Sharp rises indicate particularly busy periods — exam weeks, project deadlines, or special events. Occupation Rate is capped at 100 %, so a line touching the ceiling means every available minute was booked.
- **Dashed trendline:** Shows the overall direction of usage across the semester.
- **Unassigned series:** A small number of bookings in the source system had no division recorded. These appear as "Unassigned" and can be filtered out using the **SchoolName** slicer if needed.
- **Hover tip:** Hover over any point to see the exact date, division, and percentage.

---

## 6. Occupancy by Week of the Year

![Occupancy by Week of Year area chart](images/room-occupancy/occupancy-by-week.png)

An area chart that groups data by week number, giving a seasonality overview of the semester.

- **Peaks:** High weeks (e.g., weeks 7–8) typically correspond to midterm periods or major project deadlines.
- **Valleys:** Quiet weeks reflect school holidays or reduced teaching activity.
- **Legend (`IsAcademicDay = True`):** The dataset is already filtered to academic days only within Spring 2023, so only `True` entries are normally present.
- **Trendline:** The dashed line summarises whether usage grew or declined as the semester progressed.

---

## 7. Top Rooms by Occupancy (Leaderboard)

![Top Rooms by Occupancy leaderboard](images/room-occupancy/top-rooms-by-occupancy.png)

A horizontal bar chart ranking all rooms from most to least occupied.

- **Reading the ranking:** The room with the longest bar (e.g., `VS-BEL.N101`) is the most in-demand over your selected filters.
- **Bottleneck identification:** Rooms that consistently top the chart may be favoured due to size, equipment, or location — candidates for capacity review.
- **Interactive tip:** Click any bar to filter the entire dashboard to that single room. Click again to reset.

---

## Quick Reference — Interactions

| Visual | Action |
|---|---|
| **Day bar chart** | Click a bar → filters full dashboard to that day |
| **Top Rooms leaderboard** | Click a bar → filters full dashboard to that room |
| **Time series** | Hover → tooltip with exact date, division & % |
| **Any filter slicer** | Hover top-right → eraser icon → clears the filter |

---

## Data & Calculation Notes

| Topic | Detail |
|---|---|
| **Semester scope** | Spring 2023 only — February to 31 May 2023 |
| **Academic days** | Weekends and holidays excluded via `IsAcademicDay = 1` in `dim_date` |
| **Operating window** | 08:00–18:00 (600 minutes) — denominator for daily OccupationPct |
| **Hourly OccupationPct** | Booked minutes within the hour ÷ 60 × 100 |
| **Sentinel rows excluded** | Source bookings with `StartTimeKey = 0` and `DurationMinutes ≥ 1439` (no time recorded) are filtered out |
| **Unassigned division** | Bookings with no division in the source system appear as "Unassigned" |
| **Data access** | Directors and Teachers see their own division's bookings via Row-Level Security; see [Security & User Management](Security-and-User-Management) |

---

## Connecting Power BI with Your Login

1. Open `dashboards/PowerBy_RoomOccupacy.pbit` in Power BI Desktop.
2. Go to **Home → Transform data → Data source settings**.
3. Select the Azure SQL connection and click **Edit permissions**.
4. Set **Authentication** to `Database` and enter your SQL username and password.
5. Click **Refresh** — Row-Level Security on the server automatically filters results to your division.

> If you do not have a SQL login yet, ask a project admin to run `sql/provision_user.sql` with your name, role, and division. See [Security & User Management](Security-and-User-Management) for details.

---

*Source file: [`docs/USER_HANDBOOK_ROOM_OCCUPANCY.md`](../blob/main/docs/USER_HANDBOOK_ROOM_OCCUPANCY.md)*