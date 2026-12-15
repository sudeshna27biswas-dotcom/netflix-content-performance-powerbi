# Netflix Content Performance & Engagement Analysis (Power BI)

## Project Overview
An interactive **Power BI** dashboard analyzing **5,283 titles** across Netflix's global catalog of movies and TV shows. This project explores content release trends since 2010, runtime distributions, audience age certifications, and audience engagement measured through a weighted IMDb rating-and-votes metric.

---

## Dashboard Files
* **Interactive Power BI Workbook:** [Netflix_Content_Performance_Dashboard.pbix](./Netflix_Content_Performance_Dashboard.pbix)
* **Dashboard Report Export (PDF):** [Netflix_Content_Performance_Report.pdf](./Netflix_Content_Performance_Report.pdf)
* **Source Dataset (Excel):** [Netflix_TV_Shows_and_Movies.xlsx](./Netflix_TV_Shows_and_Movies.xlsx)

---

## Data Preparation & Modeling (Power Query & DAX)

### 1. Power Query (M Language) Transformations
* **Data Cleaning & Type Standardization:** Verified UTF-8 encoding, preserved unique title identifiers (`id`), and enforced numeric data types on `imdb_score`, `imdb_votes`, `runtime`, and `release_year`.
* **Weighted Audience Engagement Metric (`Rating*Votes`):** Created a custom column in Power Query to capture both critical reception and audience reach:
  ```powerquery
  [imdb_score] * [imdb_votes]
  ```

### 2. DAX Calculated Column
* **Runtime Conversion (`runtime_hrs`):** Converted title durations from minutes into hours (formatted to 2 decimal places, spanning `0.00` to `3.92` hours) for intuitive range filtering and cross-certification comparison:
  ```dax
  runtime_hrs = 'Netflix TV Shows and Movies'[runtime] / 60
  ```

---

## Dashboard Architecture & Key Insights

* **Catalog Release Surge (Post-2010):**
  * **Movies (`release_year > 2010`):** Content additions peaked in **2019 (469 titles, 16.19%)**, followed by **2018 (447 titles, 15.43%)** and **2021 (411 titles, 14.19%)**.
  * **TV Shows (`release_year > 2010`):** Additions peaked in **2018 (286 titles, 16.52%)**, **2019 (282 titles, 16.29%)**, and **2020 (276 titles, 15.94%)**.
* **Audience Engagement vs. Runtime:**
  * Tracking `Average of Rating*Votes` across continuous `runtime` (`0` to `240` minutes) shows that feature-length titles between **110 and 235 minutes** generate the highest weighted IMDb engagement spikes (reaching **4M–5M+**).
* **Age Certification & Engagement:**
  * Among movies released since 2000, **`R`** and **`PG-13`** represent the largest certified segments (alongside unrated/blank entries).
  * Across the full catalog, **`R`** and **`PG-13`** titles drive the highest cumulative `Sum of Rating*Votes` (**~0.35bn–0.40bn**), while mature and movie ratings maintain higher average runtimes (~1.5–1.8 hours) than family/youth TV ratings (`TV-Y`, `TV-Y7`, `TV-G`).
* **Interactive Exploration:**
  * Includes dynamic slicers for **`runtime_hrs`** (*Between* slider), **`type`** (*Movie / Show* dropdown), and **`release_year`** (*Tile* grid), paired with dynamic **`First title`** and **`description`** cards.

---

## Repository Structure
```text
netflix-content-performance-powerbi/
├── Netflix_Content_Performance_Dashboard.pbix   # Interactive Power BI report file
├── Netflix_Content_Performance_Report.pdf       # Exported PDF version of the dashboard
├── Netflix_TV_Shows_and_Movies.xlsx             # Source dataset (5,283 records)
└── README.md                                    # Project documentation and insights
```

---

## Tools & Skills Demonstrated
* **Business Intelligence:** Power BI Desktop
* **ETL & Data Modeling:** Power Query (M), DAX Calculated Columns
* **Data Visualization:** Combo Charts (Line & Clustered Column), Donut & Pie Charts, Bar Charts, Continuous Line Charts, Multi-Row & KPI Cards, Interactive Slicers
