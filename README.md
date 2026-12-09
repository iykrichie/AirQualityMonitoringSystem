# Lagos Air Quality Monitoring System

A Python desktop app for exploring hourly air-quality readings for Lagos. It pulls the data from a cloud Cassandra database (DataStax Astra DB), falls back to a local CSV if the database can't be reached, and lets you chart any pollutant or weather variable by year through a Tkinter interface.

## Features

- **Cloud data source with a fallback:** reads the `lagairdf` table from Astra DB through the Cassandra driver. If the connection fails, it loads the bundled [`lagairdf.csv`](lagairdf.csv) instead, so the app works offline.
- **Interactive charts:** choose a year, a variable and a chart type (time series, scatter or box plot) and redraw on demand.
- **Summary statistics:** shows count, mean, standard deviation, min/max and quartiles for the selected variable and year.

## Data

Hourly measurements with a start and end timestamp per reading:

| Group | Variables |
| :--- | :--- |
| Particulates | `PM2.5`, `PM10` |
| Gases | `NO`, `NO2`, `Nox`, `NH3`, `SO2`, `CO`, `Ozone` |
| Volatile organics | `Benzene`, `Toluene`, `Xylene` |
| Weather | `Temp`, `RH` (humidity), `WS`/`WD` (wind speed and direction), `SR` (solar radiation), `BP` (pressure), `VWS`, `RF` (rainfall), `AT` |

- [`lagairdf.csv`](lagairdf.csv): the cleaned dataset the app uses.
- [`Lag_Air_Data.csv`](Lag_Air_Data.csv): the raw source extract, starting in 2016.

## Run it

```bash
pip install -r requirements.txt     # Tkinter ships with most Python installs
python lag_air_monitor.py
```

Without database credentials, the app prints a connection error and continues with the local CSV.

### Optional: connect to your own Astra DB

1. Create an Astra DB database with a keyspace `dcbdms_keyspace` and load the data into a table `lagairdf`.
2. Download the database's secure connect bundle as `secure-connect-dcbdms-lag.zip`.
3. Generate an application token and save it as `DCBDMS_LAG-token.json` with the fields `clientId`, `secret` and `token`.

Both files are git-ignored. Never commit them.

## Project structure

```text
├── lag_air_monitor.py                 # The app: data loading, Tkinter GUI, plotting
├── lag_air_monitor.ipynb              # Notebook version of the app
├── lago air monitoring system.ipynb   # Annotated walkthrough of the GUI code
├── lagairdf.csv / Lag_Air_Data.csv    # Cleaned and raw data
└── requirements.txt
```

## Stack

Python · pandas · Matplotlib · Tkinter · Apache Cassandra (DataStax Astra DB)
