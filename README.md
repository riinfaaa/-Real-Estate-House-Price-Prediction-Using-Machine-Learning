# Real-Estate-House-Price-Prediction-Using-Machine-Learning

## 🚀 Project Overview

Accurately estimating property prices is vital in real estate. This project walks you through an end-to-end ML workflow—from raw dataset wrangling to advanced model training, evaluation, and ready-for-deployment outputs—built using Python, scikit-learn, and top-tier open source tools.

---

## 📦 Dataset Overview

Records: 332,096 property listings

Features: 32 columns

Key columns:

Property_type (encoded)
Property_status (encoded)
Price_per_unit_area
Property_building_status
City_name (encoded)
No_of_BHK
Price (target)
Size (in sq.ft.)
is_furnished, is_RERA_registered, is_ready_to_move 

Sample stats:

Average price: ₹15,362,950

Area range: 10–8,712,000 sq.ft.

BHK range: 0–15

---

## ⚙️ Pipeline Features

1. Data Exploration & Cleaning
Data import and summary statistics

Handling missing values, outliers, and type conversions

Encoding of categorical features (city, property type, status, etc.)

Intelligent extraction and construction of new features (e.g., price per square foot, ready-to-move flag)

2. Feature Engineering
Creation of binary and numerical indicators

Label encoding for model interpretability

Domain-driven selection of most predictive columns

3. Model Building & Selection
Trained and compared multiple regression models:

Linear Regression, Lasso, Ridge, ElasticNet

Decision Tree Regressor, Random Forest

XGBoost, LightGBM

Hyperparameter tuning for optimal accuracy

4. Evaluation & Visualization
Performance checked using RMSE, MAE, and R² on validation/test sets

Feature importance extraction and plotting

Plots: price distributions, model errors, key trends

5. Deployment-Ready Output
Best model saved with joblib for later use in APIs or web applications

Modular code blocks for easy adaptation and scaling

---

## 📊 Example Model Results

Model	Validation R²	RMSE (approx.)

Linear Regression	0.61	(depends on split)

Decision Tree	0.77	...

Random Forest	0.82	...

XGBoost	0.84	...

LightGBM	0.85	...

Actual values will depend on dataset and train/test split; see notebook for graphics and comparisons.

---

## 🛠️ Tech Stack

|    Tool             |       Description               |
|---------------------|---------------------------------|
| Python	            |  Programming and analysis       |
| Pandas, NumPy       |  Data manipulation and numerics | 
| Scikit-learn	      |  ML models & preprocessing      |
| XGBoost, LightGBM   |	 Gradient boosting regressors   | 
| Matplotlib, Seaborn	|  Visualization                  |
| Joblib	            |  Model serialization            |
| Google Colab	      |  Zero-setup, scalable compute   |





