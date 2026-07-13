# Customer Orders ETL Starter

Small synthetic ETL repo for the Git101 capstone.

# ETL Pipeline:

A typical ETL pipeline operates sequentially through three core stages:

- Extract: Raw data is gathered from disparate sources such as relational databases (e.g., MySQL, PostgreSQL), APIs, SaaS platforms, or flat files (CSV, JSON).
- Transform: The raw data is scrubbed and reshaped. This includes filtering out duplicates, fixing missing values, standardizing formats (e.g., standardizing dates to YYYY-MM-DD), and applying business logic.
- Load: The clean, processed data is written into a final target destination, such as a cloud data warehouse (e.g., Snowflake, Google BigQuery, AWS Redshift) or data lake, where it is queried for business intelligence and data science.