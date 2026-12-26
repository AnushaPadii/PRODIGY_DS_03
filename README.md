# Task 3: Bank Customer Purchase Prediction

## Internship: Prodigy Infotech – Data Science Internship

### Dataset: UCI Bank Marketing Dataset

### Tools Used: Python (pandas, matplotlib, scikit-learn)

### Project Overview

Developed a decision tree classifier to predict whether a bank customer is likely to subscribe to a term deposit, using demographic and behavioural data.

### Analysis Performed

Checking for missing values and removing duplicate records.
Exploring the target distribution and subscription rate by job.
Encoding categorical features and excluding call duration to prevent data leakage.
Building and tuning the decision tree model with grid search.
Evaluating performance using a classification report, confusion matrix and ROC curve.
Visualizing the important features and the decision tree.

### Key Findings

Around 88.7% of customers in the test data did not subscribe.
The model achieved 85.0% accuracy on the test data.
It correctly identified 62% of actual subscribers.
Precision for subscribers was 39%, which shows some false alarms.

### Files Included

Jupyter notebook with data cleaning, analysis and model.
Bank Marketing dataset.
Charts and results file in the outputs folder.
