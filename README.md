🏠 Airbnb Price Prediction & EDA – Module 2 Project
📌 Project by: Aniket Kharat
🎓 Assigned by: AlmaBetter – Data Science Track (Module 2)
📖 Overview
This project focuses on analyzing and modeling Airbnb listings data to understand the key factors that influence listing prices. It involves Exploratory Data Analysis (EDA), Data Cleaning, Feature Engineering, and building a Linear Regression model to predict the price of listings.

🎯 Objective
To clean and preprocess the Airbnb dataset.

To analyze listing trends using visualizations.

To identify important features influencing the price.

To build a regression model to predict listing prices.

🗂️ Dataset
The dataset includes the following key columns:

id, name, host_id

neighbourhood_group, neighbourhood

latitude, longitude

room_type, price

minimum_nights, number_of_reviews

availability_365, etc.

📌 Source: Kaggle / Airbnb Open Data
📁 File: Included inside the notebook

⚙️ Technologies Used
Python

Pandas, NumPy – Data handling

Matplotlib, Seaborn – Data visualization

Scikit-learn – Machine learning

Jupyter Notebook – Development environment

🔍 Exploratory Data Analysis (EDA)
Distribution of listing prices

Room type frequency and price comparison

Neighborhood and location-wise trends

Availability across days in a year

Correlation between features

🧹 Data Preprocessing
Removed irrelevant columns (name, host_name, last_review)

Handled missing values in reviews_per_month

Removed outliers using quantile filtering

Applied One-Hot Encoding on categorical columns

Normalized numerical features

🤖 Model Building
Used Linear Regression for price prediction

Dataset split into 80% training and 20% testing

Evaluated using R² Score and Mean Squared Error

✅ Model Evaluation
Decent performance on training set

Slight overfitting observed on test set

Scope to improve using ensemble models

📌 Key Learnings
Real-world data requires significant cleaning.

EDA helps in uncovering hidden patterns and trends.

Linear Regression is a simple yet powerful baseline model.

Encoding and scaling are crucial for model performance.

🚀 Future Improvements
Use advanced models like Random Forest or XGBoost

Hyperparameter tuning for optimization

Add external features like seasonality, holiday data, etc.

Deploy the model using Flask or Streamlit

📁 File Structure
bash
Copy
Edit
Airbnb_project_module2.ipynb       # Jupyter Notebook with full code and analysis
README.md                          # Project documentation
🙌 Acknowledgements
Thanks to AlmaBetter for providing the opportunity to work on this end-to-end project as part of the second module in the Data Science curriculum.
