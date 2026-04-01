# 📊 ETL Data Pipeline Project (Python)

## 📌 Description

This project demonstrates a simple **ETL (Extract, Transform, Load)** pipeline using Python.
The pipeline extracts data from multiple file formats (**CSV, JSON, XML**), transforms the data into a unified structure, and loads the final result into a CSV file.

This project is part of my learning journey to become a **Data Engineer**, focusing on understanding real-world data processing workflows.

---

## ⚙️ Features

- Extract data from:
  - CSV files
  - JSON files
  - XML files

- Combine data into a single DataFrame
- Perform basic data transformation
- Export transformed data into a CSV file
- Generate log file for tracking ETL process

---

## 🛠️ Tech Stack

- Python
- Pandas
- glob
- xml.etree.ElementTree
- datetime

---

## 🔄 ETL Workflow

### 1. Extract

- Read data from multiple sources:
  - `.csv`
  - `.json`
  - `.xml`

- Each file type is handled by a specific function

### 2. Transform

- Combine all extracted data into one DataFrame
- Clean and standardize the data format

### 3. Load

- Save transformed data into:
  - `transformed_data.csv`

- Record process into:
  - `log_file.txt`

---

## 📁 Project Structure

```
etl-data-pipeline/
│
├── etl_code.py
├── transformed_data.csv
├── log_file.txt
├── README.md
└── source_files/
```

---

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/BapakeEzio/etl-data-pipeline.git
```

2. Navigate to the project folder:

```bash
cd etl-data-pipeline
```

3. Install dependencies:

```bash
pip install pandas
```

4. Run the ETL pipeline:

```bash
python etl_code.py
```

---

## 📤 Output

After running the script, you will get:

- `transformed_data.csv` → final processed dataset
- `log_file.txt` → log of ETL process execution

---

## 🎯 Learning Objectives

- Understand ETL workflow (Extract, Transform, Load)
- Work with multiple data formats (CSV, JSON, XML)
- Use Pandas for data processing
- Implement logging in data pipelines
- Build a basic data engineering project

---

## 🚀 Future Improvements

- Load data into a database (SQLite / PostgreSQL)
- Add automation (scheduler / cron job)
- Improve data validation
- Add error handling & retry mechanism

---

## 👨‍💻 Author

**FahmiFP**
Aspiring Data Engineer | Background in Engineering & Oil & Gas Industry
Currently transitioning into Data Engineering 🚀

---

## ⭐ Notes

This is a beginner-level ETL project built to strengthen my fundamentals in data engineering.
More advanced projects will be added as I continue learning.
