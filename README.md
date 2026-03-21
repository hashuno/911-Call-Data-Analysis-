# 🚨 911 Emergency Calls Analysis — Montgomery County, PA

![Python](https://img.shields.io/badge/Python-3.13.9-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4C72B0?style=flat&logo=python)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557c?style=flat&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat&logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)

---

## 📌 Project Overview

A comprehensive **Exploratory Data Analysis (EDA)** of 911 emergency call data
from Montgomery County, Pennsylvania. The dataset contains **663,522 emergency
calls** spanning **2015 to 2020**, sourced from
[Kaggle](https://www.kaggle.com/mchirico/montcoalert).

This project covers the complete data science pipeline — from raw data cleaning
and preparation to multi-dimensional visual analysis — uncovering actionable
patterns in emergency call behaviour across time, location, and category.

---

## 📂 Project Structure

```
Python Project/
│
├── .gitignore
├── README.md
│
├── Raw_Data/                              ← Download 911.csv from Kaggle here
│
├── Data Preparation/
│   └── Call_Data_Preparation.ipynb        ← Data cleaning & feature engineering
│
└── Data Analysis/
    ├── Analysis_1.ipynb                   ← Hour, heatmap & yearly distribution
    └── Analysis_2.ipynb                   ← Township, incidents & time series
```

---

## 📊 Dataset

| Field | Description |
|-------|-------------|
| `lat` | Latitude |
| `lng` | Longitude |
| `desc` | Description of the emergency call |
| `zip` | Zipcode |
| `title` | Emergency title (category + incident type) |
| `timeStamp` | Date and time — YYYY-MM-DD HH:MM:SS |
| `twp` | Township |
| `addr` | Address |

**Total Records:** 663,522 rows × 9 columns

---

## 🛠️ Data Preparation — `Call_Data_Preparation.ipynb`

| Step | Action |
|------|--------|
| 1. Handling missing values | Checked all columns — filled `zip` and `township` NaNs with `"Other"` |
| 2. Removing duplicates | Dropped duplicate records with `drop_duplicates()` |
| 3. Fixing data types | Converted `timeStamp` string → DateTime using `pd.to_datetime()` |
| 4. Dropping redundant columns | Removed `e` column (dummy variable, always 1) |
| 5. Renaming columns | Renamed `twp` → `township` for readability |
| 6. Feature engineering | Created `Reason`, `Hour`, `Month`, `Year`, `Day of week`, `Date` columns |

---

## 📈 Analysis Sections

---

### `Call_Data_Preparation.ipynb`

---

#### 1. Which Emergency Is Most Common (EMS / Fire / Traffic)

| Reason | Count | % of Total |
|--------|-------|------------|
| EMS | 332,692 | 50.1% |
| Traffic | 230,208 | 34.7% |
| Fire | 100,622 | 15.2% |
| **Total** | **663,522** | **100%** |

- One in every two 911 calls is a medical emergency
- Category proportions remain structurally stable across all days and months
- On any given day — ~182 EMS · ~126 Traffic · ~55 Fire calls

---

#### 2. Which Days Are Busiest — Pattern of Emergencies Across the Week

| Day | Total Calls |
|-----|-------------|
| Friday | 102,902 |
| Wednesday | 99,126 |
| Thursday | 98,637 |
| Tuesday | 97,651 |
| Monday | 96,722 |
| Saturday | 89,414 |
| Sunday | 78,830 |

- All five weekdays are within 6% of each other — uniform staffing appropriate
- Sunday is **20% below** the weekday average of ~99,000
- Traffic drops **43%** from Friday→Sunday
- Fire remains nearly flat — only **18% spread** across the entire week

---

#### 3. Which Month Was the Busiest — Seasonal Trends

| Month | Total Calls |
|-------|-------------|
| January | 62,312 |
| June | 60,020 |
| March | 60,015 |
| September | 47,194 ← lowest |

- August–November is consistently the quietest period (47,000–51,000)
- EMS drops ~19% from July→August — largest single-category monthly swing
- Raw monthly totals are misleading — always convert to daily averages

---

### `Analysis_1.ipynb`

---

#### 4. Calls by Hour — Day vs Night Trends

- Peak: **4PM–5PM (~44,000–45,000 calls)**
- Trough: **3AM–5AM (~9,000 calls)** — less than 25% of peak
- Activity builds steadily from 7AM through afternoon
- Sharp drop after 6PM — faster decline than morning rise

---

#### 5. Monthly Trend — Seasonal Trends (Line Plot)

- Two-wave pattern across the year
- Wave 1: January peak → April dip → June–July recovery
- Wave 2: Sharp August–September trough (~22% below January)
- Slow Q4 recovery — never reaches January levels within same year

---

#### 6. Emergency Call Intensity by Day and Hour — Heatmap Analysis

- **Hottest cell:** Friday 4PM–5PM (~7,000 calls)
- **Peak window:** Mon–Fri, 10AM–6PM
- **Minimum window:** Every day 12AM–6AM
- Saturday sits between weekdays and Sunday in intensity
- Sunday is the lightest row across all hours

---

#### 7. Distribution Plots over the Year

| Year | Approx. Calls | Status |
|------|--------------|--------|
| 2015 | ~9,000 | Incomplete — starts mid-year |
| 2016 | ~142,000 | Full year |
| 2017 | ~141,000 | Full year |
| 2018 | ~150,000 | Full year — peak |
| 2019 | ~148,000 | Full year |
| 2020 | ~72,000 | Incomplete — ends mid-year |

- Exclude 2015 and 2020 from year-on-year comparisons
- Only ~6% variation across the four complete years — highly stable demand

---

### `Analysis_2.ipynb`

---

#### 8. Geographic Call Distribution — Top 10 Emergency Hotspots

| Township | Calls |
|----------|-------|
| Lower Merion | 55,490 |
| Abington | 39,947 |
| Norristown | 37,633 |
| Upper Merion | 36,010 |
| Cheltenham | 30,574 |

- Lower Merion leads by **38% over second place** — in a category of its own
- Sharp drop after rank 4 (Upper Merion) into a second tier

---

#### 9. Most Common Emergency Incidents — Top 10 Call Types

| Incident | Calls |
|----------|-------|
| Traffic: Vehicle Accident | 148,372 |
| Traffic: Disabled Vehicle | 47,909 |
| EMS: Fall Victim | 34,676 |
| EMS: Respiratory Emergency | 34,248 |
| EMS: Cardiac Emergency | 32,332 |
| Fire: Fire Alarm | 30,336 |

- Vehicle Accident (Traffic + EMS combined) = **173,885 calls — 26% of entire dataset**
- Traffic incidents dominated by 3 specific types
- EMS volume spread across 5 different incident types in top 10
- Fire: Fire Alarm is the only Fire sub-type in the top 10

---

#### 10. Daily Emergency Call Trends — Time Series Analysis (2015–2020)

- Stable daily average: **~392 calls/day** — no long-term growth trend
- **Peak day: March 02, 2018 — 2,187 calls** (Winter Storm Riley — 5x daily average)
- Two additional spikes visible in 2019 (~1,650 calls)
- **COVID-19 dip** clearly visible in early 2020 (~300 calls/day)
- Minimum day: 114 calls

---

#### 11. Emergency Type Patterns by Hour — Comparative Hourly Analysis

| Category | Peak Hour | Peak Calls |
|----------|-----------|------------|
| EMS | 10AM | 20,127 |
| Traffic | 5PM | 19,661 |
| Fire | 5PM | 6,490 |

- Traffic shows a **double-hump commute pattern** (8AM morning + 5PM evening spike)
- EMS stays elevated from 9AM–6PM — not commute driven
- Fire is flat all day — structurally independent of human movement
- All three categories bottom out simultaneously at **3AM–5AM**

---

## 💡 Key Findings Summary

| Metric | Value |
|--------|-------|
| Total calls analysed | 663,522 |
| Dominant category | EMS — 50.1% every day, every month |
| Busiest day | Friday (102,902) |
| Quietest day | Sunday (78,830 — 20% below weekday avg) |
| Busiest month | January (62,312) |
| Quietest month | September (47,194) |
| Peak hour | 4PM–5PM |
| Quietest hours | 3AM–5AM |
| Best operational downtime window | August–November, Sunday, 3AM–5AM |
| Top township | Lower Merion (55,490) |
| Single busiest day | March 02, 2018 — 2,187 calls (Storm Riley) |
| Most common incident | Traffic: Vehicle Accident (148,372) |
| Daily average | ~392 calls/day |

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.13.9 | Core language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Seaborn | Statistical visualizations |
| Matplotlib | Plot customization |
| Jupyter Notebook | Development environment |

---

## ⚙️ Setup & Usage

```bash
# 1. Clone the repository
git clone https://github.com/hashuno/911-Call-Data-Analysis-.git
cd 911-Call-Data-Analysis-

# 2. Install dependencies
pip install pandas numpy seaborn matplotlib jupyter

# 3. Download the dataset
# Go to https://www.kaggle.com/mchirico/montcoalert
# Download 911.csv and place it inside the Raw_Data/ folder

# 4. Run notebooks in order
jupyter notebook "Data Preparation/Call_Data_Preparation.ipynb"
jupyter notebook "Data Analysis/Analysis_1.ipynb"
jupyter notebook "Data Analysis/Analysis_2.ipynb"
```

> **Important:** The `Raw_Data/911.csv` file is not included in this repo due to
> GitHub's 100MB file size limit. Download it directly from Kaggle and place it
> in the `Raw_Data/` folder before running any notebook.

> **File path:** All notebooks use `'../Raw_Data/911.csv'` — this works from
> any subfolder inside the project.

---

## 👤 Author

**Gopal Singh**
🔗 [GitHub](https://github.com/hashuno)

---

*Dataset — Montgomery County, PA emergency call records (2015–2020) via Kaggle*
