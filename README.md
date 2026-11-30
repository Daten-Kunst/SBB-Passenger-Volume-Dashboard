# 🚆 Swiss Railway Passenger Volume Dashboards (SBB CFF FFS)

Power BI project analyzing station traffic across Switzerland using official open data from SBB CFF FFS, the Federal Office of Transport (BAV), and the Federal Statistical Office (FSO).

The report has two pages:
- **Annual Passenger Volume (2015–2025):** 10-year traffic trends across SBB stations.
- **Monthly Passenger Volume (2024–2025):** Monthly seasonality by municipality and Bern tourism comparison.

---

## 🚆 Annual Passenger Volume Dashboard (2015–2025)

Tracks average working-day passenger traffic across SBB stations over a 10-year period (2015–2025).

![Annual Passenger Volume Dashboard](./GIF%20-%20Annual%20Passenger%20Volume%20SBB.gif)

### What This Dashboard Shows
- **2025 Overview:** 2,616.8K average daily passengers across SBB stations (+6.76% vs. 2024's 2,451K).
- **Geographic Distribution:** National map of SBB stations scaled by average daily volume.
- **Top 5 Hubs (2015–2025 avg/day):** Zürich HB (399.7K), Bern (295.4K), Genève (158.1K), Luzern (145.7K), and Lausanne (131.0K).
- **10-Year Trends:** Selected station trend (defaults to Bern when no station is selected) alongside a Top 5 hub comparison showing the 2020 drop and post-COVID recovery.

### 📂 Data Source
🔗 [SBB Open Data Portal — `anzahl-sbb-bahnhofbenutzer`](https://data.sbb.ch/explore/dataset/anzahl-sbb-bahnhofbenutzer/information/?dataChart)

| Field | Details |
| :--- | :--- |
| Dataset | `anzahl-sbb-bahnhofbenutzer` |
| Metric | Average passengers per working day (`DP/jour ouvré`) |
| Publisher | SBB CFF FFS (OGD Switzerland) |
| Frequency | Annual (filtered to 2015–2025) |

### Data Preparation & Notes
- **Filtering `Unité`:** The raw SBB export mixes working-day averages (`DP/jour ouvré`) and all-day averages (`DP/jour`). Filtered to `DP/jour ouvré` in Power Query to avoid double-counting and keep full coverage for all major stations, including Bern.
- **Scope & Types:** Filtered to `Year >= 2015`, cleaned station names (`Text.Trim`, `Text.Clean`), set `Users` and `Year` to Whole Numbers, and aggregated multi-year visuals (map and Top 5 chart) by Average instead of Sum.

### 🎨 Design & Colors
Built around SBB's red/white/grey palette, with the Top 5 stations colored after their cantonal flags (Zürich = blue, Bern = red, Vaud = green).

### DAX Highlights

| Feature | Purpose |
| :--- | :--- |
| Default station logic (`Bern Annual Usage`) | Defaults the bottom-left trend chart to Bern when no station is selected in the slicer. |
| YoY comparison (`SBB Users 2025` / `SBB Users 2024`) | Powers the 2025 vs. 2024 KPI card comparison. |

---

## 📆 Monthly Passenger Volume Dashboard (2024–2025)

![Monthly Passenger Volume Dashboard](./monthly-demo.gif)

Looks at monthly traffic fluctuations across Swiss municipalities for 2024–2025, with a focus on Bern to compare rail activity against hotel arrivals.

### What This Dashboard Shows
- **Municipality Breakdown (2024 vs. 2025):** Planned vs. actual daily usage and prior-year comparison by municipality.
- **Top 5 Municipalities:** Side-by-side comparison of Switzerland's busiest SBB nodes.
- **Bern – Monthly Usage:** Month-by-month evolution showing seasonal peaks and dips.
- **🏨 Tourism Correlation (Bern):** Monthly rail activity plotted against FSO hotel arrivals.

### 📂 Data Sources

**1. SBB Monthly Passenger Usage**
🔗 https://data.sbb.ch/explore/dataset/zugzahlen_pro_monat/information/?sort=reihung

| Field | Description |
| :--- | :--- |
| `DTV_Bezugsmonat` | Actual average daily usage (reference month) |
| `DTV_P_Bezugsmonat` | Planned average daily usage (reference month) |
| `DTV_Vorjahresmonat` | Same month in the previous year |

**2. BAV Station List (Bahnhofliste)**
🔗 https://www.bav.admin.ch/de/haltestellen-des-oeffentlichen-verkehrs-geoiv-id-982

| Field | Description |
| :--- | :--- |
| `BPUIC` | Unique SBB station code |
| `Station_Name` | Official station name |
| `Gemeinde` | Municipality associated with the station |

*Used to map SBB line segments (`Abschnitt`) to official station names and municipalities.*

**3. FSO Tourism Data (Bern)**
🔗 https://www.pxweb.bfs.admin.ch/pxweb/en/px-x-1003020000_102/px-x-1003020000_102/px-x-1003020000_102.px/

| Field | Description |
| :--- | :--- |
| `Arrivals` | Monthly hotel arrivals |
| `Overnight stays` | Monthly overnight stays |

### ℹ️ Data Preparation (Power Query)
- Split the `Abschnitt` field into `von` and `bis`, using `bis` as the destination station.
- Merged with the BAV stop registry (`Betriebspunkt.csv`) on station code to attach municipality names.
- Built a shared monthly `Date` field to link rail traffic and Bern tourism data.
- Filtered to 2024–2025 and removed unused technical columns.

### 🎨 Design & Colors
Follows the SBB transport palette: SBB Red (`#D52B1E`) for emphasis and Bern visuals, white for background clarity, and grey/black for labels and structure.

### 🧠 Key Insights
- Zürich remains the busiest municipality across both years.
- Bern shows clear monthly seasonality in rail usage.
- Hotel arrivals partially track Bern's monthly rail activity.
