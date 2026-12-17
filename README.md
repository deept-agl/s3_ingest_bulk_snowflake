# S3 to Snowflake Bulk Load: COPY INTO, INFER_SCHEMA, daily task and schema evolution

**Bulk-load CSV files from Amazon S3 into Snowflake with an external stage and `COPY INTO`, create tables automatically from the file headers with `INFER_SCHEMA`, schedule a daily load with a task, and let new columns flow in with schema evolution.** Sample e-commerce data included.

[![Watch the build on YouTube](https://img.youtube.com/vi/gu-IR88Djhk/maxresdefault.jpg)](https://youtu.be/gu-IR88Djhk)

▶️ **Video walkthrough:** [S3 to Snowflake Bulk Pipeline: Build It in Minutes](https://youtu.be/gu-IR88Djhk)

---

## What this project does

An online store drops a product catalogue and one orders file per day into S3. This project loads them into `ECOMMERCE_DB.RAW`:

- An **external stage** reads `s3://<bucket>/ecommerce/` with an IAM user's access keys (the simplest method; the [Snowpipe project](https://github.com/deept-agl/s3_automated_snowpipe_ingestion_snowflake) shows the keyless storage-integration way).
- **`INFER_SCHEMA` + `CREATE TABLE ... USING TEMPLATE`** builds `PRODUCTS` and `ORDERS` from the CSV headers. No hand-written DDL.
- **`COPY INTO`** loads the files. Snowflake's load metadata skips files it has already loaded, so re-running is safe.
- A **task** loads new order files every day at 02:00 UTC.
- **Schema evolution**: later order files add `discount` and `category` columns, and the table grows to fit them.

## Architecture

```mermaid
flowchart LR
    subgraph S3["S3 bucket · ecommerce/"]
        PR["products/products.csv"]
        OR["orders/orders_YYYY-MM-DD.csv<br/>one per day"]
    end
    IAM["IAM user<br/>read-only policy<br/>access key"] -.-> ST
    PR --> ST["External stage<br/>ECOMMERCE_S3_KEY_STAGE"]
    OR --> ST
    ST -->|INFER_SCHEMA → USING TEMPLATE| T1[("RAW.PRODUCTS")]
    ST -->|COPY INTO| T1
    ST -->|COPY INTO<br/>MATCH_BY_COLUMN_NAME| T2[("RAW.ORDERS<br/>ENABLE_SCHEMA_EVOLUTION")]
    TASK["Task DAILY_ORDERS_LOAD<br/>02:00 UTC"] -.-> T2
```

## Prerequisites

- A Snowflake account (free trial works) with `ACCOUNTADMIN`.
- An AWS account where you can create an S3 bucket, an IAM user and a policy.
- The sample files in [`Retail_dataset/`](Retail_dataset): `products_initial.csv` (32,951 products) and four daily orders files from 24 to 27 Nov 2017.

## Setup and run order

```bash
git clone https://github.com/deept-agl/s3_ingest_bulk_snowflake.git
```

| # | File | What happens |
|---|---|---|
| 1 | `00_aws_setup.sql` (read the comments) | AWS steps 1 to 6: create a bucket with `ecommerce/orders/` and `ecommerce/products/`, upload `products_initial.csv` (rename to `products.csv` if you like), create IAM user `snowflake-s3-ingestion-user`, attach the read-only policy in the file (change the bucket name in the ARNs), create an access key. |
| 2 | `01_db_setup.sql` | Creates `ECOMMERCE_DB.RAW` and warehouse `DEV_WH` (XSMALL). |
| 3 | `02_stage_setup.sql` | Put your bucket name in `URL` and your keys in `AWS_KEY_ID` / `AWS_SECRET_KEY`. Creates the stage, runs `LIST` to test it, creates two file formats (`PARSE_HEADER` for inference, `SKIP_HEADER` for loading) and builds `PRODUCTS` from `INFER_SCHEMA`. |
| 4 | `03_data_load.sql` | Upload the first orders file(s). Loads products, checks `COPY_HISTORY`, then builds and loads `ORDERS` the same way. |
| 5 | `04_daily_load.sql` | Upload the next day's file. Shows a plain re-run picking up only the new file, loading one named file with `FILES = (...)`, then creates and resumes `DAILY_ORDERS_LOAD` and runs it once. |
| 6 | `05_evolved_schema.sql` | Upload `orders_2017-11-26.csv` (adds `discount`) and `orders_2017-11-27.csv` (adds `category`). Turns on `ENABLE_SCHEMA_EVOLUTION` and loads with `MATCH_BY_COLUMN_NAME`, so the new columns are added to `ORDERS`. |

**Secrets:** the keys go only into your own worksheet. Don't commit them. The repo ships with empty `AWS_KEY_ID = ''` and `AWS_SECRET_KEY = ''`.

## Expected output

- `LIST @ECOMMERCE_S3_KEY_STAGE` shows your files.
- `PRODUCTS`: 32,951 rows with 9 columns inferred from the header.
- `ORDERS`: 1,176 rows from 24 Nov, 499 more from 25 Nov, and so on. `COPY_HISTORY` shows each file once with status `Loaded`.
- After `05`, `DESC TABLE ORDERS` lists the new `DISCOUNT` and `CATEGORY` columns, and older rows have NULL in them.

## Troubleshooting

| Problem | Fix |
|---|---|
| `LIST` says Access Denied | Bucket name in the stage `URL` and in the policy ARNs must match, and the files must be under `ecommerce/`. |
| Timestamps fail to parse | The infer format uses `TIMESTAMP_FORMAT = 'DD-MM-YYYY HH24:MI'`. If your files use `YYYY-MM-DD HH24:MI:SS` (like the samples), change or remove that line. |
| `COPY` loads 0 files | Snowflake already loaded them (64-day load metadata). That's expected. Use `FORCE = TRUE` only if you really want duplicates. |
| `Number of columns in file does not match` | Use `MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE` with the `PARSE_HEADER` format, as in `04` and `05`. |
| Task doesn't run | Make sure it's resumed (`SHOW TASKS`) and the role has `EXECUTE TASK`. |

## Cleanup

Run `99_cleanup.sql`: it suspends and drops the task, drops the stage, file formats, tables, warehouse, schema and database. In AWS, **delete the access key**, then the IAM user, policy and bucket.

## What you'll learn

- External stages on S3 with access keys, and why storage integrations are better
- `INFER_SCHEMA` and `CREATE TABLE ... USING TEMPLATE`
- `COPY INTO` options: `ON_ERROR`, `FILES`, `FORCE`, `MATCH_BY_COLUMN_NAME`, and load metadata
- Scheduling loads with a cron task
- Schema evolution for files that gain new columns
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
