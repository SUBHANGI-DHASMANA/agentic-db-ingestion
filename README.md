# Ingestion Layer (Agentic DB)

This directory contains the Python scripts and configurations required to simulate and execute transactional data ingestion into a cloud-based PostgreSQL database (referred to as the **Agentic DB** or **Ghost DB**). This serves as the primary OLTP source for the downstream Databricks Lakehouse ETL.

---

## 1. Flow Overview

<img width="811" height="438" alt="image" src="https://github.com/user-attachments/assets/f04428cf-42fb-42f1-af26-dfb3753e4f33" />


1. **Source Data**: The dataset contains raw, normalized transactional CSV files representing a retail footprint (Walmart dataset), located in [`walmart_dataset/data/`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/walmart_dataset/data).
2. **Ingestion Execution**: The execution script, [`load_data.py`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/load_data.py), reads the CSVs and writes them to the `raw` schema of the database.
3. **Downstream Ready**: The database tables include metadata tracking columns (`created_timestamp`, `updated_timestamp`, `is_active`) to simulate a Change Data Capture (CDC) system.

---

## 2. Key Concepts & Architecture Choices

### Agentic DB (Ghost DB)
In this project, we utilize **Ghost DB** (managed via the `ghost` CLI) to dynamically provision and manage our cloud PostgreSQL OLTP instance. Rather than relying on locally running instances, Ghost DB provides cloud database resources instantly.
* **Initialization & Setup**:
  ```bash
  ghost init
  ghost create --name agentic_db
  ghost api-key create --name agentic_api --env > .env
  ghost connect agentic_db
  ```

### Change Data Capture (CDC) Simulation
Instead of a static snapshot, production systems track changes incrementally. We simulate this by ensuring that every table in our database tracks records with:
* `created_timestamp`: Time when the record was initially entered.
* `updated_timestamp`: Time when the record was last modified.
* `is_active`: Soft delete indicator (boolean) to track deleted items without physically erasing data.
* Downstream dbt models scan these columns to perform incremental loads.

### High-Throughput Bulk Writing (`COPY` vs `INSERT`)
In [`load_data.py`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/load_data.py), rather than looping through rows or utilizing Pandas' standard `to_sql` (which compiles individual or batched SQL `INSERT` expressions), we leverage PostgreSQL's native `COPY` feature:
```python
with open(csv_path, 'r') as f:
    cursor.copy_expert(f"COPY {table_name} FROM STDIN WITH (FORMAT CSV, HEADER TRUE)", f)
```
* **Performance**: `COPY` streams data directly into the database binary table layout, completely bypassing the SQL parser and execution planner. This is 10x-100x faster than standard inserts.
* **Memory Optimization**: By streaming files chunk-by-chunk from disk to the network socket, we maintain a small memory footprint, preventing Out-of-Memory (OOM) errors that can occur when reading large files entirely into memory.

### Fast, Reproducible Dependency Management (`uv`)
This folder uses `uv` (developed in Rust) to manage Python dependencies and virtual environments.
* **Why uv?** It is up to 100x faster than standard `pip` and handles virtual environments, packages, and lockfiles seamlessly.
* **Setup**:
  ```bash
  # Initialize environment
  uv sync
  source .venv/bin/activate
  ```

---

## 3. Directory Structure

* [`load_data.py`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/load_data.py): Main ingestion script that connects to Ghost DB and runs PostgreSQL COPY operations.
* [`pyproject.toml`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/pyproject.toml) / [`uv.lock`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/uv.lock): Dependencies and lock files for the python ingestion setup.
* [`walmart_dataset/`](file:///Users/subhangidhasmana/Documents/agentic-db-cloud-lakehouse-etl/agentic-db-ingestion/walmart_dataset): Contains source data CSVs and SQL DDL schemas.
* `notes.txt`: Quick reference for Ghost DB commands.

---

## 4. Setup and Execution

1. Make sure you are inside the ingestion directory:
   ```bash
   cd agentic-db-ingestion
   ```
2. Setup your local environment and dependencies:
   ```bash
   uv sync
   source .venv/bin/activate
   ```
3. Ensure `.env` is populated with the correct PostgreSQL connection string from Ghost DB:
   ```env
   POSTGRES_CONNECTION_STRING="postgresql://<user>:<password>@<host>:<port>/<dbname>"
   ```
4. Run the ingestion script:
   ```bash
   python load_data.py
   ```
