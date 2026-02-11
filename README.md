# Data Engineer Assignment

## Problem Statement

Build an **ETL Pipeline** that ingests raw data, transforms it through bronze/silver/gold layers, and makes it queryable for analytics.

AtomicAds processes data from multiple advertising platforms. Raw data arrives in various formats, needs cleaning, normalization, and aggregation for dashboards.

---

## Requirements

### Core Features

1. **Bronze Layer (Raw Ingestion)**
   - Fetch data from a public API (see Data Sources)
   - Store raw data exactly as received
   - Add ingestion metadata (timestamp, source, batch_id)
   - Idempotent ingestion (re-running doesn't duplicate)

2. **Silver Layer (Cleaned)**
   - Data validation and quality checks
   - Handle nulls, duplicates, invalid values
   - Normalize data types
   - Add data quality flags

3. **Gold Layer (Aggregated)**
   - Pre-compute common aggregations
   - Daily/weekly/monthly rollups (if temporal data)
   - Dimension tables for categorical data
   - Fact tables for metrics

4. **Query Interface**
   - SQL interface to query all layers
   - OR REST API exposing key aggregations

### Data Quality Requirements

- Detect and flag nulls
- Identify duplicates
- Validate data types
- Track row counts through pipeline

---

## Tech Stack

| Requirement | Specification |
|-------------|---------------|
| Language | Python 3.10+ or Go |
| Processing | Pandas, Polars, DuckDB, or similar |
| Storage | SQLite, DuckDB, or Parquet files |
| Orchestration | Simple script or basic DAG (optional) |

---

## Data Sources

Use ONE of these APIs:

### Option 1: DummyJSON Products (Recommended)
```
GET https://dummyjson.com/products?limit=100
```
- Products with: id, title, price, rating, stock, category, brand
- Docs: https://dummyjson.com/docs/products

### Option 2: CoinGecko
```
GET https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd&per_page=100
```
- Crypto market data
- Docs: https://www.coingecko.com/en/api/documentation

### Option 3: Open-Meteo (Historical Weather)
```
GET https://archive-api.open-meteo.com/v1/archive?latitude=52.52&longitude=13.41&start_date=2024-01-01&end_date=2024-01-31&hourly=temperature_2m
```
- Time-series weather data
- Docs: https://open-meteo.com/en/docs

---

## Expected Data Model

### Bronze
- Raw data as-is from API
- Added: `_ingested_at`, `_source`, `_batch_id`

### Silver
- Cleaned, typed data
- Added: `_is_valid`, `_quality_flags`
- Nulls handled, duplicates removed

### Gold
Examples (adapt to your data source):
- `agg_by_category`: Count, avg_price, total_stock per category
- `agg_by_brand`: Count, avg_rating per brand
- `summary_stats`: Overall metrics

---

## Evaluation Criteria

| Criteria | Weight | What We Look For |
|----------|--------|------------------|
| Pipeline Architecture | 25% | Clear Bronze/Silver/Gold separation, idempotency |
| Data Quality | 20% | Validation, null handling, deduplication, flags |
| Transformation Logic | 20% | Correct aggregations, proper joins |
| Code Organization | 15% | Modular code, reusable functions, configuration |
| Query Performance | 10% | Appropriate indexing, efficient queries |
| Documentation | 10% | Data dictionary, lineage, README |

---

## Submission Checklist

- [ ] Pipeline runs end-to-end
- [ ] All three layers populated
- [ ] README with:
  - [ ] Architecture diagram
  - [ ] Data model documentation
  - [ ] How to run the pipeline
  - [ ] Data quality checks explained
  - [ ] Sample queries
- [ ] (Bonus) Data lineage diagram
- [ ] (Bonus) Tests for transformations

---

## What We're Looking For

**Medallion Architecture**
- Clear separation between layers
- Each layer serves a purpose
- Data flows in one direction

**Idempotency**
- Re-running pipeline doesn't break things
- Proper handling of incremental data

**Data Quality**
- Explicit validation rules
- Quality metrics tracked
- Bad data quarantined or flagged

**Schema Design**
- Appropriate normalization
- Proper data types
- Useful indexes

---

## What to Avoid

- No separation between raw/cleaned/aggregated
- Ignoring data quality issues
- Non-idempotent operations
- Over-engineering (Spark for tiny data)
- No documentation of data model

---

## Bonus Points

- Incremental/delta processing
- Data lineage tracking
- Automated quality tests (Great Expectations or similar)
- Slowly Changing Dimensions (SCD Type 2)
- Partitioning strategy
- Query optimization (materialized views)
- Orchestration with retry logic
- Visualization of data quality metrics

---

## Sample Verification Queries

Your gold layer should support queries like:

```sql
-- Aggregation by category
SELECT category, COUNT(*), AVG(price), SUM(stock)
FROM gold_agg_by_category;

-- Top performers
SELECT * FROM gold_summary 
ORDER BY total_value DESC LIMIT 10;

-- Quality metrics
SELECT COUNT(*) as total,
       SUM(CASE WHEN _is_valid THEN 1 ELSE 0 END) as valid,
       SUM(CASE WHEN NOT _is_valid THEN 1 ELSE 0 END) as invalid
FROM silver_products;
```

---

## Time Expectation

This assignment is designed to take **3-4 hours**.

Focus on data quality and architecture over feature completeness.

---

Good luck! We're excited to see your approach.
