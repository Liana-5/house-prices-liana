House Prices: Advanced Regression Techniques

Author: Liana Jorkntsyan

Project Type: Machine Learning – Regression

Project Overview

This project focuses on predicting house sale prices using Machine Learning regression techniques.

The project uses the House Prices: Advanced Regression Techniques dataset from Kaggle.

The main goal is to explore the data, prepare it for Machine Learning, build regression models, compare their performance, and predict house prices.

Project Structure
text
HOUSE-PRICES-LIANA/
│
├── data/
│   ├── raw/
│   │   ├── data_description.txt
│   │   ├── sample_submission.csv
│   │   ├── test.csv
│   │   └── train.csv
│   │
│   └── processed/
│       ├── train_processed.csv
│       └── test_processed.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   └── 02_Models.ipynb
│
├── results/
│   ├── figures/
│   └── model_comparison.csv
│
├── submissions/
│   ├── kaggle_score.png
│   └── submission_ridge.csv
│
└── README.md
Dataset

The dataset contains information about residential properties.

Training dataset: 1,460 houses with known sale prices.
Test dataset: 1,459 houses with unknown sale prices.
Target variable: SalePrice.

The original Kaggle dataset files are stored in data/raw/ and are not modified.

How to Run
Clone this repository:
bash
git clone https://github.com/Liana-5/house-prices-liana.git
Navigate to the project folder:
bash
cd HOUSE-PRICES-LIANA
Install the required libraries:
bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
Start Jupyter Notebook:
bash
jupyter notebook
Run the notebooks in the following order:
01_EDA.ipynb – Exploratory Data Analysis, data cleaning, and feature engineering.
02_Models.ipynb – Model training, evaluation, comparison, and Kaggle submission.

Note: The original dataset files are already stored in data/raw/. The first notebook processes the data and saves the resulting files in data/processed/. The second notebook uses these processed datasets.

Project Notebooks
01_EDA.ipynb – Exploratory Data Analysis

In this notebook, I performed:

Data loading and initial inspection.
Target variable analysis.
Missing values analysis and treatment.
Data visualization using different plots.
Outlier detection using the IQR method.
Feature Engineering.
One-Hot Encoding.
Preparation of processed datasets for Machine Learning.

Three new features were created:

HouseAge
TotalBathrooms
TotalSF
02_Models.ipynb – Machine Learning Models

In this notebook, I performed:

Loading and preparing processed datasets.
Building Linear Regression.
Building Ridge Regression.
Building Decision Tree Regressor.
Model evaluation using 5-Fold Cross Validation.
Hyperparameter tuning using GridSearchCV.
Model comparison.
Error Analysis.
Final model training and house price predictions.
Kaggle submission preparation.
Models and Results

I tested three regression models and compared their performance using Mean RMSE.

Model	Mean RMSE
Linear Regression	0.152739
Ridge Regression	0.147120
Decision Tree Regressor	0.192172

Best Model: Ridge Regression

Best Mean RMSE: 0.147120

Ridge Regression achieved the lowest Mean RMSE among the three tested models.

Hyperparameter Tuning

I used GridSearchCV to find a suitable alpha parameter for Ridge Regression.

Tested alpha values:

[0.1, 1, 10, 50, 100]

The best alpha was 10.

However, the tuned Ridge model achieved an RMSE of 0.152566, which was higher than the original Ridge model's RMSE of 0.147120.

Therefore, I selected the original Ridge Regression model.

Kaggle Submission

After selecting the final model, I trained it on the complete training dataset and generated predictions for 1,459 test houses.

The submission file was saved as:

submission_ridge.csv

Best Model: Ridge Regression
Kaggle Public Score: 0.13305
Submission Status: Complete

A screenshot of the Kaggle score is available in submissions/kaggle_score.png.

Technologies and Libraries
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
Sources
Kaggle Competition – House Prices: Advanced Regression Techniques
Kaggle Dataset
Scikit-learn Documentation
Conclusion

This project helped me understand and apply the complete Machine Learning workflow, from Exploratory Data Analysis and data preprocessing to model training, evaluation, and final predictions.

Among the three tested models, Ridge Regression achieved the best Mean RMSE.

Finally, I successfully submitted my predictions to the Kaggle competition and achieved a Public Score of 0.13305.

Thank you for visiting my project!

Created by Liana
