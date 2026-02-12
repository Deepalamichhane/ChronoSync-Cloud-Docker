# 🚀 Project ChronoSync: Cloud & Docker Integration

## 📋 Project Overview
This project follows the **"Write → Package → Run"** methodology to build a scalable data environment.

* **Local (Windows/Git Bash):** Environment setup and initial data processing.
* **Cloud (Azure/Ubuntu):** Remote server management and secure data transfer.
* **Containerized (Docker):** Orchestrated services for data storage and management.

---

## 🛠️ Phase 1: Local & Cloud Environment
* **Local Setup:** Configured Git Bash and WSL2 for Linux-compatible command-line operations.
* **Cloud Access:** Established secure SSH connections to an Ubuntu server (`20.6.92.216`) using RSA/PEM keys.
* **Data Cleaning:** Leveraged `awk` to extract specific columns (ID, Name, City) from raw CSV data:
  ```bash
  awk -F ',' 'BEGIN {OFS=","} {print $1, $2, $5}' customers.csv > cleaner.csv



  services:
  db:
    image: postgres:15-alpine
    container_name: postgres_db
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password123
    ports:
      - "5432:5432"



Column,Type,Description
id,SERIAL,Primary Key (Auto-increment)
name,VARCHAR,Product Name
category,VARCHAR,"Electronics, Toys, Accessories, etc."
price,DECIMAL,Unit Price
stock,INTEGER,Inventory Quantity