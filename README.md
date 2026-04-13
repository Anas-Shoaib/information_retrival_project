# DSAI4202 — Big Data Analysis with Machine Learning using Apache Spark

**Project:** Predicting Whether a Tip Was Given on NYC Yellow Taxi Trips

**Course:** DSAI4202 — Big Data Analytics  
**Dataset:** NYC Yellow Taxi Trip Records — March & April 2024

---

## Team Members

| Name | Student ID | Role |
|---|---|---|
| Anas Shoaib | 60104434 | Data ingestion, cleaning, feature engineering |
| Alanood Alyafei | 60074158 | EDA, visualization, feature selection |
| Syed Quadri | 60104641 | Modelling, hyperparameter tuning, evaluation |

---

## Project Overview

We trained a binary classifier in Apache Spark MLlib to predict whether each NYC Yellow Taxi trip received a tip (`tip_given = 1` if `tip_amount > 0`). We filtered to credit-card trips (~5.04M of 7.1M total) because cash tips are not recorded by the TLC meter.

Four SparkML pipelines were compared: Logistic Regression, Decision Tree, Random Forest, and Gradient-Boosted Trees. Random Forest was tuned with `CrossValidator` + `ParamGridBuilder`.

**Best model:** Gradient-Boosted Trees — ROC-AUC **0.7564**

---

## Getting the Data

Download the two Parquet files from the NYC Taxi & Limousine Commission and place them in a `data/` folder in the project root:

- `yellow_tripdata_2024-03.parquet`
- `yellow_tripdata_2024-04.parquet`

Source: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

---

## Running the Notebook

The notebook (`DSAI4202_Group_Project.ipynb`) is written for **Google Colab** with Apache Spark. The first few cells install Java 17 and Spark automatically. Open it in Colab, ensure the `data/` files are accessible, and run all cells.

---

## Results Summary

| Model | ROC-AUC | Accuracy | F1 |
|---|---:|---:|---:|
| Logistic Regression | 0.7518 | 0.8267 | 0.8678 |
| Decision Tree | 0.6747 | 0.9628 | 0.9528 |
| Random Forest | 0.7379 | 0.9628 | 0.9528 |
| **Gradient-Boosted Trees** | **0.7564** | **0.9628** | **0.9528** |

---

## References

1. NYC Taxi & Limousine Commission — Trip Record Data: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
2. Apache Spark MLlib Guide: https://spark.apache.org/docs/latest/ml-guide.html
