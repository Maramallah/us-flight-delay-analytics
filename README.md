# US Flight Delay Analytics and Prediction

Team project for the Big Data Analytics course (Faculty of Computing and Data Science, Alexandria University).

The project analyses the 2015 US domestic flights dataset (about 5.8 million flights, plus airline and airport reference tables) with Apache Spark and Hadoop, and builds a model that predicts whether a flight will arrive 15 or more minutes late.

## What is in the notebook

1. **Data quality and cleaning (PySpark):** schema inspection, missing-value analysis by flight status, duplicate check, validation of HHMM time fields and delay values, IQR outlier detection, and a cleaned Parquet output.
2. **Feature engineering and EDA:** flight date and departure timestamp, delay flag and delay category, departure period, joins with airlines and airports, Spark SQL analysis of delay by airline and origin city.
3. **Delay propagation:** window functions over each aircraft (lag by tail number) show that 52.9% of flights left late when the aircraft's previous flight was delayed, compared with 10.1% otherwise.
4. **Hadoop MapReduce vs Spark vs Pandas:** the same two jobs (flights per airline, average arrival delay per airline) were run with Hadoop Streaming (WSL2), Pandas, Spark RDD, Spark DataFrame and Spark SQL, with a correctness check and a scalability test on 10%, 25%, 50% and 100% of the data.
5. **Machine learning (Spark MLlib):** StringIndexer, OneHotEncoder, Imputer and VectorAssembler pipeline, class weights for the imbalanced target, Logistic Regression and Random Forest compared with an always-on-time baseline (AUC-ROC, AUC-PR, precision, recall, F1), then an improved model with previous-flight features.

## Tech stack

Python, PySpark (DataFrame, RDD, Spark SQL, MLlib), Hadoop (HDFS, Hadoop Streaming), Pandas, Matplotlib, Seaborn, scikit-learn (curves), Google Colab and WSL2.

## Running it

The notebook detects Google Colab and installs PySpark there. Set the data paths in the "DATA PATHS" cell (Google Drive, local folder or HDFS). The dataset is the public "2015 Flight Delays and Cancellations" data (flights.csv, airlines.csv, airports.csv) and is not included in this repository.
