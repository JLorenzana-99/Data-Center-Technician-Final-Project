# System Monitor Dashboard

## Overview
This project is a Python-based system monitoring application with a Streamlit GUI and a SQLite database. It collects CPU, memory, disk, and ping metrics, stores them in `log.db`, and provides dashboards, alerts, and a health check view. A separate test script validates database integrity and metric ranges.

## Architecture
- **GUI Layer (Streamlit)**: `app.py`
  - Pages: Dashboard, Configuration (admin only), System Health Check, About.
  - Live metrics, filters, charts, summaries, and downloads.
- **Data Layer (SQLite)**: `log.db`
  - Tables: `system_log` (metrics), `alerts_log` (alert history), `users` (auth).
- **Monitoring/Collection**: `app.py` and `main.py`
  - Periodically collects metrics with `psutil` and pings `8.8.8.8`.
- **Validation/Test**: `test_script.py`
  - Verifies DB presence, schema, missing values, and metric ranges (0–100).
  - Optional auto re-run and report saving.

## Data Flow
1. Streamlit app initializes the database (if missing).
2. Metrics are sampled and written to `system_log`.
3. Alerts are generated if thresholds are exceeded and stored in `alerts_log`.
4. GUI reads data for visualization and summaries.
5. Test script validates schema and data quality, then prints a summary.

## Requirements
- Python 3.x
- Packages: `streamlit`, `psutil`, `pandas`

## How to Run
### 1) Start the Streamlit GUI
```bash
streamlit run app.py
```

### 2) Run the test script
```bash
python test_script.py
```
Optional flags:
```bash
python test_script.py --save
python test_script.py --rerun --rerun-attempts 3 --rerun-delay 5
```

## Test Results (Example)
```
Running Full System Test...
OK: Database file found.
OK: Loaded 120 records from system_log.
OK: Column check passed.
OK: No missing values detected.
OK: All system metrics within valid range (0-100).

===== Test Summary =====
Total Records: 120
Missing Values: 0
Invalid CPU Records: 0
Invalid Memory Records: 0
Invalid Disk Records: 0
System validation complete.
```

## Lessons Learned
- Validating schema and data ranges early prevents silent data corruption.
- Clear thresholds and alerts help separate normal activity from anomalies.
- Separating data collection, storage, and UI keeps the system maintainable.
- Automated test summaries make weekly verification fast and repeatable.

## File Guide
- `app.py`: Streamlit dashboard and monitoring logic.
- `main.py`: CLI-based data collection and alerts (legacy demo).
- `test_script.py`: Database validation and summary reporting.
- `log.db`: SQLite database with metrics and alerts.

## Results Summary
- Metrics collected and stored in SQLite.
- Alerts logged when thresholds are exceeded.
- GUI visualizes real-time metrics and historical trends.
- Health Check page confirms data validity.
- Test script verifies schema and data quality with a report.
