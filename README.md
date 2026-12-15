# Global Disasters Analysis (2000 – 2025)

An end-to-end data analytics project on global natural disasters: floods, earthquakes, droughts, wildfires, tropical cyclones and volcanic eruptions.

I took raw disaster data, cleaned it, loaded it into a PostgreSQL data warehouse (star schema), and built an interactive Power BI dashboard on top of it.

![Dashboard](images/Report%20View%201.1.png)

---

## Project Flow

```
Raw CSV files  →  Cleaning  →  Cleaned CSV files  →  PostgreSQL warehouse  →  Power BI dashboard
 (data/raw)                    (data/processed)        (Warehouse/*.sql)       (Power BI Dashboard)
```

1. **Collect:** raw data for 6 disaster types, one CSV per type.
2. **Clean:** fixed column names, dates, missing values and country codes, and removed columns not needed (such as HTML descriptions).
3. **Load to warehouse:** loaded the cleaned files into a `src` schema, then built a star schema in a `dw` schema with SQL.
4. **Visualize:** connected Power BI to the warehouse and built the dashboard.

---

## Folder Structure

```
├── data/
│   ├── raw/                  # Original CSV files (one per disaster type)
│   └── processed/            # Cleaned CSV files (one per disaster type)
├── Warehouse/                # SQL scripts, numbered in the order they run
├── Power BI Dashboard/       # Power BI project (open the .pbip file)
├── images/                   # Dashboard, data model and ERD screenshots
└── README.md
```

---

## Data Warehouse

Built in **PostgreSQL** with two schemas:

- `src`: staging tables, one per disaster type, holding the cleaned data.
- `dw`: the star schema used by Power BI.

| Script | What it does |
|---|---|
| `01_create_source_tables.sql` | Creates the 6 staging tables in `src` |
| `02_create_dimension_and_fact_tables.sql` | Creates the main dimensions and the fact table |
| `03_load_fact_table.sql` | Combines all 6 disaster tables with `UNION ALL` and loads the fact table |
| `04_create_disaster_specific_dimensions.sql` | Creates one extra dimension per disaster type |
| `05_load_disaster_specific_dimensions.sql` | Loads those disaster-specific dimensions |
| `06_business_questions.sql` | SQL answers to business questions (by type, country, year, top 10 countries) |

**Star schema:**

- **Fact table:** `fact_disaster_event`: one row per disaster event, with severity, duration (days) and population affected.
- **Dimensions:** `dim_date`, `dim_location`, `dim_event_type`, `dim_alert`, `dim_source`.
- **Disaster-specific dimensions:** `dim_flood`, `dim_earthquake`, `dim_drought`, `dim_wild_fire`, `dim_tropical_cyclone`, `dim_volcano`. These hold details that only one disaster type has, such as earthquake magnitude or cyclone wind speed.

![Warehouse ERD](images/Warehouse%20ERD.png)

---

## Power BI Dashboard

**What it shows:**

- Total disaster count, with YTD / MTD switching
- Disasters over time, with a date granularity selector (year, quarter, month)
- Disasters by event type
- Disasters by country on a map
- Slicers for date, year, country and event type

**Main DAX measures:** disaster count, average severity, average duration, YTD and previous-year YTD, YoY %, rolling 12 months.

**Other features:**

- **Calculation group** for time intelligence (YTD, MTD, PYTD, PMTD)
- **Row-level security:** the `Country_role` role shows each user only their assigned countries

![Data Model](images/Data%20Model%20View.png)

---

## Tools Used

- **Excel / CSV:** data cleaning
- **PostgreSQL:** data warehouse and SQL
- **Power BI:** data model, DAX and dashboard

---

## How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/Waqarhaider14/disaster-Analysis-dashboard-powerbi.git
   ```
2. In PostgreSQL, create a database named `dw_disaster_events` with schemas `src` and `dw`.
3. Run the scripts in `Warehouse/` in number order, and import the CSVs from `data/processed/` into the `src` tables.
4. Open `Power BI Dashboard/Disaster Dashboard.pbip` in Power BI Desktop and refresh.

---

## Author

**Waqar Haider Saddique**
