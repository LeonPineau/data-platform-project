# Data Warehouse Project with dbt and Aiflow

Welcome to the **Data Warehouse Project v2** repository! 🚀

I created this project to continue improving my **Data Engineering** skills. The primary objective is to apply two current techonlogies that are globally used in Data Engineering: **dbt** and **Airflow**.

Previously, I've created a basic Data Warehouse that used stored procedures without any logging, orchestration or lineage tools. You can find this first part of the project in the following repository: [data-warehouse-project](https://github.com/LeonPineau/data-warehouse-project).

Now, I'm going to create an upgrade version with a new dataset. In this repository, I'll use the [TPC-H dataset](https://www.kaggle.com/datasets/davidalexander01/tpc-h-dataset/data).

---

## 🏗️ Data Architecture

This project follows a medallion architecture **Bronze**, **Silver**, and **Gold** layers:

![Data Architecture](docs/data_architecture.png)


1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from `.tbl` Files into a PostgrSQL Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** (version 20.10 or higher) — [Install Docker](https://docs.docker.com/get-docker/)
- **Docker Compose** (version 2.0 or higher) — included with Docker Desktop
- **Git** — [Install Git](https://git-scm.com/downloads)

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

## 🌟 About Me

Hi there! I'm **Leon Pineau-Valencienne**, an aspiring data architect with a passion for data engineering topics. I hope you enjoy this training project!

Feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/leon-pineau-valencienne/) or check out my other projects on [GitHub](https://github.com/LeonPineau).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leon-pineau-valencienne/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LeonPineau)