
# Predicting NYC Yellow Taxi Demand Across Time and Location

## Project Information

- Author: Shahab Shakib
- Course: Applied Data Science
- Project Option: Applied Data Science Project
- Project Type: Individual Project

## Project Overview

The main question of this project is how accurately historical NYC Yellow Taxi pickup patterns can predict the number of pickups in each taxi zone one hour in advance.

I examined temporal and geographic demand patterns, compared historical forecasting baselines with two predictive models, and investigated where forecasting errors were larger.

## Dataset

I used NYC Yellow Taxi trip records from January, February, and March 2026.

The original dataset contains 11,077,206 trip records. After data preparation, I created an hourly demand dataset containing 561,340 zone-hour observations.

Data source:

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Taxi Zone Lookup Table:

https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

## Methods

I compared six forecasting methods:

- Previous Hour
- Same Hour Previous Day
- Same Hour Previous Week
- Historical Average
- Linear Regression
- Random Forest

I used January and February for training and March for testing. All six methods were evaluated on the same 192,400 March zone-hour observations using MAE and RMSE.

## Results

| Model | MAE | RMSE |
|---|---:|---:|
| Random Forest | 3.9357 | 11.3606 |
| Historical Average | 4.2906 | 13.2834 |
| Linear Regression | 4.5127 | 12.3173 |
| Same Hour Previous Week | 5.1409 | 16.6585 |
| Previous Hour | 5.7648 | 17.0046 |
| Same Hour Previous Day | 7.0820 | 24.9749 |

Random Forest performed best overall, reducing MAE by 8.27% and RMSE by approximately 14.47% compared with the historical-average baseline.

However, the historical-average baseline performed better in low- and medium-demand zones. This shows that the improvement was not consistent across all demand conditions.

## Reproducibility

The project was developed using Python 3.14.3 and Jupyter Notebook in Visual Studio Code.

### 1. Download the data

Download the following files from the NYC TLC website and place them in a folder named `data` inside the project directory:

- yellow_tripdata_2026-01.parquet
- yellow_tripdata_2026-02.parquet
- yellow_tripdata_2026-03.parquet
- taxi_zone_lookup.csv

The data files are not included in this repository.

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Run the notebook

Open `NYC_Yellow_Taxi_Demand_Forecasting.ipynb` in Visual Studio Code with the Jupyter extension installed.

Select the Python environment containing the required packages and run all cells sequentially.

## Limitations

- Only three months of data were used.
- External variables such as weather and public events were not explicitly included.
- Recorded pickups represent observed Yellow Taxi demand rather than total transportation demand.
- Forecasting performance varies across locations and demand levels.

Further methodological details, findings, limitations, and the AI Use Statement are included in the notebook.
