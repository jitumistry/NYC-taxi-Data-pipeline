# NYC Taxi Data Pipeline (Bronze-Silver-Gold)

## 🚀 Overview
This project implements a batch data pipeline using PySpark and Delta Lake following the Medallion Architecture (Bronze, Silver, Gold).

## 🧱 Architecture

Raw CSV → Bronze → Silver → Gold

- **Bronze Layer**: Stores raw data with ingestion timestamp
- **Silver Layer**: Cleans data (removes duplicates, invalid records)
- **Gold Layer**: Aggregated business data (total revenue by location)

## ⚙️ Tech Stack

- PySpark
- Delta Lake
- Databricks

## 🔄 Incremental Load Strategy

- Manual incremental loading (new files added periodically)
- Each load appends new data into Bronze layer
- Silver and Gold layers are recomputed

## 📊 Transformations

- Duplicate removal
- Filtering invalid records
- Aggregation of revenue

## 📁 Project Structure

- notebooks/: Pipeline scripts
- data/: Raw data
- README.md: Documentation

## 🚀 How to Run

1. Load raw CSV into `/Volumes/workspace/raw_data/nyc/`
2. Run Bronze script
3. Run Silver script
4. Run Gold script

## 📌 Future Improvements

- Auto Loader for automatic incremental ingestion
- CDC using MERGE INTO
- Partitioning for performance optimization
