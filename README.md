# India Civil Aviation Analytics: End-to-End ETL & Executive Power BI Suite

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard%20%26%20DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Architecture-Star%20Schema-0F294A?style=for-the-badge)

An end-to-end data analytics and business intelligence project analyzing **India's Civil Aviation sector (2015-2026)** using official operational filings from the **Directorate General of Civil Aviation (DGCA)** and daily airport telemetry from the **Ministry of Civil Aviation (MoCA)**.

---

## Business Questions Solved

This suite is designed for **Airline Network Planners**, **Airport Cargo Operators**, and **Aviation Policy Analysts** to answer four core commercial questions:

| Stakeholder | Business Question | Where It Is Answered |
| :--- | :--- | :--- |
| **Aviation Regulators** | How concentrated is India's domestic market, and how resilient is fleet utilization (PLF) during post-2020 capacity expansion? | Page 1: Executive Overview |
| **Airport Cargo Operators** | Which high-volume domestic passenger corridors under-index on belly-hold air freight, signaling untapped cargo monetization? | Page 2: Domestic Route & Cargo Network |
| **Airline Network Planners** | How heavily does India's international outbound/inbound traffic depend on Gulf super-connector hubs versus direct European/Asian routes? | Page 3: International Traffic & Global Corridors |
| **Supply Chain & Freight Planners** | How quickly did international air cargo recover during the 2020 border closures, and which partner countries act as pure freight powerhouses? | Page 3: Partner Country Matrix |

---

## Executive Summary & Key Insights

| Metric | Value | Key Takeaway |
| :--- | :--- | :--- |
| **Total Domestic Passengers** | **1,422.60M** | Sustained structural growth (`7.43%` YoY), rebounding from the `63M` trough in 2020 to `167M` in 2025 |
| **Weighted Passenger Load Factor** | **83.9%** | High fleet utilization across scheduled carriers despite rapid capacity expansion |
| **Market Leader Share** | **52.8%** | **IndiGo** dominates domestic volume, followed by Air India (`12.0%`) and SpiceJet (`8.9%`) |
| **Busiest Domestic Trunk** | **62M Pax** | **Delhi - Mumbai** leads both passenger traffic (`62M`) and belly-hold air freight (`0.53M MT`) |
| **International Bilateral Traffic** | **621.75M** | Near-symmetric flow (`49.2%` inbound) anchored by Gulf hubs, with **5 of the top 7** international routes connecting to **Dubai** |
| **Air Cargo Resilience** | **18.34M MT** | International air freight rebounded sharply in Q2-Q3 2020 even while passenger borders remained closed |

---

## Strategic Recommendations

- **Monetize Belly-Hold Cargo on Passenger-Heavy Trunks:** While `Delhi - Mumbai` (62M pax, 0.53M MT) and `Bengaluru - Delhi` (44M pax, 0.51M MT) operate as balanced dual trunks, high-volume routes like `Delhi - Pune` (26M pax) carry disproportionately low freight. Airlines can introduce targeted belly-cargo pricing on these high-frequency passenger corridors to lift route yield.
- **Mitigate Single-Carrier Market Concentration:** With **IndiGo holding 52.8% of domestic volume** and industry-wide weighted load factors sitting at **83.9%**, slot allocation and airport infrastructure planning must account for single-carrier operational disruption risk.
- **Expand Direct Widebody Capacity Beyond Gulf Hubs:** Five of India's top seven international corridors terminate in **Dubai**, feeding onward connecting traffic to Gulf carriers (`Emirates 54.5M`, `Etihad 24.0M`, `Qatar Airways 21.3M`). Indian carriers (`IndiGo`, `Air India`) have a clear commercial opening to capture long-haul point-to-point demand on European and North American routes.
- **Protect Dedicated Freighter Capacity on Trade Corridors:** Because **Hong Kong** and **Germany** generate ~2M MT of air freight on comparatively modest passenger volumes, and international cargo rebounded sharply in Q2-Q3 2020 despite passenger shutdowns, cargo operators should prioritize dedicated freighter allocations on these industrial trade lanes.

---

## Dashboard Previews

### 1. Executive Overview
![Executive Overview](assets/01_executive_overview.png)

### 2. Domestic Route & Cargo Network
![Domestic Route and Cargo Network](assets/02_domestic_route_cargo.png)

### 3. International Traffic & Global Corridors
![International Traffic and Global Corridors](assets/03_international_traffic_corridors.png)

---

## Dashboard Architecture (3-Page Executive Suite)

### Page 1: India Civil Aviation - Executive Overview
- **KPI Strip:** Domestic Passengers (`1,422.60M`), Pax YoY Growth (`7.43%`), Weighted PLF (`83.9%`), Domestic Cargo (`8.07M`), Avg Daily Domestic Pax (`423.69K`).
- **Visuals:**
  - Monthly Domestic Passenger Trend & Weighted PLF % (Combo Line & Column Chart)
  - Domestic Passenger Market Share % - Top Carriers (Clustered Bar Chart)
  - Annual Domestic Passengers & YoY Growth % (Combo Line & Column Chart)
  - Daily Domestic Passenger Telemetry & 30-Day Trend (Continuous Line Chart with 30-Day Moving Average)

### Page 2: Domestic Route & Cargo Network
- **KPI Strip:** City-Pair Passengers (`1,392.63M`), Active Corridors (`1,887`), Avg Pax / Corridor (`738.0K`), Route Freight (`5.76M MT`), Route Mail (`293.47K MT`).
- **Visuals:**
  - Top 7 Busiest Domestic Air Corridors (`DEL-BOM`, `BLR-DEL`, `BLR-BOM`, `DEL-CCU`, `DEL-HYD`, `DEL-PNQ`, `MAA-DEL`)
  - Top 7 Domestic Air Freight Corridors (MT)
  - Monthly Domestic Freight & Mail Tonnage Trend vs. Active Network Corridors
  - **Corridor Efficiency Scatter Matrix:** Plots passenger volume against freight tonnage with quadrant averages to isolate dual mega-trunks (`DEL-BOM`, `BLR-DEL`) from pure passenger corridors (`DEL-PNQ`).

### Page 3: International Traffic & Global Corridors
- **KPI Strip:** International Passengers (`621.75M`), Inbound Share (`49.2%`), Global City Pairs (`1,163`), Intl Route Freight (`18.34M MT`), Intl Carrier Cargo (`18.29M MT`).
- **Visuals:**
  - Top 7 International City Corridors (`Dubai-Mumbai 23M`, `Delhi-Dubai 20M`, `Delhi-London 11M`)
  - Top 7 International Carriers by Passenger Volume (`IndiGo 77.5M`, `Air India 74.6M`, `Emirates 54.5M`)
  - Quarterly International Passenger (Inbound vs. Outbound) & Air Cargo Trend
  - **Partner Country Matrix:** Scatter analysis contrasting bilateral passenger volume against air freight tonnage (highlighting cargo-heavy hubs like Hong Kong & Germany vs. mega-hub UAE).

---

## Data Engineering & Star-Schema Modeling

### Python ETL Pipeline (`clean_aviation_data.py`)
Raw DGCA & MoCA multi-grain datasets contained mixed date formats, footnote asterisks (`UNITED ARAB EMIRATES*`), text-encoded numeric strings, and duplicate monthly/quarterly filings. The Python pipeline automates:
- **Schema Standardization:** Normalizes dates into ISO `YYYY-MM-DD` keys (`Date`), strips footnote characters, and coerces numeric metrics to `float64`.
- **Granularity Aggregation:** Groups city-pair and carrier tables cleanly (`groupby(["Year", "Month", "Date", ...])`) to eliminate duplicate sub-entries prior to BI ingestion.
- **Modular Fact Exports:** Outputs 6 clean, analysis-ready fact tables (`fact_dom_carrier.csv`, `fact_dom_city.csv`, `fact_intl_carrier.csv`, `fact_intl_city.csv`, `fact_intl_country.csv`, `fact_daily_moca.csv`).

### Power BI Star Schema & DAX Highlights
- **Eliminated Many-to-Many Double Counting:** Built centralized **`Dim_Date`** and **`Dim_Airline`** dimension tables connected via `1:*` (one-to-many) single-direction relationships, preventing `2x` metric inflation across multi-grain fact tables.
- **Custom DAX Measures:** Implemented dynamic YoY growth (`SAMEPERIODLASTYEAR`), 30-day rolling averages (`DATESINPERIOD`), capacity-weighted Passenger Load Factor (`DIVIDE(SUM(Pax), SUM(AvailableSeats))`), bilateral directional symmetry ratios, and cross-filtered country/corridor cargo metrics.

---

## Data Scope & Caveats
- **Multi-Grain Reporting:** DGCA domestic carrier and city-pair datasets are reported monthly, whereas international carrier and country datasets are reported quarterly. All fact tables are aligned via a centralized `Dim_Date` calendar table.
- **City-Pair Freight Availability:** Granular domestic city-pair freight and mail tonnage reporting begins in 2020 in DGCA filings; earlier years reflect passenger volume and active corridor counts.

---

## Repository Structure

```text
india-aviation-analytics/
│
├── assets/
│   ├── 01_executive_overview.png
│   ├── 02_domestic_route_cargo.png
│   └── 03_international_traffic_corridors.png
│
├── data/
│   ├── raw/                        # Original DGCA & MoCA CSV datasets
│   └── cleaned/                    # ETL-processed fact tables ready for Power BI
│       ├── fact_dom_carrier.csv
│       ├── fact_dom_city.csv
│       ├── fact_intl_carrier.csv
│       ├── fact_intl_city.csv
│       ├── fact_intl_country.csv
│       └── fact_daily_moca.csv
│
├── scripts/
│   └── clean_aviation_data.py      # Python Pandas ETL & data hygiene pipeline
│
├── powerbi/
│   └── India_Aviation_Suite.pbix   # 3-page interactive Power BI report
│
├── exports/
│   └── Indian Aviation.pdf         # Exported 3-page executive dashboard PDF
│
├── LICENSE
└── README.md
```
License
Code and Power BI templates in this repository are licensed under the MIT License. Source data is published by DGCA and MoCA, Government of India.
