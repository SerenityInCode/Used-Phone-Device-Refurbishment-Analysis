# Used Device Refurbishment Analysis
 
## Problem Statement
Which used phones and tablets keep enough of their value to be worth refurbishing and reselling, rather than being replaced with new ones?
 
Every device that is refurbished and reused means one less new device needs to be made, and less raw material needs to be extracted. This project uses data to look at which devices are good candidates for reuse.
 
## Data
[Used Phones & Tablets Pricing dataset](https://www.kaggle.com/datasets/ahsan81/used-handheld-device-data) (Kaggle): 3,454 devices with 15 columns, including brand, operating system, screen size, camera, memory, RAM, battery, weight, release year, days used, and new and used price.
 
The prices in the dataset are log-transformed. I confirmed this by converting values back with `exp()` and checking they gave realistic device prices. The currency is not stated, so prices are treated as relative values.
 
## Methodology
 
**1. Data preparation** (`01_data_preparation.ipynb`)
- Loaded the CSV and explored it with SQL using DuckDB (column types, summary statistics, missing values)
- Found missing values in 6 columns. Rear camera had the most (179); the others had only 2–7 each
- The rear camera gaps were spread across 15 brands, but Infinix had no rear camera data at all and Realme was 88% missing
- Filled missing values with the median for each brand, falling back to the overall median where a brand had no data. No rows were dropped
- Created new columns: `age_years`, `used_price`, `new_price` and `value_retained` (used price ÷ new price)
 
**2. Analysis** (`02_analysis_and_model.ipynb`)
- Plotted value retained against device age
 
## Early findings
- On average, devices keep **45%** of their original value (median 43%), ranging from 9% to 98%
- No device sells for more than its new price
- Age is only weakly related to value retained (correlation **−0.195**). Older devices tend to keep slightly less value, but age alone does not explain much, so specs and brand are likely to matter more
 
## Next steps
- Compare value retained by brand, 5G support, and phones vs tablets
- Build a model to predict used price from device specs and age
- Classify devices as "refurbish and resell" or "recycle for materials" using a value retained threshold
- Build a Power BI dashboard to present the results
 
## Tech
Python · SQL (DuckDB) · pandas · NumPy · Matplotlib · Jupyter
 
## How to run
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Then open the notebooks in order (`01_data_preparation.ipynb`, then `02_analysis_and_model.ipynb`).
 
