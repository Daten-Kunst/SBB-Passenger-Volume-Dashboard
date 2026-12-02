# 🚆 Swiss Railway Passenger Traffic Dashboards (SBB CFF FFS)

Power BI project analyzing passenger demand and daily passenger train operations across Switzerland using official open data from SBB CFF FFS, the Federal Office of Transport (FOT/BAV), and the Federal Statistical Office (FSO).

The report has two pages:
- **Annual Passenger Volume (2015–2025):** 10-year working-day passenger trends across SBB stations.
- **Monthly Passenger Trains (2024–2025):** Daily passenger train volume by Swiss municipality and comparison with Canton Bern hotel arrivals.
---

## 🚆 Annual Passenger Volume Dashboard (2015–2025)

Tracks average working-day passenger traffic across SBB stations over a 10-year period (2015–2025).

![Annual Passenger Volume Dashboard](./GIF%20-%20Annual%20Passenger%20Volume%20SBB.gif)

### What This Dashboard Shows
- **2025 Overview:** 2,616.8K average daily passengers across SBB stations (+6.76% vs. 2024's 2,451K).
- **Geographic Distribution:** National map of SBB stations scaled by average daily volume.
- **Top 5 Hubs (2015–2025 avg/day):** Zürich HB (399.7K), Bern (295.4K), Genève (158.1K), Luzern (145.7K), and Lausanne (131.0K).
- **10-Year Trends:** Selected station trend (defaults to Bern when no station is selected) and Top 5 hub comparison showing the 2020 drop and post-COVID recovery.

### 📂 Data Source
🔗 [SBB Open Data Portal — `anzahl-sbb-bahnhofbenutzer`](https://data.sbb.ch/explore/assets/anzahl-sbb-bahnhofbenutzer/view/)

| Field | Details |
| :--- | :--- |
| Dataset | `anzahl-sbb-bahnhofbenutzer` |
| Metric | Average passengers per working day (`DP/jour ouvré`) |
| Publisher | SBB CFF FFS (OGD Switzerland) |
| Frequency | Annual (filtered to 2015–2025) |

### ℹ️ Data Preparation & Notes
- **Filtering `Unité`:** Filtered to `DP/jour ouvré` (working-day average) in Power Query to avoid double-counting with `DP/jour` and keep full coverage across all major hubs.
- **Scope & Types:** Filtered to `Year >= 2015`, cleaned station names (`Text.Trim`, `Text.Clean`), set `Users` and `Year` to Whole Numbers, and aggregated multi-year visuals (map and Top 5 chart) by Average.

### 🧠 DAX Highlights

| Measure | Purpose |
| :--- | :--- |
| `SBB Users 2025` & `SBB Users 2024` | Isolate 2025 and 2024 daily averages to drive the KPI card's YoY comparison (`+6.76%`). |
| `Bern Annual Usage` | Defaults the bottom-left trend chart to Bern when no station is selected in the slicer. |

### 🎨 Design & Colors
Built around SBB's red/white/grey palette, with the Top 5 stations colored after their cantonal flags (Zürich = blue, Bern = red, Vaud = green).

<br>

<p align="center">━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━</p>

## 📆 Monthly Passenger Trains Dashboard (2024–2025)

<img width="2124" height="1274" alt="GIF - Monthly Passenger TrainsSBB" src="https://github.com/user-attachments/assets/e78d9d31-b055-4ba7-913d-5a4c492e78f4" />

Tracks daily passenger train operations by Swiss municipality across a 12-month window (July 2024 – June 2025), paired with Canton Bern hotel arrivals to compare rail supply against seasonal tourism demand.

![Monthly Passenger Trains Dashboard](./monthly-demo.gif)

### What This Dashboard Shows
- **Municipality Breakdown (2024 vs. 2025):** Average daily passenger trains, prior-year comparison, and YoY % change across the top municipalities.
- **Top 5 Municipalities:** Side-by-side comparison of Switzerland's busiest passenger rail hubs (**Zürich**, **Bern**, **Winterthur**, **Luzern**, and **Genève**).
- **Selected Municipality Trend:** Month-by-month passenger train volume (defaults to **Bern** when no municipality is selected).
- **🏨 Bern Rail Supply vs. Tourism Demand:** Compares Bern's daily passenger train frequency against monthly Canton Bern hotel arrivals.

### 📂 Data Sources (and Why Each Was Used)

**1. SBB Monthly Train Counts (`zugzahlen_pro_monat`)**
🔗 https://data.sbb.ch/explore/dataset/zugzahlen_pro_monat/information/?sort=reihung
- **Why it's used:** SBB only publishes passenger headcounts annually, so this dataset provides the monthly rail view by tracking average daily **trains** per track segment (`Abschnitt`). 

| Field | Description |
| :--- | :--- |
| `DTV_P_Bezugsmonat` | Average daily passenger trains (reference month) |
| `DTV_P_Vorjahresmonat` | Average daily passenger trains (same month previous year) |

**2. BAV Stop Registry (`Haltestellen / Betriebspunkt.csv`)**
🔗 https://www.bav.admin.ch/de/haltestellen-des-oeffentlichen-verkehrs-geoiv-id-982
- **Why it's used:** The raw SBB monthly file only logs technical track segments (`Abschnitt`) and contains no city or municipality column. Merging with the official BAV registry maps segment endpoints (`bis`) to Swiss municipalities (`Gemeinde`).

| Field | Description |
| :--- | :--- |
| `BPUIC` / Stop code | Official Swiss public transport stop identifier |
| `Gemeinde` | Official Swiss municipality associated with the stop |

**3. FSO Hotel Tourism Data — Canton Bern (`px-x-1003020000_102`)**
🔗 https://www.pxweb.bfs.admin.ch/pxweb/en/px-x-1003020000_102/px-x-1003020000_102/px-x-1003020000_102.px/
- **Why it's used:** Adds external seasonal demand context to test whether SBB adjusts daily passenger train frequency in Bern during peak tourist months.

| Field | Description |
| :--- | :--- |
| `Arrivals` | Daily average hotel arrivals across Canton Bern (monthly) |

### ℹ️ Data Preparation (Power Query)
- Split `Abschnitt` into `Abschnitt_von` and `Abschnitt_bis`, using `Abschnitt_bis` as the destination endpoint.
- Merged with the BAV stop registry (`Betriebspunkt.csv`) to attach official Swiss municipality names (`Gemeinde`).
- Built a shared monthly `Date` field to align SBB train traffic with FSO hotel arrivals.

### 🧠 DAX Highlights

| Measure | Purpose |
| :--- | :--- |
| `Avg Daily Passenger Trains` & `(LY)` | Uses `AVERAGEX` over monthly dates to sum track segments per municipality first, then average across months, avoiding multi-month inflation. |
| `Passenger Trains YoY %` | Computes year-over-year percentage change by municipality. |
| `Selected Municipality Passenger Trains` | Defaults the top-right trend chart to Bern when no municipality is selected in the slicer. |
| `Bern Passenger Trains (Avg/Day)` | Keeps the bottom-right Bern tourism comparison locked to Bern even when another municipality is selected. |

### 🎨 Design & Colors
Follows SBB's red/white/grey palette (`#D52B1E` for Bern and key series, neutral greys for comparisons and structure).

### 🧠 Key Insights
- **Major passenger hubs:** Zürich (~14K/day), Bern (~7.0K/day), and Winterthur (~6.1K/day) lead daily passenger train volume, with Luzern and Genève rounding out the Top 5 once freight traffic is excluded.
- **Stable rail supply vs. seasonal tourism:** While Canton Bern hotel arrivals swing sharply between summer peaks (>11K/day) and November lows (~5K/day), Bern's daily passenger train frequency stays nearly constant (~6.9K–7.2K/day), reflecting SBB's clock-face timetable (*Taktfahrplan*), which absorbs seasonal demand through train capacity rather than schedule cuts.
