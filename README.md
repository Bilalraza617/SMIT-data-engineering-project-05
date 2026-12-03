# Snowflake Medallion Data Pipeline

This project demonstrates a Snowflake medallion architecture using a synthetic
online-store dataset. The included SQL script builds a Bronze, Silver, and Gold
pipeline, adds data quality checks and masking, and includes an incremental
batch-load exercise.

## Project structure

| Path | Purpose |
| --- | --- |
| `medallion_pipeline.sql` | Snowflake setup and the complete Medallion pipeline |
| `sales_by_city.csv` | Example exported Gold-layer sales summary |
| `pics/` | Snowflake Snowsight screenshots |

## Architecture

```text
CSV / JSON files
      |
      v
Landing stage
      |
      v
Bronze (raw text / VARIANT)
      |
      v
Silver (typed, cleaned, deduplicated)
      |
      v
Gold (dimensions, facts, summaries)
```

## Pipeline stages

1. Create the warehouse, database, roles, schemas, file formats, and landing stage.
2. Load raw customer, product, order, and payment files into Bronze tables.
3. Convert and clean Bronze data into Silver dynamic tables.
4. Create Gold dimensions, fact tables, summaries, and a customer-contact view.
5. Apply role-based access and column masking for PII.
6. Process updated and incremental batch files, reject bad rows, and handle duplicates.
7. Export Gold results and review refresh and cost information.

## Screenshots

### Bronze and Silver row counts

![Bronze and Silver row count comparison](pics/snow_flake_01.png)

### Rejected customer records

![Customer records rejected during Silver processing](pics/snow_flake_02.png)

### Rejected order records

![Broken order rows with reject reasons](pics/snow_flake_03.png)

## Running the project

1. Open `medallion_pipeline.sql` in a Snowflake Snowsight worksheet.
2. Run the steps in order.
3. Use an account with `ACCOUNTADMIN` access for the initial setup.
4. Upload source files to the `landing.source_files` stage when instructed in the SQL.
5. Use the Bronze, Silver, and Gold queries to verify loaded and transformed data.

The masking-policy step requires a Snowflake Enterprise edition or trial that
supports masking policies.

## Security model

- `MEDALLION_ENGINEER` builds and manages the pipeline and can view PII.
- `MEDALLION_ANALYST` can access Gold objects only.
- `GOLD.CUSTOMER_CONTACTS` masks email and phone values for analyst use.
