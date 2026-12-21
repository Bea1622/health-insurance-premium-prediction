# Health Insurance Premium Prediction

### Machine Learning & Predictive Analytics

**Beatrice Marowa | MBA, Business Analytics | Clarkson University**

---

## Project Overview

This academic project explores the relationship between demographic,
lifestyle, and health-related characteristics and health insurance
premiums using machine learning and predictive analytics.

The project analyzes a dataset containing 100,000 records and
25 columns to investigate premium patterns and compare the
performance of different regression models.

## Business Problem

Understanding the factors associated with health insurance premiums
can help organizations explore pricing patterns, evaluate analytical
models, and improve data-driven decision-making.

This project demonstrates how predictive analytics can be used
to investigate a complex business problem in the insurance industry.

## Project Objectives

- Explore health insurance premium patterns.
- Identify relationships between health characteristics and premiums.
- Clean and prepare data for machine learning.
- Develop and compare regression models.
- Evaluate predictive performance.
- Communicate analytical findings through visualizations.

## Dataset Overview

| Attribute | Description |
|---|---|
| Total Records | 100,000 |
| Total Columns | 25 |
| Target Variable | Insurance Premium |
| Analysis Type | Regression |
| Data Source | Kaggle |

### Selected Variables

- Age
- Body Mass Index (BMI)
- Blood Sugar Level
- Exercise Frequency
- Sleep Duration
- Mental Health Status
- Chronic Pain
- Medication Use
- Hydration Level
- Occupation
- Insurance Premium

**Dataset source:**

[Health Insurance Data - Kaggle](https://www.kaggle.com/datasets/raghusahoo/health-insurance-data)

## Project Methodology

### 1. Data Collection

Imported the health insurance dataset into Python
for statistical analysis and machine learning.

### 2. Data Cleaning

- Examined missing values.
- Reviewed data types.
- Applied missing-value imputation.
- Prepared numerical and categorical variables.

### 3. Exploratory Data Analysis

Used statistical analysis and data visualization to
investigate patterns and relationships within the dataset.

Visualizations included:

- Premium distribution
- Histograms
- Correlation heatmaps
- Scatter plots
- Box plots
- Categorical distributions

### 4. Data Preprocessing

- One-hot encoding
- Feature scaling
- Missing-value imputation
- Training, validation, and testing datasets

### 5. Machine Learning Models

The academic notebook explores the following models:

- Ridge Regression
- Decision Tree Regression
- Random Forest Regression
- Gradient Boosting Regression
- Support Vector Regression
- Artificial Neural Networks

## Model Performance

The following results are taken from saved test outputs
in the original academic notebook.

| Model | MSE | R² |
|---|---:|---:|
| Ridge Regression | 1,639.03 | 0.87 |
| Decision Tree | 3,422.76 | 0.73 |
| Random Forest | 2,452.73 | 0.81 |
| Gradient Boosting | 1,743.17 | 0.86 |

Ridge Regression achieved the strongest recorded R²
among the four models shown above.

These are historical academic results and have not been
independently reproduced.

## Performance Metrics

**Mean Squared Error (MSE):**

Measures the average squared difference between actual
and predicted premium values. Lower values indicate
smaller prediction errors.

**R-Squared (R²):**

Measures how much variation in the target variable is
explained by the model on the evaluated dataset.

## Business Applications

Similar analytical approaches can support:

- Insurance data analysis
- Risk assessment research
- Pricing pattern analysis
- Predictive modeling
- Business intelligence
- Strategic decision support

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow and Keras
- Jupyter Notebook
- Google Colab
- GitHub

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Statistical Analysis
- Predictive Analytics
- Machine Learning
- Model Evaluation
- Data Visualization
- Business Problem Solving

## Project Limitations

This project was completed for educational purposes.

The original analysis contains preprocessing and
evaluation limitations that should be addressed before
drawing definitive conclusions about model performance.

Future improvements include:

- Preventing data leakage.
- Improving model validation.
- Using a consistent independent test dataset.
- Correcting neural network regression evaluation.
- Examining model fairness and interpretability.

The model is not intended to determine actual insurance
premiums or provide insurance quotes.

## Project Files

[View the Python Analysis Notebook](Health_Insurance_Analysis.ipynb)

The original dataset must be obtained separately
from Kaggle, subject to its usage terms.

## About the Author

**Beatrice Marowa**

MBA - Business Analytics

Clarkson University, New York

Professional interests:

- Business Analytics
- Operations Management
- Predictive Analytics
- Business Intelligence
- Data-Driven Decision-Making

---

*Academic Project | Business Analytics Portfolio*

---

## Data Visualizations

### 1. Insurance Premium Distribution

This visualization shows the distribution and frequency
of insurance premium values across the dataset.

![Premium Distribution](premium_distribution.png)

### 2. Correlation Analysis

This heatmap illustrates statistical relationships between
numerical variables within the dataset.

![Correlation Heatmap](correlation_heatmap.png)

### 3. Health and Lifestyle Factors

This analysis explores relationships involving BMI,
blood sugar levels, exercise frequency, mental health,
and insurance premiums.

![Health Factors Analysis](health_factors.png)

These visualizations are taken from the original
academic Python analysis.
