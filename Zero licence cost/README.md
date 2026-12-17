# Open-Source Enterprise Data Warehouse (Apache Doris, Medallion Architecture)

A near-real-time data warehouse for a pharmaceutical distribution client, built entirely on open-source tools with zero licence cost. It combines change data capture, scheduled batch loads, a medallion architecture (Bronze, Silver and Gold), and a cold-storage data lake.

> This repository holds the architecture and design notes only. It contains no client data, and the client is not named.

![Architecture diagram](docs/architecture.jpg)

## What it does

- Streams changes from the production DB2 database into the warehouse in near real time.
- Loads MySQL source systems in scheduled batches.
- Organises data using the medallion architecture (Bronze, Silver and Gold) inside Apache Doris.
- Moves old data to low-cost object storage and keeps it queryable.
- Serves more than 200 dashboards in Power BI and Apache Superset.
- Cut processing from 15,000 records in 15 minutes to 23 million records in 3 minutes.

## Architecture

| Layer | Tools | Role |
|---|---|---|
| Real-time ingestion | Apache Flink CDC | Captures changes from DB2 production and writes them to Bronze |
| Alternative real-time option | Debezium and Kafka | Second option offered to the client. Both options were tested and work well |
| Batch ingestion | Apache Spark, Apache Airflow | Loads the MySQL source systems into Bronze. Airflow schedules and monitors the jobs |
| Warehouse | Apache Doris | Main DWH database holding Bronze, Silver and Gold |
| Transformation | dbt | Builds Silver from Bronze and Gold from Silver |
| Cold storage | MinIO, Apache Iceberg, Project Nessie | Holds old data. Iceberg is the table format and Nessie is the catalog |
| BI | Power BI, Apache Superset | Dashboards and reports on the Gold layer |

## Data layers (medallion architecture)

The warehouse follows the medallion architecture. Data moves through three layers, and each layer is cleaner and more business-ready than the last.

**Bronze**
- Raw data copied 1 to 1 from the sources.
- A 7-day backlog is kept so a failed or missed daily batch can be reloaded.

**Silver**
- Main warehouse fact and dimension tables.
- Organised by business domain: Mobile, SCE, ERP, CLM and TMS (sales, stores, warehouse and other business areas).

**Gold**
- Data marts and de-normalised tables built for BI.
- Dashboards read only from this layer.

## Data flows

1. **Real time:** DB2 production, then Flink CDC, then Doris Bronze.
2. **Batch:** MySQL sources, then Spark and Airflow, then Doris Bronze.
3. **Transform:** dbt moves data from Bronze to Silver, then to Gold.
4. **Cold storage:** old data is pushed from Doris to Iceberg tables on MinIO. This is not a daily job. About 15 GB of historical data went to the lake this way.
5. **Serve:** Power BI and Superset query Gold.

## Design decisions

- **Doris as the single warehouse.** One engine handles real-time ingestion and fast analytical queries, so there is no separate serving layer to run.
- **Two CDC options.** Flink CDC reads DB2 directly. Debezium with Kafka is the second option, for clients who want a message bus between source and warehouse.
- **7-day backlog in Bronze.** If a daily batch fails, the raw data is still there to replay.
- **Cold data on object storage.** Iceberg tables on MinIO keep rarely used history out of the warehouse at low cost.
- **dbt for transformations.** Models are versioned SQL, so Bronze to Silver and Silver to Gold are repeatable and easy to review.

## Cost

Every component is open source, so the licence cost is zero. Servers and storage still need hosting.

## Author

Ahmed Alnaqa, Data Architect
[LinkedIn](https://www.linkedin.com/in/alnaqa/) | [GitHub](https://github.com/ahmedelnaqa)

## Suggested repository layout

```text
.
├── README.md
└── docs/
    └── architecture.jpg
```
