# 🌍 Data-Driven Resilience Analysis of European Countries

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Status](https://img.shields.io/badge/Status-Completed-green.svg)
![License](https://img.shields.io/badge/License-Academic-orange.svg)
![Database](https://img.shields.io/badge/Database-MongoDB-brightgreen.svg)

---

## 📌 Project Overview

This project analyses and compares the resilience of European countries using a structured, data-driven approach. The goal is to understand how different factors contribute to a country's ability to remain stable and adaptable over time.

The analysis is built on three major components:

| Component | Description |
|---|---|
| 🌱 Environmental Stability | Climate and air quality analysis |
| 🏗️ Infrastructure Availability | Hospitals and transport systems |
| 💰 Socioeconomic Conditions | GDP, unemployment, and poverty indicators |

Each component is developed independently and later combined into a unified **Resilience Index**.

---

## 🎯 Objective

> To build a unified resilience index by integrating multiple datasets from different sources and evaluating European countries across environmental, infrastructure, and socioeconomic dimensions.

---

## 🔄 ETL Pipeline

The project follows a structured **Extract → Transform → Load** process:

### 🔹 Extract
- Data collected via **APIs** and **web scraping**
- No Kaggle datasets used *(as per academic requirement)*

### 🔹 Transform
- Data cleaning — handling missing values and formatting inconsistencies
- Feature engineering — density calculations, normalisation, and aggregation
- Data merging across multiple independent sources

### 🔹 Load
- Raw data stored in **MongoDB** (JSON format)
- Processed data stored in relational format (CSV / SQL-ready)
- Final datasets prepared for integration

![ETL Architecture](data/ETL%20Architecture.png)

---

## 📁 Project Structure

```
TeamJ/
│
├── data/
│   ├── ETL Architecture.png     # Pipeline architecture diagram
│   ├── MongoDB.png              # MongoDB collection screenshot
│   ├── MySQL.png                # MySQL table screenshot
│   ├── pgAdmin1.png             # PostgreSQL screenshot
│   └── pgAdmin2.png             # PostgreSQL screenshot
│
├── notebooks/
│   ├── member1_environment/
│   │   ├── environment.ipynb
│   │   ├── climate_air_raw.csv
│   │   ├── climate_weather_raw.csv
│   │   ├── climate_summary.csv
│   │   └── climate_final_for_merge.csv
│   │
│   ├── member2_infrastructure/
│   │   ├── infrastructure.ipynb
│   │   ├── raw_data.csv
│   │   ├── infrastructure_raw_cleaned.csv
│   │   ├── country_data.csv
│   │   └── final_data.csv
│   │
│   ├── member3_socioeconomic/
│   │   ├── socioeconomic_dataset1.ipynb
│   │   ├── socioeconomic_dataset2.ipynb
│   │   ├── socioeconomic_merged.ipynb
│   │   └── output/
│   │       ├── raw_worldbank.json
│   │       ├── worldbank_clean.csv
│   │       ├── socio_mongodb_final.csv
│   │       ├── scraped_socioeconomic_final.csv
│   │       ├── final_socioeconomic_score.csv
│   │       └── charts/            # Interactive Plotly HTML charts
│   │
│   └── final_integration/
│       ├── final_resilience_index.ipynb
│       ├── final_resilience_index.csv
│       ├── final_resilience_master_dataset.csv
│       └── resilience_dashboard.html
│
├── reports/
│   ├── x25132067_member1_environment_report.pdf
│   ├── x24303399_member2_infrastructure_report.pdf
│   └── x24267554_member3_socioeconomic_report.pdf
│
├── presentation/
│   └── TeamJ_ppt.pptx
│
├── Group_Contribution_Form.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🧩 Project Components

### 🌱 Member 1 — Environmental Analysis
- Analysed climate and air quality data across European countries
- Produced a **climate stability score** per country
- Output: `climate_final_for_merge.csv`

### 🏗️ Member 2 — Infrastructure Analysis
- Analysed hospital availability and transport accessibility
- Key metrics computed:
  - Hospital density per country
  - Transport accessibility score
- Output: `final_data.csv`

### 💰 Member 3 — Socioeconomic Analysis
- Data sources: **World Bank API** + web scraping
- Indicators used:
  - GDP per capita
  - Unemployment rate
  - Poverty rate
- Outputs: `socio_mongodb_final.csv`, `scraped_socioeconomic_final.csv`, `final_socioeconomic_score.csv`

---

## 🔗 Final Integration

All three component datasets are combined in:

```
notebooks/final_integration/final_resilience_index.ipynb
```

**Integration steps:**
1. Standardisation of country names across datasets
2. Aggregation of socioeconomic indicators
3. Merging all three component datasets
4. Calculation of the final weighted resilience score

---

## 📊 Final Resilience Index

The final index is computed using an equal weighted approach across all three dimensions:

| Dimension | Weight |
|---|---|
| 🌱 Environmental | 33% |
| 🏗️ Infrastructure | 33% |
| 💰 Socioeconomic | 34% |

This ensures a balanced and fair representation of all dimensions in the final score.

---

## 📈 Visualisations

The project includes the following visualisations:

- **Bar chart** — country ranking by resilience score
- **Scatter / bubble chart** — multi-dimensional comparison
- **Correlation heatmap** — indicator relationships
- **Choropleth map** — geographic resilience comparison
- **K-means clustering plot** — country groupings by profile
- **Interactive dashboard** — full HTML output combining all views

---

## 🖥️ Dashboard

The interactive dashboard is saved as:

```
notebooks/final_integration/resilience_dashboard.html
```

Additional per-chart interactive HTML files are available in:

```
notebooks/member3_socioeconomic/output/charts/
```

Open any of these in a browser to explore country rankings, score comparisons, and multi-dimensional relationships.

---

## ⚙️ Requirements

Install all required Python libraries using:

```bash
pip install -r requirements.txt
```

**Libraries used:**

| Library | Purpose |
|---|---|
| `pandas`, `numpy` | Data manipulation |
| `matplotlib`, `seaborn` | Static visualisations |
| `plotly`, `bokeh` | Interactive visualisations |
| `scikit-learn` | Normalisation and scoring |
| `pymongo` | MongoDB integration |
| `requests`, `beautifulsoup4` | Web scraping |

---

## ▶️ How to Run

**Step 1 — Run individual component notebooks**

```bash
notebooks/member1_environment/environment.ipynb
notebooks/member2_infrastructure/infrastructure.ipynb
notebooks/member3_socioeconomic/socioeconomic_dataset1.ipynb
notebooks/member3_socioeconomic/socioeconomic_dataset2.ipynb
notebooks/member3_socioeconomic/socioeconomic_merged.ipynb
```

**Step 2 — Run final integration**

```bash
notebooks/final_integration/final_resilience_index.ipynb
```

**Step 3 — Open the dashboard**

```bash
notebooks/final_integration/resilience_dashboard.html
```

Notebooks that connect to MongoDB/MySQL/PostgreSQL expect local database connections — update the connection strings in the relevant cells before re-running the extraction/loading steps.

---

## 📊 Key Insights

- Countries performing well across **all three dimensions** consistently rank highest
- **Infrastructure** has the strongest individual influence on overall resilience
- **Socioeconomic stability** is highly correlated with final resilience scores
- **Environmental factors alone** are not sufficient to determine overall resilience

---

## ⚠️ Known Limitations

- `country_data.csv` (used in the infrastructure component for population, GDP, and area figures) contains inconsistent values — the same country appears many times with widely varying figures rather than one clean value per country per year. This was averaged during processing, which reduces how much true country-to-country variation (e.g. Ireland vs. Germany's population) survives into the final infrastructure and resilience scores. This is a known data quality gap in the source data, not the scoring logic.
- Weights across the three dimensions (33/33/34%) are equal by design choice, not derived from any statistical or expert-driven weighting method.

---

## 🔮 Future Improvements

- Replace the infrastructure component's country-level reference data with a verified single source (e.g. World Bank or Eurostat) to remove the inconsistency noted above
- Implement **machine learning** for dynamic and adaptive weighting
- Integrate **real-time data sources** for live resilience tracking
- Expand analysis to include **non-European countries** for global comparison

---

## 👥 Team Contributions

| Member | Responsibility |
|---|---|
| Member 1 | Environmental data collection, cleaning, and scoring |
| Member 2 | Infrastructure data collection, cleaning, and scoring |
| Member 3 | Socioeconomic data collection, cleaning, and scoring |
| All Members | Final integration, dashboard development, and report |

Full breakdown available in `Group_Contribution_Form.pdf`.

---

## 📄 Submission Files

| File | Description |
|---|---|
| `reports/x25132067_member1_environment_report.pdf` | Individual report — Environmental component |
| `reports/x24303399_member2_infrastructure_report.pdf` | Individual report — Infrastructure component |
| `reports/x24267554_member3_socioeconomic_report.pdf` | Individual report — Socioeconomic component |
| `presentation/TeamJ_ppt.pptx` | Project presentation slides |
| `Group_Contribution_Form.pdf` | Team contribution breakdown |
