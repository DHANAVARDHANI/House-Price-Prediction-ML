House Price Prediction Using Machine Learning

 1. Project Overview
House Price Prediction is a Machine Learning project that predicts house prices based on different features such as the number of bedrooms, bathrooms, living area, location, house condition and other property details.

This project uses three Machine Learning algorithms to predict and compare house prices.

 2. Objectives
- Predict house prices using Machine Learning.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and preprocess the dataset.
- Apply feature engineering, log transformation, encoding and feature scaling.
- Compare different regression algorithms.
- Identify the best-performing prediction model.

 3. Dataset
The project uses a CSV dataset named `data.csv`.

Dataset details:
- Total records: 4,600
- Total columns: 18
- Target variable: `price`

The dataset contains house-related information, including bedrooms, bathrooms, living area, lot size, location and house condition.

 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

 5. Machine Learning Algorithms
Three regression algorithms are implemented:

1. Linear Regression
2. Random Forest Regression
3. Gradient Boosting Regression

The models are compared using MAE, RMSE and R² Score.

 6. Project Workflow
1. Import required libraries.
2. Load the dataset.
3. Perform Exploratory Data Analysis.
4. Clean and preprocess the data.
5. Perform feature engineering.
6. Apply log transformation.
7. Perform categorical encoding.
8. Apply feature scaling.
9. Split the dataset into training and testing data.
10. Train three regression models.
11. Evaluate and compare model performance.
12. Perform residual analysis.
13. Predict house prices.
14. Save and reload the best-performing model.

 7. Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

 8. Project Files
- `House_Price_Prediction.ipynb` – Complete Google Colab notebook.
- `data.csv` – Dataset used for training and testing.
- `best_house_price_model.pkl` – Saved trained model.
- `README.md` – Project documentation.

 9. How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the notebook and dataset.
4. Execute the notebook cells in order.
5. View the model comparison and prediction results.

To load the saved model:

```python
import joblib

model = joblib.load('best_house_price_model.pkl')
print("Model loaded successfully!")
```

 10. Expected Outcome
The project predicts house prices using machine learning regression algorithms and identifies the best-performing model based on evaluation metrics.

11. Conclusion
This project demonstrates how Machine Learning can be used for house price prediction. By comparing Linear Regression, Random Forest and Gradient Boosting, the project helps identify a suitable model for predicting house prices.

---
**Project Domain:** Machine Learning  
**Project Title:** House Price Prediction Using Machine Learning
