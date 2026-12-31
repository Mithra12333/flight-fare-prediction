# flight-fare-prediction
Flight Fare Prediction using Machine Learning | Python, Pandas, Scikit-learn
# Flight Fare Prediction Using Machine Learning

## Project Overview
This project aims to predict flight ticket prices using machine learning algorithms. It helps customers estimate flight fares and plan their journeys accordingly.

## Objectives
- Analyze flight fare data and identify pricing patterns.
- Perform data cleaning and exploratory data analysis.
- Build and evaluate multiple machine learning models.
- Select the best-performing model for flight fare prediction.

## Dataset
The dataset contains flight information such as:
- Airline
- Date of Journey
- Source and Destination
- Route
- Departure and Arrival Time
- Duration
- Total Stops
- Additional Information
- Price (Target Variable)

## Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Data Preprocessing
- Handled missing values and duplicate records.
- Extracted useful features from date and time columns.
- Converted flight duration into minutes.
- Encoded categorical variables using One-Hot Encoding.

## Machine Learning Algorithms
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

## Model Performance

| Model | R² Score |
|---|---:|
| Linear Regression | 0.7153 |
| Decision Tree | 0.8371 |
| Random Forest | 0.9024 |
| Gradient Boosting | 0.8059 |

**Final Model:** Random Forest Regressor

- R² Score: 0.9024
- MAE: ₹619.12
- RMSE: ₹1,426.80

## Sample Prediction
The model predicted an estimated flight fare of ₹4,387.10 for a sample flight.

## Project Files
- `Flight Fare.ipynb` – Complete project notebook.
- `Flight_Fare.xlsx` – Dataset.
- `flight_price_model.pkl` – Saved machine learning model.
- `flight_price_preprocessor.pkl` – Saved preprocessing pipeline.
- ## Download Trained Model

The trained Random Forest model is available in GitHub Releases.

[Download Flight Price Prediction Model (.pkl)](https://github.com/Mithra12333/flight-fare-prediction/releases/tag/v1.0)

## Conclusion
The Random Forest Regressor achieved the best performance among the evaluated models, with an R² score of approximately 90.24%. The project demonstrates how machine learning can be used to estimate flight ticket prices based on flight details.

## Author
Data Science Project – Flight Fare Prediction
