# System Architecture

## 1. Architecture Overview

The project follows a layered geospatial data architecture designed to support reproducibility, efficient data access, analytical processing, and future incremental updates.

The initial implementation operates locally, without requiring distributed computing or cloud infrastructure.

```mermaid
flowchart TD
    A[NASA FIRMS API] --> C[Ingestion Pipeline]
    B[IBGE HTTP Download] --> C
    C --> D[Bronze - Raw Data]
    C --> M[Ingestion Manifest]
    D --> E[Validation and Standardization]
    E --> F[Silver - GeoParquet]
    F --> G[DuckDB Spatial]
    M --> G
    G --> H[Spatial Joins]
    H --> I[Monthly Aggregations]
    I --> J[Historical Baseline]
    I --> K[Anomaly Calculation]
    J --> K
    K --> L[Gold - Analytical Products]
    L --> N[Maps and Reports]
    F --> O[Performance Benchmarks]
    G --> O
```

## 2. Data Architecture

### Bronze — Raw Layer

Preserves datasets as provided by their original sources.

- Original FIRMS CSV responses.
- Original IBGE compressed shapefiles.
- Acquisition metadata and provenance.
- File integrity information.

Location: `data/raw/`

### Silver — Processed Layer

Contains standardized, validated, and optimized geospatial datasets.

- Harmonized SP and NRT schemas.
- Standardized data types.
- Point geometries derived from longitude and latitude.
- Municipal boundaries with standardized identifiers.
- Common coordinate reference system: EPSG:4326.
- GeoParquet storage.

Location: `data/processed/`

### Gold — Analytical Layer

Contains analytical results derived from validated datasets.

- Monthly municipal fire detection counts.
- Historical baseline statistics.
- Monthly anomaly indicators.
- Anomaly classifications.
- Data quality and completeness flags.

DuckDB will serve as the primary analytical data store. External analytical files will be treated as derived exports.

## 3. Ingestion Strategy

The FIRMS ingestion pipeline will retrieve data in temporal batches using a bounding box dynamically derived from the IBGE municipal boundaries.

The ingestion process will include:

- Parameterized spatial and temporal queries.
- Product availability checks.
- SP/NRT source selection.
- API rate-limit handling.
- Retry mechanisms.
- Response validation.
- File integrity checks.
- Idempotent execution.
- Ingestion logging.

### Ingestion Manifest

The ingestion manifest will track the following information:

| Field | Description |
|---|---|
| batch_id | Unique ingestion batch identifier |
| source | FIRMS product identifier |
| start_date | Requested start date |
| end_date | Requested end date |
| bbox | Requested geographic extent |
| downloaded_at | Acquisition timestamp |
| status | Ingestion status |
| record_count | Number of returned records |
| file_path | Raw file location |
| file_size_bytes | Raw file size |
| checksum | File integrity identifier |
| error_message | Failure description |

The manifest will support data completeness assessment, failure recovery, and reproducibility.

## 4. Storage Strategy

Individual fire detections will be stored in GeoParquet using Hive-style temporal partitioning.

```text
data/processed/
├── fire_detections/
│   ├── year=2019/
│   │   ├── month=01/
│   │   │   └── data.parquet
│   │   ├── month=02/
│   │   └── ...
│   ├── year=2020/
│   └── ...
└── municipalities/
    └── municipalities.parquet
```

Partitioning by year and month is aligned with the expected analytical query patterns.

The storage design aims to enable:

- Partition pruning.
- Projection pushdown.
- Predicate pushdown.
- Columnar compression.
- Selective partition updates.
- Future month-to-date monitoring.

The effectiveness of these optimizations will be evaluated empirically.

## 5. Database Architecture

A hybrid DuckDB architecture will combine external GeoParquet datasets with persistent database tables.

The database will contain three logical schemas:

| Schema | Responsibility |
|---|---|
| metadata | Ingestion control and data provenance |
| spatial | Spatial reference datasets and external data access |
| analytics | Aggregated observations and analytical indicators |

### Planned database objects

| Object | Type |
|---|---|
| metadata.ingestion_manifest | Table |
| spatial.municipalities | Table |
| spatial.fire_detections | View |
| spatial.fire_municipality | View |
| analytics.monthly_fire_counts | Table |
| analytics.historical_baseline | Table |
| analytics.monthly_anomalies | Table |

Fire detections will remain in external GeoParquet files, avoiding unnecessary duplication within the database.

## 6. Spatial Processing

Municipal identifiers will be assigned to individual fire detections through point-in-polygon operations using DuckDB Spatial.

Spatial processing will include:

- Coordinate reference system validation.
- Spatial join execution.
- Identification of unmatched detections.
- Verification of multiple municipal matches.
- Explicit handling of boundary cases.
- Monthly aggregation by municipality.

The spatial predicate and boundary assignment rules will be validated during implementation.

## 7. Analytical Processing

The historical reference period covers 2019–2025.

Monthly fire detection counts will be compared against municipality-specific statistics for the corresponding calendar month.

The analytical outputs will include:

- Observed fire detection count.
- Historical mean and standard deviation.
- Historical median, minimum, and maximum.
- Number of valid historical observations.
- Z-score.
- Absolute anomaly.
- Percentage anomaly.
- Anomaly classification.
- Processing type and data completeness status.

Missing acquisition periods will not be interpreted as zero fire activity.

Z-scores will remain undefined when the historical standard deviation is zero. These cases will receive explicit classifications.

NRT-derived results will be flagged as provisional.

## 8. Performance Benchmarking

Four benchmark categories will evaluate the architectural decisions.

| ID | Benchmark | Metrics |
|---|---|---|
| B1 | Schema and data type optimization | DataFrame memory usage |
| B2 | CSV, Parquet, and GeoParquet storage | File size |
| B3 | Single-file, annual, and monthly partitioned storage | Query time and partition pruning |
| B4 | GeoPandas versus DuckDB Spatial | Processing time and result equivalence |

Benchmark conditions will document software versions, hardware, dataset characteristics, execution repetitions, cache conditions, and parallelism settings.

## 9. Architecture Decision Records

| ID | Decision | Rationale |
|---|---|---|
| ADR-001 | VIIRS NOAA-20 | Consistent satellite platform and sensor |
| ADR-002 | 2019–2025 baseline | Seven complete historical calendar years |
| ADR-003 | Fixed IBGE 2025 boundaries | Consistent territorial reference |
| ADR-004 | Z-score | Accounts for historical variability |
| ADR-005 | Monthly aggregation | Seasonal comparability and manageable MVP complexity |
| ADR-006 | SP priority and provisional NRT | Data provenance and prevention of double counting |
| ADR-007 | Bronze/Silver/Gold layers | Separation of processing responsibilities |
| ADR-008 | GeoParquet storage | Columnar geospatial interoperability |
| ADR-009 | Year/month partitioning | Alignment with expected query patterns |
| ADR-010 | Hybrid DuckDB architecture | Selective persistence and reduced data duplication |
| ADR-011 | Spatial SQL | Database-native spatial processing |
| ADR-012 | Controlled benchmarks | Empirical evaluation of optimization strategies |

## 10. Security and Reproducibility

- API credentials are stored in local environment variables.
- Raw datasets and local databases are excluded from version control.
- A public `.env.example` documents required configuration variables.
- Conda dependencies are documented in `environment.yml`.
- Code, SQL, documentation, tests, and selected outputs are versioned using Git.

## 11. Open Technical Questions

- Actual historical dataset volume and partition sizes.
- API throughput and batch acquisition performance.
- Spatial boundary assignment rules.
- SP/NRT reconciliation and temporal coverage.
- Verification of ingestion completeness.
- Product-specific IBGE licensing conditions.
- Empirical storage and query optimization results.

## 12. Future Extensions

- Incremental daily ingestion.
- Automated SP/NRT reconciliation.
- Month-to-date anomaly monitoring.
- Cloud object storage.
- Workflow orchestration.
- Analytical API.
- Interactive monitoring dashboard.

These extensions are outside the initial MVP scope.