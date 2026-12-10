# Near Real-Time Fire Anomaly Monitoring in Pará, Brazil

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Overview

This project develops a reproducible geospatial data engineering pipeline to identify municipalities in Pará, Brazil, experiencing anomalous fire activity compared to their historical seasonal patterns.

The project combines satellite-based active fire detections, administrative boundaries, cloud-native geospatial data formats, and spatial database queries to support environmental monitoring and decision-making.

## Project Question

Which municipalities in Pará are experiencing anomalous fire activity compared to their historical seasonal patterns?

## Exploratory Data Assessment

![Exploratory fire detection map](outputs/maps/exploratory_fire_map.png)

The preliminary visualization compares VIIRS NOAA-20 fire detections from November 1–5, 2025 (Standard Processing), and November 1–5, 2026 (Near Real-Time), alongside municipal boundaries from IBGE.

These samples are intended for data exploration and validation. They have not yet been filtered to municipal boundaries and do not represent calculated fire anomalies.

## Technical Objectives

The project focuses on three core geospatial data engineering competencies:

- Building reproducible geospatial data processing pipelines.
- Optimizing geospatial data processing, storage, and access.
- Storing and querying geospatial data using analytical databases and Spatial SQL.

## Data Sources

| Dataset | Provider | Format | Access |
|---|---|---|---|
| VIIRS NOAA-20 Active Fire Detections (SP/NRT) | NASA FIRMS | CSV | REST API |
| Municipal Digital Boundaries (2025) | IBGE | Shapefile | HTTP download |

### NASA FIRMS

- Sensor: VIIRS
- Satellite: NOAA-20
- Nominal spatial resolution: 375 m
- Historical baseline: 2019–2025
- Monitoring period: 2026 onwards
- Data policy: NASA Earthdata open data policy and FIRMS attribution guidelines.

Source: https://firms.modaps.eosdis.nasa.gov/

### IBGE

- Dataset: Municipal Digital Boundaries
- Edition: 2025
- Geographic coverage: Pará, Brazil
- Number of municipalities: 144
- Original CRS: EPSG:4674
- Processing CRS: EPSG:4326
- Data policy: Publicly available government data; product-specific licence to be confirmed.

Source: https://www.ibge.gov.br/geociencias/organizacao-do-territorio/malhas-territoriais/15774-malhas.html

## System Architecture

The planned pipeline follows a layered data architecture inspired by the Bronze/Silver/Gold model.

```mermaid
flowchart TD
    A[NASA FIRMS API] --> C[Python Ingestion]
    B[IBGE Boundaries] --> C
    C --> D[Bronze - Raw Data]
    D --> E[Validation and Standardization]
    E --> F[Silver - Partitioned GeoParquet]
    F --> G[DuckDB Spatial]
    G --> H[Spatial Joins and Monthly Aggregations]
    H --> I[Gold - Analytical Tables]
    I --> J[Fire Anomaly Indicators]
    I --> K[Maps and Visualizations]
    F --> L[Performance Benchmarks]
    G --> L
```

The architecture is designed to support reproducible historical ingestion and future incremental updates.

## Analytical Methodology

Fire detections will be aggregated by municipality, year, and month using Spatial SQL.

Municipality-specific historical statistics will be calculated for each calendar month using the 2019–2025 reference period.

The primary anomaly indicator will be the Z-score, complemented by absolute and percentage deviations from the historical mean.

The initial implementation will focus on complete calendar months, with November 2026 as the first monitoring period.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Pipeline development |
| Requests | API and HTTP data acquisition |
| Pandas | Tabular transformation |
| GeoPandas | Spatial transformation and validation |
| PyArrow | Columnar data serialization |
| GeoParquet | Optimized geospatial storage |
| DuckDB | Analytical database |
| DuckDB Spatial | Spatial SQL and geospatial processing |
| Matplotlib | Cartographic visualization |
| Git and GitHub | Version control and publication |
| Conda | Environment management |

GeoParquet storage and DuckDB integration are planned components currently awaiting implementation.

## Preliminary Results

Initial data exploration and validation have been completed.

| Metric | Result |
|---|---:|
| NRT sample records | 13,673 |
| SP sample records | 4,366 |
| Municipal boundaries | 144 |
| Valid geometries in both fire samples | 100% |
| Valid municipal geometries | 100% |
| Original NRT DataFrame memory usage | 6.317 MiB |
| Optimized NRT DataFrame memory usage | 1.578 MiB |
| NRT DataFrame memory reduction | 75.02% |

Memory optimization was achieved through data type standardization, categorical encoding, and numeric downcasting while preserving all records.

This result refers to DataFrame memory usage, not peak process memory or storage size.

## Planned Performance Benchmarks

- DataFrame memory optimization.
- CSV versus Parquet and GeoParquet storage efficiency.
- Single-file versus annual and monthly partitioned storage.
- GeoPandas versus DuckDB Spatial processing performance.

## Repository Structure

```text
.
├── data/              # Local datasets (not versioned)
├── notebooks/         # Data exploration and experiments
├── src/               # Reusable Python modules
├── sql/               # Spatial and analytical SQL
├── tests/             # Automated validation
├── benchmarks/        # Performance experiments
├── docs/              # Methodology and architecture
├── outputs/           # Maps, figures and results
├── .env.example       # Environment variable template
├── environment.yml    # Conda environment definition
└── README.md
```

The repository structure will be progressively populated during development.

## Environment Setup

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate fire-monitoring
```

Create a local `.env` file using `.env.example` as a template and provide a valid NASA FIRMS MAP_KEY.

Raw datasets and API credentials are not distributed within this repository.

Detailed pipeline execution instructions will be added as the implementation progresses.

## Methodological Limitations

- Active fire detections represent satellite-observed thermal anomalies, not individual fire events or burned area.
- Standard Processing and Near Real-Time products may exhibit differences due to their processing characteristics.
- NRT-derived anomaly results will be considered provisional.
- Municipal boundaries from 2025 will be used consistently across the historical and monitoring periods.
- The historical baseline contains seven annual observations per calendar month. Z-scores will be interpreted as descriptive anomaly indicators rather than formal significance tests.

## Technical Documentation

- [Project Plan](docs/project_plan.md)
- [System Architecture and Technical Decisions](docs/architecture.md)

## Development Roadmap

- [x] Project definition and data source selection
- [x] API exploration and sample acquisition
- [x] SP/NRT schema harmonization
- [x] Preliminary memory optimization
- [x] Spatial data validation
- [x] Statistical methodology and architecture design
- [ ] Historical data ingestion pipeline
- [ ] Partitioned GeoParquet storage
- [ ] DuckDB and Spatial SQL implementation
- [ ] Historical baseline calculation
- [ ] Monthly fire anomaly analysis
- [ ] Performance benchmarks
- [ ] Final maps and results

## Future Development

Incremental ingestion, automated SP/NRT reconciliation, month-to-date anomaly monitoring, cloud object storage, workflow orchestration, and interactive dashboards.

## Project Context

Developed as part of The Next Move Challenge, with a focus on advancing from GIS specialization towards geospatial data engineering.