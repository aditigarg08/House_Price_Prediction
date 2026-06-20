# House_Price_Prediction

## Overview

This project predicts house prices using machine learning techniques based on various property features such as area, bedrooms, bathrooms, parking, air conditioning, and furnishing status.

## Dataset

The dataset used is the Housing Prices Dataset from Kaggle:
https://www.kaggle.com/datasets/yasserh/housing-prices-dataset

## Features

* Data loading and exploration
* Data cleaning and preprocessing
* Categorical feature encoding
* Linear Regression model
* Random Forest Regressor model
* Model evaluation using MAE, RMSE, and R² Score
* Data visualization with Matplotlib and Seaborn
* Feature importance analysis

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Google Colab / Jupyter Notebook

## Project Structure

HousePricePrediction/
│
├── analysis.ipynb
├── Housing.csv
├── summary.pdf
├── README.md
│
└── charts/
├── price_distribution.png
├── correlation_heatmap.png
└── actual_vs_predicted.png

## Results

The models were trained and evaluated on housing data. Random Forest Regressor achieved better performance compared to Linear Regression and identified the most influential features affecting house prices.

## Future Improvements

* Hyperparameter tuning
* Additional regression models
* Deployment using Flask or Streamlit
* Real-time house price prediction web application
