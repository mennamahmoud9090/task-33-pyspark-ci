# PySpark CI/CD Pipeline (DataOps)

A small PySpark data-cleaning job with automated tests and a GitHub Actions pipeline that tests and packages it on every push and pull request.

![PySpark CI/CD pipeline](docs/architecture.svg)

## What the job does

`pyspark_job.py` reads a CSV of customer orders and `clean_data()`:

- drops rows where `amount` is null or not positive
- drops rows with no `name`
- adds `amount_with_tax` (amount x 1.20)

## Tests

`test_pyspark_job.py` runs `clean_data()` on a local Spark session (`local[2]`) and checks that invalid rows are removed and the tax is applied.

```bash
pip install -r requirements.txt   # pyspark 3.5.6, pytest 8.4.2
python -m pytest -v test_pyspark_job.py
```

Java 11 is required for Spark.

## CI/CD pipeline

`.github/workflows/ci.yml` runs on push and pull requests to `main` and `develop`:

1. Check out the code
2. Set up Python 3.9 and Java 11 (Temurin)
3. Install dependencies
4. Run the PySpark unit tests with pytest
5. Package `pyspark_job.py` into `job_archive.zip`
6. Upload the archive as the `pyspark-job-archive` artifact

## Run the job

```bash
python pyspark_job.py path/to/orders.csv
```
