# Predictive Maintenance Machine Failure Prediction

## Objective 

This project focuses on predicting machine failures before they occur using machine sensor data. The goal is to identify machines that are at higher risk of failure so that maintenance can be scheduled earlier, reducing unexpected breakdowns and improving operational efficiency.

## Dataset

https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020


## Data Cleaning and Preparation

The following steps were performed:

- Checked data quality and missing values
- Explored feature distributions and relationships
- Analyzed correlations between machine parameters
- Prepared features for machine learning models
- Split the data into training and testing sets

## Exploratory Data Analysis (EDA)

The analysis explored:

- Distribution of machine failures
- Relationship between tool wear and failures
- Effect of torque on machine failure
- Relationship between air temperature and process temperature
- Comparison of operating conditions between failed and non-failed machines

## Machine Learning Models

The following classification models were trained and compared:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree

## Key Insights

- Machine failures are related to operating conditions and are not completely random.
- Higher tool wear and torque were associated with a greater risk of failure.
- Temperature-related features showed strong relationships with each other.
- Identifying failure cases is challenging because the dataset contains far fewer failures than normal operations.

## Results

The best-performing models achieved an accuracy of approximately **96.75%**.

However, accuracy alone does not fully describe performance because of the imbalance between normal and failure cases. Recall and F1-score were also considered to better evaluate the ability to detect failures.

## Conclusion

The analysis shows that machine failures are related to operating conditions such as tool wear and torque. These factors can help identify machines that may be at higher risk of failure. The company can use this information to schedule maintenance earlier, reduce unexpected breakdowns, and improve machine reliability.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
