![Ruthvik Kumar Yadav Maram · Senior Data Engineer · Cloud Data Platforms · Applied AI & Automation](banner.svg)

I’m a **Senior Data Engineer** with nearly seven years of experience building cloud data warehouses and ETL/ELT pipelines across healthcare, financial services, government and ERP systems.

I use **Snowflake, Azure Data Factory and Azure Databricks** to build data platforms. My work includes designing medallion architectures, tuning Spark jobs with PySpark, and using SQL and Python to prepare data for Power BI reporting.

**[LinkedIn](https://www.linkedin.com/in/ruthvikyadav/)** · [JobMatch AI V5.1](https://github.com/Ruthvikyadavm/JobMatch-AI/tree/v5.1.0) · [Cloud pipeline walkthrough](https://youtu.be/Cb2BpFoL30g) · [Operations simulator](https://ruthvikyadavm.github.io/data-2035/)

## Independent projects

### [NYC taxi analytics](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project) · Google Cloud and PySpark

How does taxi demand vary by hour and pickup zone? Follow trip records from Cloud Storage through PySpark and BigQuery to Looker Studio. A separate Kafka experiment processes events as they arrive.

[![NYC taxi dashboard](https://raw.githubusercontent.com/Ruthvikyadavm/gcp-data-pipeline-project/main/screenshots/looker_dashboard.png)](https://lookerstudio.google.com/reporting/9d456692-cd86-460e-9bbd-58e1bdc4413b)

[Explore the dashboard](https://lookerstudio.google.com/reporting/9d456692-cd86-460e-9bbd-58e1bdc4413b) · [View the Spark test](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project/blob/main/tests/check_batch.py) · [Inspect the Airflow workflow](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project/blob/main/dags/gcs_to_bigquery_dag.py)

### [JobMatch AI · V5.1](https://github.com/Ruthvikyadavm/JobMatch-AI/tree/v5.1.0)

`Python` `SQLite` `Streamlit` `Ollama`

A job can appear in a feed today even if the employer posted it months ago. JobMatch checks publication dates, separates undated listings and considers location and seniority alongside skill matches.

The local dashboard lets you review skills extracted from a résumé, search job boards and save roles for comparison. An optional local Qwen model highlights passages from a posting for review. You decide where to apply.

[![Sample Data Engineer listing with matched skills and a missing Kafka requirement](https://raw.githubusercontent.com/Ruthvikyadavm/JobMatch-AI/v5.1.0/docs/screenshots/saved-jobs.png)](https://github.com/Ruthvikyadavm/JobMatch-AI/tree/v5.1.0#job-discovery)

[Run V5.1 locally](https://github.com/Ruthvikyadavm/JobMatch-AI/tree/v5.1.0#run-locally) · [Read the quality review](https://github.com/Ruthvikyadavm/JobMatch-AI/blob/v5.1.0/QUALITY.md) · [Explore the tests](https://github.com/Ruthvikyadavm/JobMatch-AI/tree/v5.1.0/tests)

### [Data 2035](https://github.com/Ruthvikyadavm/data-2035) · JavaScript and human oversight

The dashboard shows 60 units in stock, but 30 orders are waiting to be processed. In this browser simulation, restore the pipeline, review the suggested purchase and trace your decision in the audit log.

[Launch the simulator](https://ruthvikyadavm.github.io/data-2035/) · [Follow the one-minute outage drill](https://github.com/Ruthvikyadavm/data-2035#try-a-one-minute-outage-drill)


## What I’m exploring

How often does a recommendation hold up when someone reads the original posting? I’m interested in evaluating that question across more job types and comparing rule-based screening with local language models.
