🚀 Stock Market Data Pipeline 

📌 Overview

This project is a complete end-to-end data engineering pipeline that fetches stock market data from an API, processes it, stores it in a data lake, loads it into a data warehouse, and visualizes it using a dashboard with real-time alerting.

---

🧱 Tech Stack

- Apache Airflow (Orchestration)
- Python (ETL logic)
- MinIO (S3 Data Lake)
- PostgreSQL (Data Warehouse)
- Astro SDK
- Docker (Containerization)
- Metabase (Dashboard)
- Slack (Monitoring & Alerts)

---

⚙️ Pipeline Flow

1. Fetch stock data from API (Yahoo Finance)
2. Perform data validation & error handling
3. Format data into CSV
4. Store data in MinIO (S3)
5. Load data into PostgreSQL using Astro SDK
6. Visualize data in Metabase dashboard
7. Send alerts using Slack (success/failure)

---

🔁 Airflow DAG

- Tasks:

   - is_api_available
   - get_stock_prices
   - format_prices
   - store_prices
   - get_formatted_csv
   - load_to_dw

- Used XComs for dynamic data passing

📊 Dashboard

Built using Metabase:

- Average Closing Price
- Volume Trends
- Time-series visualization

---

🔔 Slack Alerts

- DAG Success Notification
- DAG Failure Notification

---

📸 Screenshots

See "/screenshots" folder

---

🧠 Key Learnings

- Building real-world data pipelines
- Debugging distributed systems
- Working with Airflow XComs
- Managing secrets via connections
- Containerized architecture using Docker

---

🚀 How to Run

astro dev start

---

👨‍💻 Author

Pranjal  B Pinto