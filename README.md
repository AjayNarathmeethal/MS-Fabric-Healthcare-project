# Hospital Data Engineering and Analytics on Microsoft Fabric

## Project overview

This project demonstrates an end-to-end healthcare data platform built with **Microsoft Fabric**, using a medallion architecture to move hospital operational data from raw CSV files into curated Delta tables and an analytics-ready dimensional model. The pipeline focuses on data quality, repeatable ingestion, incremental processing, and hospital utilization metrics.

## Architecture

```mermaid
flowchart LR
    A[Hospital CSV files] --> B[Bronze Lakehouse<br/>Raw landing and archive]
    B --> C[Notebook 01<br/>Ingest and curate]
    C --> D[Silver Lakehouse<br/>Clean Delta entities]
    D --> E[Notebook 02<br/>Dimensional modeling]
    E --> F[Gold Lakehouse<br/>Facts and dimensions]
    F --> G[Power BI / SQL analytics]
```

### Medallion layers

| Layer | Responsibility | Main assets |
|---|---|---|
| Bronze | Preserve source CSVs and organize incoming batches | `landing/`, `archive/` |
| Silver | Standardize names and types, derive fields, deduplicate, and upsert | `silver_patients`, `silver_encounters`, `silver_procedures`, `silver_payers`, `silver_organizations` |
| Gold | Publish a dimensional model for reporting | `dim_patient`, `dim_payer`, `dim_organization`, `dim_date`, `fact_encounter`, `fact_procedure` |

## Source data

The project uses the five supplied hospital CSV files in `data/hospital/`:

- `patients.csv`
- `encounters.csv`
- `procedures.csv`
- `payers.csv`
- `organizations.csv`

The original archive also contained a broader healthcare dataset, but it is not required by these notebooks and is excluded from this cleaned project package. The supplied hospital records appear to be synthetic; nevertheless, verify dataset provenance and redistribution permissions before publishing row-level data.

## Data processing

### 1. Bronze to Silver

Notebook: `notebooks/01_ingest_and_curate.ipynb`

- Reads CSV files from entity-specific landing folders.
- Converts source headers to lowercase snake_case and changes the generic `Id` field to `record_id`.
- Parses date/time and numeric fields, standardizes ZIP codes, and removes numeric suffixes from patient names.
- Derives patient deceased status, encounter duration, patient cost, insurance status, and a deterministic procedure identifier.
- Computes a SHA-256 row signature to identify changed records.
- Uses Delta Lake `MERGE` for incremental inserts/updates; full mode rebuilds the Silver tables.
- Archives each incoming file only after its table write succeeds.

### 2. Silver to Gold

Notebook: `notebooks/02_build_analytics_mart.ipynb`

**Dimensions**
- `dim_patient`: patient demographics, age, and age band.
- `dim_payer`: payer attributes and public/commercial/uninsured classification.
- `dim_organization`: hospital organization details.
- `dim_date`: calendar attributes for encounter and procedure analysis.

**Facts**
- `fact_encounter`: encounter dates, costs, payer coverage, patient responsibility, duration, and inpatient/readmission indicators.
- `fact_procedure`: procedure details, cost, and payer coverage inherited from the parent encounter.

The 30-day readmission flag identifies an inpatient encounter when the same patient had a previous inpatient discharge within the preceding 30 days. When encounter records change, the notebook recalculates the encounter history for affected patients. Watermarks track the latest processed Silver load timestamp for incremental fact processing.

## Repository structure

```text
.
├── data/
│   └── hospital/              # Five source CSV files
├── notebooks/
│   ├── 01_ingest_and_curate.ipynb
│   └── 02_build_analytics_mart.ipynb
├── docs/                     
├── .gitignore
├── LICENSE
└── README.md
```

## Run in Microsoft Fabric

1. Create three Fabric Lakehouses for Bronze, Silver, and Gold.
2. Upload each source CSV to `Files/landing/<entity>/` in the Bronze Lakehouse, where `<entity>` is `patients`, `encounters`, `procedures`, `payers`, or `organizations`.
3. Open `01_ingest_and_curate.ipynb` with the Silver Lakehouse as its default Lakehouse and attach the Bronze Lakehouse. Set `bronze_files_root` to the Bronze Lakehouse `Files` ABFS path.
4. Set `load_mode = "full"` and run the notebook for the initial load. For later batches, place new CSV files in the matching landing folders and run with `load_mode = "incremental"`.
5. Open `02_build_analytics_mart.ipynb` with the Gold Lakehouse as its default Lakehouse. Attach the Silver Lakehouse and set `silver_database` to its database name. Run once in full mode, then incrementally.
6. Connect Power BI or the Fabric SQL analytics endpoint to the Gold tables to build reports.

> **Note:** These notebooks use Fabric-specific services (`notebookutils`, Lakehouse tables, Spark, and Delta Lake). They are intended to run inside a configured Microsoft Fabric workspace, not as standalone local Python scripts.

![Schema in MS Fabric](docs/Schema.png)

![Dashboard](docs/Dashboard.png)


## Incremental processing notes

- Keep source entity folder names and CSV headers consistent with the supplied files.
- The procedure identifier is derived from encounter, procedure code, and start timestamp because the source procedures file does not include its own `Id` column.
- The archive is used as the historical source during a full refresh.
- A full refresh overwrites the target Silver and Gold tables. Use it deliberately.
- Validate the watermark and referential-integrity outputs after each run.

## Limitations and validation

- The notebooks have been refactored from the supplied project materials, but execution against a live Fabric workspace is required to validate workspace-specific paths, permissions, and runtime behavior.
- The readmission logic uses encounter class `inpatient` and a 30-day discharge-to-next-admission interval. Confirm that this definition matches the reporting specification before using the metric operationally.
- The supplied source files are not included in the recommended public GitHub commit by default. Review data rights and privacy before publishing any row-level healthcare data.

## License

Add the license that applies to your original work and any third-party datasets or components. Do not assume that a dataset is open for redistribution simply because it is downloadable.
