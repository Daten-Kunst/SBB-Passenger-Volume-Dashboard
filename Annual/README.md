# 🚆Annual Passenger Volume Dashboard (2014–2024)

This section of the project focuses on the **annual evolution of passenger volume across Swiss railway stations** between **2014 and 2024**.  
The goal is to provide a clear overview of how station traffic has changed over the past decade and highlight key insights based on SBB’s official data.

> 🔎 *This annual view stops at 2024 because it is the latest full year available; 2025 is still in progress and cannot yet be analyzed reliably.*

---

## What This Dashboard Shows

This Power BI dashboard allows you to:

### ✅ **Get a quick overview of 2024**
- See the total number of passengers (per working day) in 2024
- Compare 2024 performance with 2023

### 🗺️ **Explore station traffic across Switzerland**
- View all stations on a map  
- Hover on a station to see its passenger volume  
- No labels cluttering the map — names appear only when needed

### 🥇 **Identify the busiest railway hubs**
- Top 5 stations ranked by passenger volume
- Understand each station’s share of national railway traffic

### 📈 **Analyze yearly trends**
- See how **Bern’s passenger volume** evolved over time
- Compare historical trends of the **Top 5 stations** on one visual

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

To interpret the dashboard correctly, here are a few clarifications:

- The values represent the **average number of passengers per day**, not the total annual passengers.
- 2025 is not included because the year is incomplete and does not provide meaningful full-year insights.

---

# 🎨 About the Design & Colors

The goal was to keep a **clean, minimal, and Swiss-inspired** design.  
To make the visuals more meaningful and aligned with Switzerland, each major station was assigned a color inspired by the **flag of its canton** (e.g., Bern = Red, Vaud = Green, Zürich = Blue).  
This gives the dashboard personality and helps viewers instantly associate stations with their canton identity.

Additional design choices:

- Neutral and corporate wording to reflect transport industry standards  
- Station names appear only on hover in the map to avoid clutter  
- Layout structured to guide the viewer from **national view → top stations → Bern focus → station comparisons**  

---

## 🧠 Key Decisions & DAX Highlights

A few DAX measures were used to enhance interactivity and clarity:

| Feature | Why it was used |
|----------|----------------------|
| Default station logic (Bern) | If no station is selected, the visuals display Bern by default to avoid empty charts |
| YoY comparison (2024 vs 2023) | To quickly see whether passenger traffic improved or declined |


