# Chicago-Crime-SQL-Data-Analysis
Exploratory data analysis of Chicago crime, public schools, and socioeconomic datasets using SQLite and Python

## Project Overview
This project analyzes three public datasets from the City of Chicago's Data Portal using **SQLite** and **Python** to explore crime patterns, public school performance, and socioeconomic indicators across Chicago community areas.

## Tools & Technologies
- **Python 3** (JupyterLab)
- **SQL / SQLite** (`FinalDB.db`)
- **Libraries:** `pandas`, `sqlite3`, `ipython-sql`, `prettytable`

## Datasets Used
All datasets are sourced from the City of Chicago Data Portal:

1. **Socioeconomic Indicators in Chicago (2008–2012)** — Table: `CENSUS_DATA`  
   https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2

2. **Chicago Public Schools (2011–2012)** — Table: `CHICAGO_PUBLIC_SCHOOLS`  
   https://data.cityofchicago.org/Education/Chicago-Public-Schools-Progress-Report-Cards-2011-/9xs2-f89t

3. **Chicago Crime Data (2001 to present, minus the most recent seven days)** — Table: `CHICAGO_CRIME_DATA`  
   https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-present/ijzp-q8t2

## Files in This Repository
- `Chicago_SQL_Data_Analysis.ipynb` — Main notebook containing environment setup, database creation, data ingestion, and exploratory SQL queries.
- `ChicagoCensusData.csv`, `ChicagoPublicSchools.csv`, `ChicagoCrimeData.csv` — Source CSV files used to populate `FinalDB.db`.

## Key Insights
- **Total crimes recorded:** 533 incidents in the analyzed dataset subset.
- **Highest crime community area:** Austin recorded the highest number of crimes.
- **Lowest per capita income areas (< $11,000):** West Garfield Park (26), South Lawndale (30), Fuller Park (37), and Riverdale (54).
- **Highest hardship index:** Riverdale also had the highest hardship index, highlighting the overlap between low per capita income and broader socioeconomic                                     hardship.
- **Crimes involving minors:** Matching incidents in the crime description include case numbers `HL266884` and `HK238408` *(verify total count in your notebook if                                 additional rows appeared)*.
- **Kidnapping involving a child:** 1 incident recorded (`HN144152` — `CHILD ABDUCTION/STRANGER`).

## How to Run Locally
1. Download or clone this repository.
2. Install the required libraries: pip install pandas ipython-sql prettytable
3. Open `Chicago_SQL_Data_Analysis.ipynb` in JupyterLab or Jupyter Notebook and run all cells. The notebook automatically creates `FinalDB.db` from the CSV files and executes all SQL queries.
