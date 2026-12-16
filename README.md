# Flights Data Warehouse (US, 2015)

Data warehouse built in Databricks on the [2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) dataset (~5.8M flights, 14 airlines, 322 airports). Final project for the Data Warehousing course at AGH University of Krakow.

**Stack:** Databricks (Free Edition, serverless), Unity Catalog, Delta Lake, Spark SQL, PySpark, Databricks Jobs

## Architecture

Medallion architecture with three layers:

| Layer | Schema | Content |
|---|---|---|
| Bronze | `flights_bronze` | raw CSV data loaded with `COPY INTO`, plus `_source_file` and `_ingest_ts` |
| Silver | `flights_silver` | cleaned flights, rejected rows, dimensions (SCD) |
| Gold | `flights_gold` | fact tables and analytical views |

![Data flow](docs/workflow.png)

## Data model

Star schema with two fact tables:

- `FactFlights`: one row per flight
- `AggFlightsDaily`: daily aggregate per date, airline and origin airport

Dimensions:

| Dimension | SCD type |
|---|---|
| `DimAirline` | Type 2 (name) |
| `DimAirport` | Type 2 (name, city, state), Type 1 (country, coordinates) |
| `DimDate`, `DimTime`, `DimCancellationReason` | Type 0 |

`DimAirport` and `DimTime` are role-playing dimensions (origin/destination, departure/arrival). Unresolved values point to an unknown member with key `-1`. Fact rows are linked to the dimension version that was valid on the flight date.

![ERD](docs/erd.png)

## Data quality

- types cast with `try_cast`, so an invalid value becomes `NULL` instead of failing the job
- invalid rows go to `flights_silver.flights_rejected` with a reject reason
- deduplication on a natural flight key
- in October 2015 airports are numeric IDs instead of IATA codes; they are mapped using the same scheduled flights from other months (99.96% of October flights resolved)
- 31 automated tests in `50_tests`; results are logged to `flights_gold.test_history`

## Incremental loading

`flights.csv` is split into 12 monthly files to simulate separate deliveries. `02_deliver_data` copies the next months to the landing zone (job parameter `months_to_load`).

- bronze: `COPY INTO` loads each file only once
- silver/gold: watermarks in `flights_silver.etl_control`, changes applied with `MERGE`

## How to run

### 1. Setup (once, manually)

1. Import the notebooks from `notebooks/` into the workspace.
2. Run `00_setup`. It creates the schemas and the volume `/Volumes/workspace/flights_bronze/files`.
3. Download the dataset from Kaggle and upload `flights.csv`, `airlines.csv` and `airports.csv` to `/Volumes/workspace/flights_bronze/files/source/`.
4. Run `01_split_files` to split `flights.csv` into monthly files.

### 2. Job

Create a job with a parameter `months_to_load` (e.g. `1`) and the following tasks:

| Stage | Notebooks |
|---|---|
| Delivery | `02_deliver_data` |
| Bronze | `10_bronze_flights`, `11_bronze_airlines`, `12_bronze_airports` |
| Silver: dimensions | `20_silver_DimAirline`, `21_silver_DimAirport`, `22_silver_DimDate`, `23_silver_DimTime`, `24_silver_DimCancellationReason` |
| Silver: flights | `25_silver_airport_code_map` -> `26_silver_flights` |
| Gold | `30_gold_FactFlights` -> `31_gold_AggFlightsDaily` -> `32_gold_views` |
| Tests | `50_tests` |

Bronze notebooks and silver dimensions can run in parallel. Each job run loads the next batch of months; `months_to_load = 12` loads the whole year.

### 3. Reports and SCD test (manually)

- `40_reports`: charts (on-time rate by day, airline and day of week, airport delays, delay causes, delays by hour, most delayed routes)
- `51_scd_test`: delivers changed airport and airline files; after a job run with `months_to_load = 0` it checks that the dimensions keep history correctly

## Results (full year)

- 5,819,079 rows in bronze, 5,819,078 flights in silver (1 duplicate removed)
- 81.4% of flights on time
- most punctual airline: Hawaiian Airlines (88.7%), least punctual: Spirit Airlines (70.3%)
- average departure delay grows during the day, from ~2 min in the early morning to ~15 min in the evening
