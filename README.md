# Electric Vehicle Market & Strategy Intelligence (Power BI)

An interactive Power BI business intelligence dashboard analyzing **300,000 electric vehicle (EV) records** (`ev_market_train` and `ev_market_test` combined into a unified `EV Master` table) across **15 vehicle categories**, **5 battery chemistries**, **10 manufacturing countries**, and **7 market regions** (model years 2018–2026).

## Dashboard Preview

![Electric Vehicle Market & Strategy Intelligence Dashboard](assets/dashboard_overview.png)

## Key KPIs & Visuals

- **KPI Cards:** Total Annual Sales (`~2B` cumulative units), Total EV Models (`300K` records), Average Driving Range (`324.46 km`), and Average Customer Rating (`4.09 / 5.00`).
- **Interactive Slicers:** Filter dynamically by `model_name`, `battery_type` (*LFP, NCA, NMC, Sodium-Ion, Solid-State*), `category`, `manufacturer`, `manufacturing_country`, and `market_region`.
- **Analytical Visuals:**
  - **Sales by Category:** Horizontal bar chart comparing annual sales volume across EV segments (e.g., *Two-Wheeler Scooter, Sedan, Hatchback, Compact SUV*).
  - **Customer Rating vs. Sales Volume:** Scatter plot evaluating customer satisfaction against sales scale across categories.
  - **Annual Sales Trend by Battery Type:** Multi-series trend chart (2018–2026) tracking battery chemistry adoption over time.
  - **Average Driving Range by Category:** Column chart benchmarking range across vehicle classes.

## Data Preparation & DAX Measures

1. **Power Query Merge:** Tagged source records with `Dataset_Split` (`"EV train"` and `"EV test"`) and appended them into `EV Master` while disabling load on the raw source queries.
2. **Core DAX Measures (`_Measures` table):**
   - `Total Annual Sales = SUM('EV Master'[annual_sales_units])`
   - `Total EV Models = DISTINCTCOUNT('EV Master'[vehicle_id])`
   - `Avg Driving Range (km) = AVERAGE('EV Master'[range_km])`
   - `Avg Customer Rating = AVERAGE('EV Master'[customer_rating])`
   - `Avg Price (USD) = AVERAGE('EV Master'[price_usd])`
   - `Total CO2 Saved (Tons/Yr) = SUM('EV Master'[co2_saved_tons_per_year])`
   - `Range per kWh Efficiency = DIVIDE(AVERAGE('EV Master'[range_km]), AVERAGE('EV Master'[battery_capacity_kwh]), 0)`
   - `Market Share % = DIVIDE([Total Annual Sales], CALCULATE([Total Annual Sales], ALLSELECTED('EV Master')), 0)`

## Stakeholder Use Cases

- **Market Strategy:** Identify high-volume and high-growth vehicle segments alongside customer satisfaction positioning.
- **Competitive & Supply Chain BI:** Evaluate manufacturer share, regional production hubs, and battery technology mix.
- **Sustainable Mobility Research:** Compare battery chemistry adoption, range performance, and emissions savings.