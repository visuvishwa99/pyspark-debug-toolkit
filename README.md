# PySpark Debug Toolkit

Practical debugging helpers for PySpark and AWS Glue notebooks.[Personal notebook-first helpers for debugging PySpark and local AWS Glue applications. Experimental; not production-ready]

This project grew out of a problem every data engineer eventually runs into: a Spark job fails, returns unexpected rows, or quietly hides the useful context behind lazy execution. The goal of this toolkit is to make notebook-based PySpark debugging more visible without rewriting the whole pipeline.

Instead of scattering `print`, `count`, `explain`, and `show` calls through every transformation, this repo uses small decorators and helper functions to capture the signals I usually want while developing or troubleshooting a Spark pipeline.

## What This Project Demonstrates

- Debugging PySpark transformations in a local AWS Glue 4.0 style environment
- Capturing runtime, row counts, schemas, sample records, execution plans, and partition details
- Using decorators to keep debugging logic separate from pipeline logic
- Inspecting Python UDF behavior by collecting sample input/output pairs from executors
- Running Spark notebooks locally with Docker, Jupyter, and the AWS Glue libraries image

## Why It Matters

In production data engineering, the hardest part is often not writing the transformation. It is understanding what happened when the transformation behaved differently than expected.

A pipeline can look correct in code but still fail because of:

- unexpected nulls
- malformed source values
- schema drift
- partition skew
- hidden UDF behavior
- expensive actions triggered in the wrong place
- lazy execution hiding where the real issue starts

This toolkit is a small attempt to make those issues easier to see while developing PySpark code.

## Utilities Included

| Utility | Purpose |
|---|---|
| `measure_time` | Reports how long a transformation function takes |
| `show_execution_plan` | Captures Spark's physical execution plan |
| `cache_and_count` | Caches a DataFrame and reports row count |
| `show_sample_output(n)` | Captures the first `n` rows from a DataFrame result |
| `log_checkpoint` | Reports schema, row count, and partition count |
| `log_partitions` | Shows partition count and rows per partition |
| `debug_udf` | Collects sample UDF input/output pairs from executors |
| `print_debug_samples` | Prints collected UDF debug samples on the driver |

## Repository Structure

```text
pyspark-debug-toolkit/
├── README.md
├── architecture.mmd
├── pyspark_debug_utils.ipynb
└── validation_suite.ipynb
```

- `pyspark_debug_utils.ipynb` contains the debugging decorators and helper functions.
- `validation_suite.ipynb` shows how each helper works against a small sample DataFrame.
- `architecture.mmd` documents the local development setup using Docker, Jupyter, Spark, and AWS Glue libraries.

## Example Pattern

The idea is to wrap a transformation with one or more decorators, run the transformation, then print the collected report at the end of the notebook cell.

```python
clear_report()

@measure_time
@log_checkpoint
@show_sample_output(5)
def clean_customer_records(input_df):
    return input_df.filter(input_df.customer_id.isNotNull())

result = clean_customer_records(df)
show_report()
```

For UDF debugging, the toolkit collects small input/output samples from executor-side logic and prints them after an action has triggered execution.

```python
def age_bucket(age):
    return "Senior" if age > 40 else "Junior"

debug_fn, acc = debug_udf(age_bucket, n=3)
age_bucket_udf = udf(debug_fn, StringType())

result = df.withColumn("age_bucket", age_bucket_udf(col("age")))
result.show()

print_debug_samples(acc, "age_bucket", n=3)
```

## Local AWS Glue Notebook Setup

This repo uses the public AWS Glue libraries Docker image so the examples can run in an environment similar to AWS Glue 4.0.

Pull the image:

```bash
docker pull public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01
```

Run Jupyter on Linux or inside Docker-friendly terminals:

```bash
docker run -itd \
    --name glue_jupyter_v2 \
    -p 8888:8888 \
    -p 4040:4040 \
    -v "/home/your_user/local/<folder_name>:/home/glue_user/workspace/jupyter_workspace" \
    -v "/home/your_user/.aws:/home/glue_user/.aws:ro" \
    -e DISABLE_SSL=true \
    public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01 \
    /home/glue_user/jupyter/jupyter_start.sh \
    --NotebookApp.token='' \
    --NotebookApp.password=''
```

Run Jupyter from Windows with VS Code:

```bash
docker run -itd \
    --name glue_jupyter_v2 \
    -p 8888:8888 \
    -p 4040:4040 \
    -v "C:/local/<folder_name>://home/glue_user/workspace/jupyter_workspace" \
    -v "C:/Users/<your_username>/.aws://home/glue_user/.aws:ro" \
    -e DISABLE_SSL=true \
    public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01 \
    //home/glue_user/jupyter/jupyter_start.sh \
    --NotebookApp.token='' \
    --NotebookApp.password=''
```

Open Jupyter:

```text
http://localhost:8888
```

Open Spark UI while jobs are running:

```text
http://localhost:4040
```

In VS Code, open the notebook and connect to:

```text
http://127.0.0.1:8888
```

Then select the PySpark / Python 3 kernel.

## Notes

This is a notebook-first toolkit, not a packaged Python library yet. The next natural step would be to extract the decorators into a small installable module, add unit tests, and include a few realistic debugging scenarios using messy source data.

## Related Writing Ideas

This repo can support technical writeups such as:

- Debugging PySpark UDFs when values silently become null
- Using decorators to observe Spark transformations without cluttering pipeline code
- Local AWS Glue development with Docker and Jupyter
- What to inspect before blaming Spark performance
