![Ruthvik Kumar Yadav Maram · Data engineering, analytics, AI and automation](banner.svg)

I build data pipelines and interactive tools that help people check the numbers behind a decision. My projects explore how to compare skills across job postings, understand taxi demand and spot stale inventory data before placing an order.

[Connect on LinkedIn](https://www.linkedin.com/in/ruthvikyadav/) · [Watch the pipeline walkthrough](https://youtu.be/Cb2BpFoL30g) · [Try the operations simulator](https://ruthvikyadavm.github.io/data-2035/)

## Selected work

### [JobMatch AI](https://github.com/Ruthvikyadavm/JobMatch-AI) · Python and Streamlit

A posting says “Amazon Web Services” and your skills list says “AWS.” JobMatch counts that as one match. Version 1 uses local rules and a dictionary of **398 skills across 8 categories**. The percentage measures overlap with recognized technical skills and says nothing about hiring odds.

[![Sample result showing 62.5% overlap. Five of eight skills match. Kafka, Databricks and Snowflake are missing from the example list.](jobmatch-sample.svg)](https://github.com/Ruthvikyadavm/JobMatch-AI#try-the-sample)

[Run locally](https://github.com/Ruthvikyadavm/JobMatch-AI#run-locally) · [Try the sample](https://github.com/Ruthvikyadavm/JobMatch-AI#try-the-sample) · [Explore the 36 automated tests](https://github.com/Ruthvikyadavm/JobMatch-AI#testing)

### [NYC taxi analytics](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project) · Google Cloud and PySpark

How does taxi demand vary by hour and pickup zone? Follow trip records from Cloud Storage through PySpark and BigQuery to Looker Studio. A separate Kafka experiment processes events as they arrive.

[![NYC taxi dashboard](https://raw.githubusercontent.com/Ruthvikyadavm/gcp-data-pipeline-project/main/screenshots/looker_dashboard.png)](https://lookerstudio.google.com/reporting/9d456692-cd86-460e-9bbd-58e1bdc4413b)

[Explore the dashboard](https://lookerstudio.google.com/reporting/9d456692-cd86-460e-9bbd-58e1bdc4413b) · [View the Spark test](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project/blob/main/tests/check_batch.py) · [Inspect the Airflow workflow](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project/blob/main/dags/gcs_to_bigquery_dag.py)

### [Data 2035](https://github.com/Ruthvikyadavm/data-2035) · JavaScript and human oversight

The dashboard shows 60 units in stock, but 30 orders are waiting to be processed. In this browser simulation, restore the pipeline, review the suggested purchase and trace your decision in the audit log.

[Launch the simulator](https://ruthvikyadavm.github.io/data-2035/) · [Follow the one-minute outage drill](https://github.com/Ruthvikyadavm/data-2035#try-a-one-minute-outage-drill)

## What I’m building next

I’m exploring how to make JobMatch AI distinguish required skills from preferred ones. My next learning goal is to compare language models with the current rules on the same set of labeled examples.

[See the JobMatch AI roadmap](https://github.com/Ruthvikyadavm/JobMatch-AI#roadmap)
