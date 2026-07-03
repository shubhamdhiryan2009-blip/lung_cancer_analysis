# Lung Cancer Analysis & Prediction

An end-to-end data science and machine learning pipeline designed to predict the likelihood of lung cancer based on demographic factors and symptomatic data. This project covers comprehensive Exploratory Data Analysis (EDA), addresses severe class imbalance using SMOTE, and compares classification algorithms to optimize predictive performance.

---

## 📌 Project Overview
Lung cancer is one of the leading causes of cancer-related mortality globally. Early detection plays a pivotal role in improving survival rates. This project leverages survey data containing clinical symptoms and lifestyle factors to build a predictive classification model. 

Key challenges addressed in this workflow include removing duplicate records to eliminate algorithmic bias and using synthetic oversampling techniques to resolve a heavily skewed target class distribution.

---

## 📂 Data Source & Processing
The dataset utilized in this analysis is the **Lung Cancer Dataset**, available on [Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/lung-cancer). 

### Data Preprocessing Steps:
*   **Feature Standardization:** Cleaned column headers by converting text to lowercase and formatting text spaces (`fatigue_`, `allergy_`, etc.).
*   **Deduplication:** Identified and dropped duplicate rows, streamlining the dataset size from 309 down to **276 unique observations**.
*   **Categorical Encoding:** Converted object data types into numerical flags (`gender`: M=1, F=0; `lung_cancer`: YES=1, NO=0).
*   **Class Balancing (SMOTE):** The original data was heavily skewed (238 positive cases vs. only 38 negative cases). Synthetic Minority Over-sampling Technique (SMOTE) was applied to balance the dataset perfectly at **238 cases per class** (476 total samples), preventing model bias toward the majority class.

---

## 🚀 Key Insights from EDA
*   **Age Risk Profiles:** The dataset is left-skewed, concentrating heavily on an older population. The peak risk zone for lung cancer diagnoses falls squarely between **55 and 65 years**. Diagnosis in the 20s and 30s is extremely rare.
*   **Gender and Diagnosis:** Median age for diagnosis hovers around 62 years for both genders. However, male patients in this sample exhibit a broader diagnosis range starting as early as age 40, compared to females starting closer to 45.
*   **The Smoking Paradox:** Average smoking scores across both cancer-positive and cancer-negative groups were nearly identical (~1.54). In this specific cohort, behavioral attributes like anxiety, yellow fingers, and peer pressure displayed stronger individual correlations to the final diagnosis than isolated smoking habits.

---

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/lung-cancer-analysis.git](https://github.com/YOUR_USERNAME/lung-cancer-analysis.git)
   cd lung-cancer-analysis
