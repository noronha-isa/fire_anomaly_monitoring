# Near Real-Time Fire Anomaly Monitoring in Pará

## Project objective

Develop a reproducible and optimized geospatial data pipeline to identify municipalities in Pará, Brazil, experiencing anomalous fire activity compared to their historical seasonal patterns.

## Research question

Which municipalities in Pará are experiencing anomalous fire activity compared to their historical seasonal patterns?

## Decision-maker

State environmental monitoring agencies, supporting the prioritization of municipalities for environmental monitoring and enforcement.

## Data sources

- **NASA FIRMS:** VIIRS NOAA-20 active fire detections, including Standard Processing (SP) and Near Real-Time (NRT) products.
- **IBGE:** Municipal Digital Boundaries, 2025 edition, covering all 144 municipalities in Pará.

## Method

Change over time — seasonal anomaly analysis.

Monthly fire detection counts will be compared against municipality-specific historical statistics derived from the corresponding calendar months between 2019 and 2025.

The Z-score will be used as the primary anomaly indicator, complemented by absolute and percentage deviations from the historical mean.

## Implementation steps

1. Develop a parameterized ingestion pipeline for historical and recent fire detections, including validation, error handling, and data provenance. **(Skill 1)**
2. Standardize schemas and coordinate reference systems, and store individual detections in GeoParquet files partitioned by year and month. **(Skills 1 and 2)**
3. Implement a hybrid DuckDB architecture combining external GeoParquet datasets with persistent reference and analytical tables. **(Skill 3)**
4. Perform spatial joins and monthly aggregations using Spatial SQL. **(Skill 3)**
5. Calculate historical baseline statistics and monthly fire anomaly indicators. **(Skill 3)**
6. Benchmark storage efficiency, query performance, and spatial processing against alternative approaches. **(Skill 2)**
7. Generate municipal anomaly maps and publish the reproducible workflow, results, and technical documentation on GitHub. **(Skills 1, 2 and 3)**

## Expected deliverables

- Reusable Python ingestion and transformation pipeline.
- Partitioned GeoParquet dataset.
- DuckDB analytical database and Spatial SQL queries.
- Municipal fire anomaly map for November 2026.
- Reproducible performance benchmarks.
- Public GitHub repository with methodology and technical documentation.

## Future development

Incremental ingestion, automated SP/NRT reconciliation, month-to-date anomaly monitoring, cloud-native storage, workflow orchestration, and interactive dashboards.