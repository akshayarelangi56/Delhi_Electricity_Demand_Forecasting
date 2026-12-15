# Delhi Electricity Demand Forecasting

An electricity demand forecasting project for Delhi that combines historical load data, weather variables, holidays, and solar irradiance. The repository includes a machine-learning notebook, generated prediction CSV files, a React dashboard, and PHP endpoints for loading and querying data.

## Features

- Forecast hourly Delhi electricity demand
- Use temperature, humidity, wind speed, holiday information, and solar irradiance as inputs
- Evaluate predictions with Mean Absolute Error and Root Mean Squared Error
- Identify peak and minimum load values by date
- Visualize demand and prediction trends in a React dashboard
- Import CSV records into MySQL and query daily statistics through PHP

## Project Structure

```text
.
├── DELHI_LOAD_PREDICTOR_FILE.ipynb  # Data preparation, model training, and prediction
├── final.csv                        # Main 15-minute interval dataset with electricity demand
├── gani.csv                         # Small weather and holiday sample dataset
├── testDataLSTM.csv                 # Dataset used by PHP import scripts
├── roja_rf_predictions_with_lags.csv
├── new_rf_predictions_from_pickle (1).csv
├── src/                             # React dashboard source code
├── backend/                         # PHP API and MySQL import/query scripts
├── public/                          # React public assets
├── package.json                     # React dependencies and scripts
└── README.md
```

## Dataset

The main dataset is stored in `final.csv`. It contains 15-minute observations with the following columns:

| Column | Description |
|---|---|
| `date` | Observation date |
| `time` | Observation time |
| `temperature` | Temperature |
| `humidity` | Relative humidity |
| `wind speed` | Wind speed |
| `holiday` | Holiday indicator |
| `solar` | Solar irradiance value |
| `delhi` | Delhi electricity demand |

The prediction outputs are also stored as CSV files. For example, `roja_rf_predictions_with_lags.csv` contains a timestamp and predicted demand value.

## Machine Learning

The notebook `DELHI_LOAD_PREDICTOR_FILE.ipynb` uses:

- Pandas and NumPy for data loading and feature preparation
- Min-Max scaling
- Random Forest Regression with 100 estimators
- A chronological 80/20 train-test split
- Lagged values and a rolling average as time-series features
- Mean Absolute Error and Root Mean Squared Error for evaluation
- Joblib and Pickle for saving trained models

Run the notebook with Jupyter Notebook or JupyterLab after placing the required CSV files in the same working directory:

```bash
jupyter notebook DELHI_LOAD_PREDICTOR_FILE.ipynb
```

## React Dashboard

The frontend uses React 18, Material UI, ApexCharts, Axios, and Framer Motion.

### Install dependencies

```bash
npm install
```

### Start the dashboard

```bash
npm start
```

The application is served by Create React App, typically at `http://localhost:3000`.

## PHP and MySQL Backend

The PHP scripts in `backend/` can connect a MySQL database to the dashboard. The current scripts expect a local MySQL setup and use database names such as `demand_data` and `first`.

Example setup:

1. Install PHP and MySQL or use XAMPP.
2. Create a MySQL database for the demand data.
3. Create tables using the column names expected by `backend/datasets.php` and `backend/date.php`.
4. Import `testDataLSTM.csv` or `final.csv` into the database.
5. Place the `backend` directory in the appropriate web-server directory, such as XAMPP's `htdocs/project2/backend`.
6. Update database credentials and local file paths in the PHP scripts if needed.

The React date selector calls a PHP endpoint at:

```text
http://localhost/project2/backend/date.php
```

The endpoint reads the selected date and returns matching records to the dashboard table.

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Random Forest Regression
- Matplotlib and Seaborn
- React.js
- ApexCharts
- PHP
- MySQL
- XAMPP-compatible local server setup

## Notes

- The PHP configuration contains environment-specific MySQL credentials and file paths; update them for your local setup.
- The dashboard is designed for local development and may require CORS, database schema, and endpoint URL adjustments when deployed.
