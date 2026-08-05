# Predictive Analytics of Toronto Construction Permits (2015–2025)

## Overview

This project applies predictive analytics, machine learning, and time series forecasting to analyze Toronto construction permit data from 2015 to 2025. The objective is to support municipal planning by predicting construction costs, identifying high-value permits, and forecasting future permit demand.

## Business Problem

Municipal governments process thousands of construction permits every year. Efficient planning requires understanding:

- What factors influence construction costs?
- Which permits are likely to be high-value?
- How many permits are expected in the future?

This project answers these questions using statistical and machine learning models.

## Dataset

- **Source:** Toronto Open Data Portal
- **Study Period:** 2015–2025
- **Records:** 126,000+ building permits

The dataset is included in this repository under the **Data** folder. The notebook loads the dataset using a relative file path, making the project reproducible across different environments.

## Project Workflow

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Regression Modeling
- Classification Modeling
- Time Series Forecasting
- Model Evaluation

## Models Used

### Regression
- Linear Regression
- Log-Transformed Linear Regression
- Random Forest Regression

### Classification
- Logistic Regression
- Random Forest Classifier

### Time Series Forecasting
- Naive Forecast
- SARIMA

## Results

- Random Forest Regression achieved the best performance for construction cost prediction.
- Random Forest Classifier achieved approximately **78% classification accuracy** with a **ROC-AUC of 0.86**.
- SARIMA reduced forecasting error compared with the baseline forecasting model.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- SciPy
- Jupyter Notebook

## Repository Structure

```text
predictive-analytics-toronto-permits/
│
├── Data/
│   └── building_permits.csv
│
├── Notebooks/
│   └── construction_permit_prediction.ipynb
│
├── Presentation/
│   └── Final_Presentation.pptx
│
├── Report/
│   └── Final_Project_Report.pdf
│
├── README.md
└── requirements.txt
```

## Getting Started

1. Clone or download this repository.
2. Ensure all required Python libraries are installed using:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```
Notebooks/construction_permit_prediction.ipynb
```

4. Run the notebook from top to bottom.

## Team Members

- Daphne Oketch
- Albert Ojukwu
- Joseph Ubani
- Precious Iheanacho
- Sulaiman Abdulmajeed

## Acknowledgements

This project was completed as part of the **DAMO 510 – Predictive Analytics** course in the Master of Data Analytics program at the University of Niagara Falls, Canada.