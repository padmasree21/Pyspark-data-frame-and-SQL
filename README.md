PySpark DataFrame & SQL Analytics

A data engineering project focused on distributed data processing using PySpark, covering DataFrame operations, SQL querying, RDD transformations, and secure remote development workflows on cloud infrastructure.

Overview

This project demonstrates practical, hands-on experience with Apache Spark's PySpark API for large-scale data analysis. It covers both the DataFrame API and Spark SQL for structured data manipulation, along with lower-level RDD transformations and MapReduce-style workflows for custom processing logic.

Development was done using Jupyter notebooks connected securely to a remote database server hosted on Google Cloud Platform (GCP) via SSH tunneling, reflecting a realistic cloud-based data engineering setup.

Key Features
DataFrame & SQL Operations — Structured querying and transformation of datasets using PySpark's DataFrame API and Spark SQL.
RDD Transformations — Custom MapReduce-style workflows built on Resilient Distributed Datasets (RDDs) for fine-grained data processing.
Secure Remote Development — Jupyter notebooks connected to a remote GCP-hosted database via SSH tunneling for secure, production-like access.
Efficient Data Analysis — Structured querying techniques applied to analyze and manipulate datasets accurately and consistently at scale.
Tech Stack
Component	Technology
Processing Engine	Apache Spark (PySpark)
Querying	Spark SQL, DataFrame API
Low-Level Processing	RDD Transformations, MapReduce
Development Environment	Jupyter Notebook
Infrastructure	Google Cloud Platform (GCP)
Secure Access	SSH Tunneling
Project Structure
Notebook	Description
01-ds203-SPARK-Basics.ipynb	Introduction to Spark — SparkContext/SparkSession setup and core concepts.
02-ds203-RDD-From-File-And-Basic-Operations.ipynb	Creating RDDs from files and applying basic RDD transformations and actions.
03-ds203-Read-txt-File-into-Dataframe.ipynb	Reading a text file into a PySpark DataFrame.
04-ds203-Read-CSV-File-into-Dataframe.ipynb	Reading a CSV file into a PySpark DataFrame.
05-ds203-Read-CSV-File-into-Dataframe-without-header.ipynb	Reading a CSV file into a DataFrame when the source has no header row.
06-ds203-Read-CSV-and-Run-Linear-Regression.ipynb	Reading a CSV into a DataFrame and running a linear regression model on it.
Architecture
   Local Machine (Jupyter Notebook)
              │
              │  SSH Tunnel
              ▼
   Remote Database Server (GCP)
              │
              ▼
        PySpark Engine
              │
     ┌────────┴────────┐
     ▼                 ▼
DataFrame API      RDD Transformations
 + Spark SQL         + MapReduce
     │                 │
     └────────┬────────┘
              ▼
     Analyzed / Transformed Data
Installation
Prerequisites
Python 3.8+
Apache Spark / PySpark installed locally or on the remote server
Jupyter Notebook
SSH access to the remote GCP database server
Setup
bash
git clone https://github.com/padmasree21/Pyspark-data-frame-and-SQL.git
cd Pyspark-data-frame-and-SQL
pip install pyspark jupyter
Usage

1. Launch Jupyter Notebook

bash
jupyter notebook

2. Open and run the notebooks in order

Start with 01-ds203-SPARK-Basics.ipynb to set up your Spark session, then work through the numbered notebooks (02 → 06) to progress from RDD basics to reading files into DataFrames and finally running a linear regression on CSV data.

Some notebooks read local files directly, others may connect to a remote database — if you're running one that needs a remote connection, set up an SSH tunnel first:

bash
ssh -L 5432:localhost:5432 username@remote-gcp-server-ip
Project Workflow
Connect — Establish a secure SSH tunnel from the local Jupyter environment to the remote GCP-hosted database.
Load — Read data into PySpark DataFrames from the remote database.
Transform — Apply DataFrame operations, Spark SQL queries, and RDD-based MapReduce transformations as needed.
Analyze — Aggregate, filter, and summarize datasets to extract insights.
Iterate — Refine queries and transformations for accuracy and performance.
Results & Impact
Performed structured SQL and DataFrame operations on large datasets using PySpark, including MapReduce-style RDD transformations.
Established a secure, SSH-tunneled connection between local Jupyter notebooks and a remote GCP-hosted database server.
Applied consistent, efficient querying techniques to analyze and manipulate data accurately at scale.
Roadmap
Add PySpark performance benchmarking (partitioning, caching strategies)
Integrate with cloud storage (GCS) for direct large-file ingestion
Add automated data quality checks
Containerize the environment with Docker for reproducibility
Author

Padmasree Banoth Email: banothpadmasree@gmail.com | GitHub: padmasree21
