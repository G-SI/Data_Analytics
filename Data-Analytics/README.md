# Electric Vehicle Charge & Range Analysis

A full-stack data analytics project exploring EV charging patterns, battery range performance, and vehicle efficiency across global and Indian datasets — visualized through Tableau and presented via a Flask web application.

---

## Team Members

-Gaurav Singh
-Gaurav Sinha
-Dushyant Singh
-Deepanshu

---

## Project Overview

Electric Vehicles are rapidly transforming the automotive industry. As EV adoption grows, understanding charging infrastructure, battery efficiency, driving range, and pricing becomes critical. This project converts raw EV data into meaningful insights using SQL, Python, Tableau, and Flask.

### Scenarios Covered

| Scenario | Description |
|---|---|
| Charging Pattern & Infrastructure | Geographic distribution of EV charging stations across India |
| Battery Performance vs Range | Comparing real-world range across 100+ EV models |
| Charging Speed Analysis | Fast-charge speed vs. range by drive type (AWD/FWD/RWD) |
| Comparative EV Model Efficiency | Efficiency (Wh/km), price, and powertrain comparisons |
| Indian EV Market | Vehicle types, price ranges, and body styles available in India |

---

## Datasets

| File | Records | Description |
|---|---|---|
| `ElectricCarData_Clean.csv` | 103 | Brand, model, range (km), efficiency (Wh/km), top speed, acceleration, rapid charge, plug type, price (€) |
| `Cheapestelectriccars-EVDatabase.csv` | 180 | EV name, acceleration, top speed, efficiency, fast-charge speed, drive type, seats, price (€/£) |
| `EVIndia.csv` | 12 | Indian EV models — style, range, transmission, vehicle type, price (Lakhs) |
| `electric_vehicle_charging_station_list.csv` | 202 | India charging stations — region, address, coordinates, charger type, power output |

Raw datasets are in `Datasets/raw/` and cleaned versions in `Datasets/clean/`.

---

## Project Structure

```
Data-Analytics/
├── Datasets/
│   ├── raw/                  # Original datasets
│   └── clean/                # Cleaned datasets (output of notebook)
├── notebooks/
│   └── Datacleaning.ipynb    # Python data cleaning (Google Colab)
├── sql/
│   ├── create_database.sql   # Database setup
│   ├── data_cleaning.sql     # SQL-level cleaning
│   ├── analytical_queries.sql# Key analytical queries
│   ├── views_for_tableau.sql # Views used in Tableau
│   └── validation_queries.sql# Data validation
├── tableau/
│   ├── screenshots/          # Dashboard screenshots
│   └── *.twbx                # Tableau workbook files
├── Website/
│   ├── app.py                # Flask application
│   ├── requirements.txt      # Python dependencies
│   ├── templates/            # HTML pages (index, dashboard, story)
│   └── static/               # CSS and JS assets
├── EV_Project_Documentation.pdf
└── README.md
```

---

## Data Cleaning

Performed in Python (Pandas) via Google Colab:

- Inspected all datasets for missing values, duplicates, and type inconsistencies
- Removed currency symbols (`€`, `£`) and unit suffixes (` sec`, ` km/h`, ` Wh/km`) from string-encoded numeric fields
- Converted cleaned strings to `float`/`int` types
- Dropped the `Range` column from the Cheapest EVs dataset (100% null)
- Verified zero duplicates across all four datasets after cleaning
- Exported four clean CSVs to `Datasets/clean/`

---

## SQL Analytical Queries

Key queries in `sql/analytical_queries.sql`:

```sql
-- Top 10 EVs by driving range
SELECT Brand, Model, Range_Km FROM electriccardata_clean ORDER BY Range_Km DESC LIMIT 10;

-- Most energy-efficient EVs
SELECT Brand, Model, Efficiency_WhKm FROM electriccardata_clean ORDER BY Efficiency_WhKm ASC LIMIT 10;

-- Charging stations by region
SELECT region, COUNT(*) AS Total_Stations FROM electric_vehicle_charging_station_list
GROUP BY region ORDER BY Total_Stations DESC;

-- Rapid charge availability
SELECT RapidCharge, COUNT(*) AS Total FROM electriccardata_clean GROUP BY RapidCharge;
```

---

## Tableau Visualizations

Built in Tableau Desktop and published to Tableau Public.

| View | Description |
|---|---|
| **Map** | EV charging stations across India plotted on a geographic map, colour-coded by charger type |
| **Range Comparison** | Horizontal bar chart comparing driving range across all EV models |
| **Charging Speed** | Fast-charge speed vs. range by drive type with acceleration as a secondary dimension |
| **Power Distribution** | Histogram of EV power output binned by kW range |
| **Dashboard 3** | Consolidated multi-panel interactive dashboard |
| **Data Story** | Scene-by-scene guided narrative of key EV findings |

### Tableau Links

- **Dashboard:** https://public.tableau.com/views/EV_analysis_final/Dashboard3
- **Story:** https://public.tableau.com/shared/94XZWNBHS

---

## Website — EVInsight

A Flask web app that embeds the Tableau visualizations.

### Running Locally

```bash
cd Website
pip install -r requirements.txt
python app.py
```

Open [http://localhost:5000](http://localhost:5000)

### Pages

| Route | Page | Description |
|---|---|---|
| `/` | Home | Project overview, key insight cards, navigation |
| `/dashboard` | Dashboard | Embedded interactive Tableau Dashboard 3 |
| `/story` | Story | Embedded Tableau Data Story (scene-by-scene) |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **Tableau Desktop** | Data visualization and dashboard creation |
| **Python / Pandas** | Data cleaning and preparation |
| **Google Colab** | Cloud notebook environment |
| **MySQL / SQL** | Relational database and analytical queries |
| **Flask** | Python web framework |
| **HTML & CSS** | Frontend structure and styling |
| **GitHub** | Version control |

---

## Project Links

| Resource | Link |
|---|---|
| Google Colab Notebook | https://colab.research.google.com/drive/1zI9c6CoJrgun5KXLt04WK8Vm1L38k9qo?usp=sharing |
| Google Drive (Files) | https://drive.google.com/file/d/1u36DlAhDgicES7sQFcidNunYZejlEo42/view?usp=sharing |
| Tableau Dashboard | https://public.tableau.com/views/EV_analysis_final/Dashboard3 |
| Tableau Story | https://public.tableau.com/shared/94XZWNBHS |
