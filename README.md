# 🚆 Swiss Train Passenger Volume Dashboards  
This project analyzes **passenger usage across Swiss railway stations** using official open data from **SBB CFF FFS** and the **Swiss Federal Statistical Office (FSO)**.  
It is divided into two complementary dashboards:

- **Annual Passenger Volume Dashboard (2014–2024)** → long-term national trends  
- **Monthly Passenger Volume Dashboard (2024–2025)** → short-term dynamics, seasonality, and tourism correlation  

The objective is to provide a detailed, multi-scale view of how passengers use Switzerland’s rail network, with a clear analytical structure suitable for operational and strategic use.

---

# 🚆Annual Passenger Volume Dashboard (2014–2024)

This section of the project focuses on the **annual evolution of passenger volume across Swiss railway stations** between **2014 and 2024**.  
The goal is to provide a clear overview of how station traffic has changed over the past decade and highlight key insights based on SBB’s official data.

> 🔎 *This annual view stops at 2024 because it is the latest full year available; 2025 is still in progress and cannot yet be analyzed reliably.*

---

## What This Dashboard Shows

### Overview of 2024
- Average daily passengers in 2024  
- Change compared to 2023  

### Geographic Distribution
- National map of all SBB stations 
- Immediate visual sense of high-traffic zones

### Busiest railway hubs
- Top 5 busiest stations in Switzerland  
- Contribution of each station to national traffic  

### Yearly trends
- Evolution of **Bern’s passenger volume** from 2014 to 2024  
- **Top 5 SBB stations** comparison over the decade

---

## 📂 Data Source

The data comes from the official **SBB Open Data Portal**:

🔗 https://data.sbb.ch/explore/dataset/anzahl-sbb-bahnhofbenutzer/information/?dataChart

| Field | Description |
|--------|----------------|
| Dataset | *anzahl-sbb-bahnhofbenutzer* |
| Metric | Average number of passengers per working day |
| Publisher | SBB CFF FFS |
| License | [Open Government Data Switzerland](https://data.sbb.ch/page/licence/) |
| Frequency | Annual |
| Coverage | Most Swiss railway stations |


---

## ℹ️ Data Notes

- Values represent the **average number of passengers per working day** (not annual totals).  
- 2025 is excluded due to incomplete data.

---

# 🎨 About the Design & Colors

The goal was to keep a **clean, minimal, and Swiss-inspired** design.  
To make the visuals more meaningful and aligned with Switzerland, each major station was assigned a color inspired by the **flag of its canton** (e.g., Bern = Red, Vaud = Green, Zürich = Blue).  
This gives the dashboard personality and helps viewers instantly associate stations with their canton identity.

---

## 🧠 DAX Highlights

A few DAX measures were used to enhance interactivity and clarity:

| Feature | Why it was used |
|----------|----------------------|
| Default station logic (Bern) | If no station is selected, the "Bern Station" visual display Bern by default to avoid empty chart |
| YoY comparison (2024 vs 2023) | To quickly see whether passenger traffic improved or declined |
---

# 📆Monthly Passenger Volume Dashboard (2024–2025)

This section analyzes the **monthly evolution of passenger volume across Swiss municipalities**, using SBB’s official **monthly station usage data** for 2024 and 2025.  
It complements the annual dashboard by uncovering **seasonal patterns, operational fluctuations, and municipality-level differences** that yearly data cannot show.

A dedicated focus is placed on **Bern**, one of SBB’s major hubs, due to its consistent tourism data and its central role in Switzerland's rail network.

---

## What This Dashboard Shows

### Monthly average daily train usage by municipality (SBB) 
- Side-by-side comparison of **2024 vs 2025**  
- Comparaison of **planned vs actual** usage of each municipality's stations

### Top 5 municipalities by passenger volume
- Highlights year-to-year changes  
- Clear visibility of Switzerland’s busiest SBB nodes  

### Bern – Monthly usage insight
- Detailed month-by-month passenger evolution  
- Identification of seasonal peaks and dips  

### 🏨 Tourism correlation (Bern)
- Comparison between **Bern’s SBB passenger activity** and **FSO-reported monthly hotel arrivals**  
- Reveals whether tourism intensity correlates with rail traffic 

---

## 📂 Data Sources

### 1. SBB Monthly Passenger Usage  
🔗 https://data.sbb.ch/explore/dataset/zugzahlen_pro_monat/information/?sort=reihung

| Field | Description |
|--------|------------|
| DTV_Bezugsmonat | Actual average number of passengers per day (monthly) |
| DTV_P_Bezugsmonat | Planned average passengers per day |
| DTV_Vorjahresmonat | Previous year's value for the same month |
| Publisher | SBB CFF FFS |
| License | [OGD Switzerland](https://data.sbb.ch/page/licence) |
| Frequency | Monthly |

---

### 2. SBB Station List (Bahnhofliste)  
🔗 https://www.bav.admin.ch/de/haltestellen-des-oeffentlichen-verkehrs-geoiv-id-982

| Field | Description |
|--------|------------|
| BPUIC | Unique SBB station code |
| Station_Name | Official station name |
| Gemeinde | Municipality associated with the station  |

**Why this dataset was essential**  
- The monthly SBB file reports values per *line* (`Abschnitt`), not per station.  
- The BAV registry is the authoritative mapping that allows line endpoints to be translated into identifiable **station areas**, specifically the **municipalities** where these stations are located

---

### 3. FSO Tourism Data (Bern)  
🔗 https://www.pxweb.bfs.admin.ch/pxweb/en/px-x-1003020000_102/px-x-1003020000_102/px-x-1003020000_102.px/

| Field | Description |
|--------|------------|
| Arrivals | Monthly hotel arrivals |
| Overnight stays | Optional metric |
| Publisher | Federal Statistical Office (FSO) |
| Coverage | City of Bern |

> Bern is used because it is a major SBB hub and has stable, complete monthly tourism data.

---

## ℹ️ Data Preparation

Data preparation performed in **Power Query**:

- Loaded SBB monthly usage file (2024–2025).  
- Extracted `Abschnitt` field → split into `von` and `bis`, and used `bis` to capture destination station.  
- Merged on station code with BAV stop registry (`Betriebspunkt.csv`) to attach municipality names.  
- Created a monthly date field for both usage and tourism datasets.  
- Filtered to years 2024-2025 and removed technical fields.

---

# 🎨 About the Design & Colors

The monthly dashboard follows the same **Swiss transport aesthetic** used by SBB:

- **SBB Red (#D52B1E)** for emphasis and Bern-focused visuals  
- **White** for clarity and neutrality  
- **Grey/Black** for labels, structure, and readability  

Layout is aligned on a grid, with emphasis on simplicity and interpretability.

---

## 🧠 Key Insights

- Zürich remains the busiest municipality across both years.  
- Bern exhibits clear seasonality in monthly SBB usage.  
- Planned usage aligns closely with actual usage, indicating accurate SBB forecasting.  
- Tourism arrivals show patterns that partially align with Bern’s monthly train activity.

---

