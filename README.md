# STEDI Human Balance Analytics

An AWS Glue and Amazon Athena data pipeline for the STEDI human-balance study. The project transforms customer, accelerometer, and step-trainer JSON data through landing, trusted, and curated zones before producing a join dataset for machine-learning workflows.

## Architecture

```text
S3 landing
├── customer/landing
├── accelerometer/landing
└── step_trainer/landing
          │
          │ AWS Glue ETL
          ▼
S3 trusted
├── customer/trusted       (research consent)
├── accelerometer/trusted  (approved customers)
└── step_trainer/trusted   (approved customer devices)
          │
          │ AWS Glue joins
          ▼
S3 curated
├── customer/curated
└── ML_curated
          │
          ▼
Amazon Athena / AWS Glue Data Catalog
```

## Pipeline

| Stage | Script | Inputs | Output | Purpose |
| --- | --- | --- | --- | --- |
| Customer privacy | `customer_landing_trusted.py` | `customer/landing` | `customer/trusted` | Retains customers with a research-consent date |
| Customer curation | `customer_curated_etl.py` | `customer/trusted`, `accelerometer/trusted` | `customer/curated` | Keeps customers who also have accelerometer data |
| Customer curation variant | `customer_trusted_to_curated.py` | `customer/trusted`, `accelerometer/landing` | `customer/curated` | AWS Glue-generated implementation of the customer privacy join |
| Step-trainer privacy | `step_trainer_trusted.py` | `step_trainer/landing`, `customer/curated` | `step_trainer/trusted` | Keeps device readings belonging to curated customers |
| ML dataset | `ml_curated_dataset.py` | `step_trainer/trusted`, `accelerometer/trusted` | `ML_curated` | Joins sensor readings on `sensorReadingTime` / `timeStamp` |

The join in `ml_curated_dataset.py` combines the trusted step-trainer and accelerometer records, so downstream models can associate step-trainer readings with accelerometer measurements.

## Repository layout

```text
.
├── customer_landing_trusted.py
├── customer_trusted_to_curated.py
├── customer_curated_etl.py
├── step_trainer_trusted.py
├── ml_curated_dataset.py
├── accelerometer_landing_trusted.py
└── DDL/
    ├── customer_landing.sql
    ├── customer_trusted.sql
    ├── customer_curated.sql
    ├── accelerometer_landing.sql
    ├── accelerometer_trusted.sql
    ├── step_trainer_landing.sql
    └── step_trainer_trusted.sql
```

`accelerometer_landing_trusted.py` is currently a customer-curation implementation despite its filename. It should not be used as an accelerometer landing-to-trusted job until it is replaced with the intended ETL logic.

## Prerequisites

- An AWS account with permissions for Amazon S3, AWS Glue, and Amazon Athena
- An S3 bucket for raw and processed JSON data
- A Glue database for the external tables
- An AWS Glue IAM role with read/write access to the S3 bucket
- PySpark/AWS Glue runtime dependencies, provided by an AWS Glue job environment

The scripts use AWS Glue 2.x/3.x APIs such as `GlueContext`, `DynamicFrame`, and `Join`.

## Setup

1. Create the landing prefixes for raw data:

   ```text
   s3://<your-bucket>/customer/landing/
   s3://<your-bucket>/accelerometer/landing/
   s3://<your-bucket>/step_trainer/landing/
   ```

2. Upload the source JSON files in JSON-lines format. The samples are read as unpartitioned, recursively scanned JSON data.

3. Replace the repository's example S3 locations before deployment:

   - `s3://stedi-s3/...` in the Python scripts
   - `s3://stedi-project-udacity/...` in `DDL/*.sql`

   Create a consistent bucket and prefix layout, then update both sets of paths to match.

4. In Athena, create the Glue database:

   ```sql
   CREATE DATABASE IF NOT EXISTS stedi;
   ```

5. Run the `DDL/*.sql` statements to register landing and trusted external tables. Use a database name and S3 locations that match the configured pipeline.

6. Create AWS Glue jobs for the Python scripts. Each script requires a `JOB_NAME` argument.

7. Run the jobs in this order:

   ```text
   customer_landing_trusted
   accelerometer landing-to-trusted (custom implementation)
   customer_curated_etl
   step_trainer_trusted
   ml_curated_dataset
   ```

   At present, `customer_curated_etl.py` joins consented customers with trusted accelerometer records. A separate accelerometer landing-to-trusted job must be implemented or assigned if trusted accelerometer data is not already available.

## Configuration notes

- Customer consent is defined as `shareWithResearchAsOfDate != 0`.
- Curated customers are matched to accelerometer records using `customer.email` and `accelerometer.user`.
- Step-trainer records are matched to curated customers using `serialNumber`.
- The ML dataset is matched using `step_trainer.sensorReadingTime` and `accelerometer.timeStamp`.
- Customer curation removes accelerometer fields and keeps the customer fields listed in the AWS Glue mapping.
- `customer_trusted_to_curated.py` is a generated Glue Visual ETL variant and `customer_curated_etl.py` is the maintained, catalog-updating variant.

## Validation

There is no automated test suite or local dependency manifest in this repository. Validate the pipeline after deployment by checking:

- Customer trusted data contains only consented records.
- Customer curated data contains no records whose email has no accelerometer activity.
- Step-trainer trusted data contains only serial numbers present in curated customers.
- ML curated output contains matched step-trainer and accelerometer timestamps.
- Athena query counts and schemas match the external-table DDL.

## Athena example

After creating the external tables, inspect the registered sources with:

```sql
SHOW TABLES IN stedi;

SELECT *
FROM stedi.accelerometer_landing
LIMIT 10;

SELECT *
FROM stedi.customer_trusted
LIMIT 10;
```
