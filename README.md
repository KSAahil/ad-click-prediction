# 🎯 Advertising Click Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/ML-Logistic_Regression-orange)
![Seaborn](https://img.shields.io/badge/Visualization-Seaborn-green)

## 📌 Project Overview
This project uses **Logistic Regression** to predict whether a specific internet user will click on an advertisement based on their demographic features and browsing history.

**The Business Value:**
In digital marketing, knowing which users are most likely to convert allows companies to optimize their ad spend. By accurately predicting click-through rates (CTR), businesses can target the right audience and reduce wasted advertising budget.

## 📊 Dataset Features
The analysis uses the `advertising.csv` dataset, which includes:
* **Daily Time Spent on Site:** Time in minutes consumer spent on the site.
* **Age:** Customer age in years.
* **Area Income:** Avg. Income of geographical area of consumer.
* **Daily Internet Usage:** Avg. minutes a day consumer is on the internet.
* **Ad Topic Line:** Headline of the advertisement.
* **City/Country/Timestamp:** Geographic and temporal data.
* **Clicked on Ad:** 0 or 1 (Target Variable).

## 🛠️ Methodology
1.  **Exploratory Data Analysis (EDA):** Analyzed age distributions and income vs. time spent relationships using Seaborn jointplots.
2.  **Data Cleaning:** Handled non-numeric features (Timestamp, Ad Topic) and prepared input vectors.
3.  **Modeling:** Trained a **Logistic Regression** model to classify users.
4.  **Evaluation:** Assessed performance using a Confusion Matrix and Classification Report (Precision, Recall, F1-Score).

## 🚀 How to Run Locally

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/KSAahil/ad-click-prediction.git](https://github.com/KSAahil/ad-click-prediction.git)
    cd ad-click-prediction
    ```

2.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch Jupyter Notebook**
    ```bash
    jupyter notebook notebooks/logistic_regression.ipynb
    ```

## 📂 Directory Structure
```text
├── data/               # Dataset (advertising.csv)
├── notebooks/          # Analysis and Modeling Notebook
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation