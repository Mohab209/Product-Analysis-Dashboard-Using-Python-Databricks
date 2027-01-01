# 📊 Product Analysis Dashboard (Python + Databricks + Streamlit)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![Databricks](https://img.shields.io/badge/Databricks-555555?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square)

An end-to-end Product Analytics Dashboard built using Python, Databricks, and Streamlit.  
The project focuses on live data extraction and interactive visualization with automated refresh and cloud deployment.

---

## 🚀 Live Demo
https://analysis-dashboard-using-with-python-databricks-ttw5b69.streamlit.app/

---

## 📌 Project Overview

This project demonstrates a complete analytics pipeline from data source to deployed dashboard:

- Connecting to a Databricks SQL Warehouse  
- Extracting data using databricks_sql_connector  
- Loading data into Pandas DataFrames   
- Building an interactive dashboard using Streamlit  
- Deploying the application on Streamlit Cloud  
- Securing credentials using Streamlit Secrets  
- Automating data refresh for fresh insights  
- Customizing Streamlit UI (layout, colors, and design)

---

## 🛠️ Tech Stack

- Python  
- Databricks SQL Warehouse  
- SQL  
- Pandas  
- Streamlit  
- Streamlit Cloud  

---

## 🔄 Architecture / Data Flow

Databricks SQL Warehouse → Data Extraction → Pandas DataFrame → Streamlit Dashboard → Deployment on Streamlit Cloud

---

## 🎨 Features

- Data cached and refreshed every 24 hours  
- Interactive visual analytics  
- Clean and customizable UI  
- Secure credential management  
- Automated refresh pipeline  
- Cloud deployment 

---

## 🎯 Key Learnings

- Connecting Python with Databricks SQL Warehouse  
- Building end-to-end analytics dashboards  
- Working with warehouse data pipelines  
- Secure secrets management in Streamlit  
- Deploying production-ready apps  
- Streamlit UI/UX customization

---

## ⚙️ Run locally

The app reads the table `products.gold.gold_products` from your Databricks SQL Warehouse.

```bash
pip install -r requirements.txt
# add DATABRICKS_HOST, DATABRICKS_HTTP_PATH and DATABRICKS_TOKEN to .streamlit/secrets.toml (never commit it)
streamlit run app.py
```

---

**Mohab Ahmed** · Junior Data Analyst | Data Analysis Instructor | PL-300

[LinkedIn](https://www.linkedin.com/in/mohabhigazy) · [More projects](https://github.com/Mohab209)
