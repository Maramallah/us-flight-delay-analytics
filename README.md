# US Flight Delay Analytics and Prediction

An end-to-end big data project on 5.8 million US domestic flights. It cleans and analyses the data with PySpark, compares five ways of running the same aggregation (Hadoop MapReduce, Pandas, Spark RDD, Spark DataFrame and Spark SQL), and trains Spark MLlib models that predict whether a flight will arrive 15 or more minutes late.

**Stack:** Python · PySpark (DataFrame, RDD, Spark SQL, MLlib) · Hadoop (HDFS, Hadoop Streaming) · Pandas · Matplotlib · Seaborn

## Key findings

- **Delays spread from flight to flight.** When an aircraft's previous flight was delayed, 52.9% of its next flights left late, compared with 10.1% otherwise.
- **Airlines differ widely.** Spirit had the highest average arrival delay (14.47 min) and Alaska the lowest (-0.98 min, slightly early).
- **The schedule alone is not enough.** Models that only know the airline, airports and time reach an AUC-ROC of about 0.64, so the project adds features about the aircraft's previous flight.
- **A combiner removes almost all shuffle traffic.** In the MapReduce count job it reduced 5.8 million map outputs to 68 records.

## Pipeline

```mermaid
flowchart LR
    A[Raw CSV files] --> B[Validation and cleaning]
    B --> C[(Parquet)]
    C --> D[Feature engineering]
    D --> E[Spark SQL analysis]
    D --> F[Delay propagation]
    F --> G[MLlib models]
    D --> G
    A --> H[MapReduce, Pandas and Spark benchmark]
```

### 1. Data quality
Checks missing values by flight status, duplicates, HHMM time fields, negative durations and IQR outliers. The checked data is stored as Parquet.

### 2. Analysis
Builds delay flags, delay categories and departure periods, joins airline and airport data, and ranks delays by airline and origin city with Spark SQL.

### 3. Delay propagation
Uses window functions partitioned by aircraft tail number to link each flight to the one before it, and checks that the two flights really connect at the same airport.

### 4. Processing benchmark
Runs two jobs (flights per airline and average arrival delay per airline) with all five approaches. Results are checked against each other, and Pandas and Spark are also timed on 10%, 25%, 50% and 100% of the data.

### 5. Delay prediction
- Pipeline: `StringIndexer`, `OneHotEncoder`, `Imputer`, `VectorAssembler`
- Models: Logistic Regression and Random Forest, compared with an always-on-time baseline
- Class weights, because only about 18.6% of flights are delayed
- Metrics: AUC-ROC, AUC-PR, precision, recall and F1
- No data leakage: actual departure and arrival values of the predicted flight are excluded

The improved models use the previous flight's delay, which is known only once the incoming aircraft lands. They therefore predict delays shortly before departure, not days ahead.

## Getting started

1. Download the public [2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays) dataset: `flights.csv`, `airlines.csv` and `airports.csv`.
2. Open `flight_delay_analytics.ipynb` in Google Colab or Jupyter. On Colab, the notebook installs PySpark for you.
3. Set your file locations in the **DATA PATHS** cell (Google Drive, a local folder or HDFS).
4. Run the cells in order.

The Hadoop jobs were run in pseudo-distributed mode on WSL2. Their code, commands and results are documented in the notebook, so Hadoop is not needed to run the rest.

## Repository

| File | Description |
|---|---|
| `flight_delay_analytics.ipynb` | Full analysis, benchmark and models |

Built as a team project.
