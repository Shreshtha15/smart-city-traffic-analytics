# Smart City Traffic & Urban Mobility Analytics

Chunk-based traffic analysis, congestion classification and an interactive Power BI dashboard, built on the **CityFlow Smart Urban Mobility and Traffic IoT dataset** (Kaggle): 204,000 records, 47 attributes, 100 intersections over 85 days.

## What it does
- **Data validation:** checks missing values, duplicates and domain rules; engineers features (`green_ratio`, `heavy_share`, `speed_ratio`, `has_disruption`).
- **Partitioned processing:** reads the CSV in 50,000-row chunks, filters High/Severe congestion with Optimal IoT health, and combines partial aggregates into global zone, road, hourly and intersection statistics.
- **Intersection ranking:** joins congestion and disruption data and ranks intersections with a disruption index (3 × accidents + construction hours + event hours).
- **Congestion classification:** Logistic Regression vs Random Forest on 4 classes (Low, Moderate, High, Severe), stratified 70:30 split.
- **Power BI dashboard:** four pages built with Power Query and DAX covering congestion, speed, density, environmental indicators and model results.

## Results
| Model | Train accuracy | Test accuracy | Weighted F1 |
|---|---|---|---|
| Logistic Regression | 94.57% | **94.44%** | **0.9423** |
| Random Forest | 93.28% | 93.17% | 0.9290 |

Key findings: congestion follows a strong daily cycle (midday mostly Severe, nights mostly Low). Severe congestion shows about 21× the queue length and about 14× the estimated emissions of Low. The chunked filter found 80,362 high-stress observations with Optimal IoT health.

## Tech stack
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter, Power BI (Power Query, DAX)

## Repository structure
```
notebook/   smart_city_traffic_analysis.ipynb   analysis, chunking, models
dashboard/  smart_city_dashboard.pbix           Power BI report
report/     project_report.pdf                  full project report
```

## Run it
1. Download `smart_city_traffic_mobility.csv` from the CityFlow dataset on Kaggle (not included because of GitHub's file-size limit).
2. Place it next to the notebook and run all cells.

## Authors
Shreshtha Raj and Vansh Arora, MCA, Thapar Institute of Engineering and Technology (MCA203: Big Data Analytics and Business Intelligence)
