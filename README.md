# django-etl-dashboard

Example of an **ETL / data pipeline dashboard** built with Django, DRF, Pandas, and PostgreSQL.  
The project demonstrates how to import CSV files, validate and load them into a database, expose reports via API, log events and errors, and schedule recurring jobs with Celery Beat.

---

## Goals

This repository is meant to showcase:

- Working with **data pipelines** and **ETL** (Extract → Transform → Load)
- Automation and **scheduling** of recurring jobs
- Building **reporting dashboards** using Django Admin / custom views
- Exposing data through a **REST API** (DRF)
- Tracking **logs** for imports, events, and errors

---

## Tech stack

- **Language:** Python
- **Web framework:** Django
- **Admin / UI:** Django Admin + basic HTML views (optional)
- **API:** Django REST Framework (DRF)
- **Data processing:** Pandas
- **Database:** PostgreSQL
- **Background jobs:** Celery + Celery Beat
- **Containerization (optional):** Docker / docker-compose

---

## Features

### 1. CSV import → validation → database

- Upload CSV files through:
  - Django Admin
  - or a simple upload view / API endpoint
- Use **Pandas** for:
  - Parsing CSV
  - Basic cleaning and type conversion
  - Schema validation (required columns, data types, ranges)
- Store validated data in PostgreSQL models
- Maintain **ImportJob** records:
  - File name
  - Status (pending, processing, completed, failed)
  - Number of processed rows
  - Number of errors
  - Timestamps

### 2. Reporting

- Basic **reports** exposed via:
  - Django Admin list views and filters
  - Optional HTML dashboard page
- Examples:
  - Aggregated sums / averages
  - Grouped statistics by category, date, etc.
- Use Django ORM + optional Pandas aggregations for more complex metrics.

### 3. Export API (DRF)

- REST API endpoints to fetch:
  - Raw imported records
  - Aggregated report data
  - Import job statuses and logs
- Supports:
  - Pagination
  - Filtering (by date range, status, etc.)
  - Optional CSV/JSON export endpoints

### 4. Event & error logging

- **Import logs**:
  - Validation errors for individual rows
  - High-level errors (e.g. file format issues)
- **Event logs**:
  - When a job starts / finishes
  - Scheduler-triggered runs
- Logs available:
  - In the database (Log models)
  - In Django Admin
  - Optionally via API endpoints

### 5. Cron-like scheduler (Celery Beat)

- **Celery Beat** used to schedule recurring ETL jobs:
  - Periodic imports (e.g. pull CSV from a configured folder or URL)
  - Periodic recalculation of summary tables / materialized views
- Example schedules:
  - Daily import job at midnight
  - Hourly stats refresh
- Each scheduled run creates a new ImportJob / TaskExecution entry for visibility.

---

## Typical flow

1. User uploads a CSV file through the Django Admin or an upload endpoint.
2. A new **ImportJob** is created with status `pending`.
3. A Celery task is triggered to:
   - Read the CSV file with Pandas
   - Validate rows and convert data types
   - Save valid rows into PostgreSQL
   - Log any
