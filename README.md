# Employee Burnout Prediction using Machine Learning

## 📌 Project Overview
Employee burnout is a growing problem that affects employee productivity, mental health, and organizational efficiency.  
This project focuses on predicting employee burnout levels using machine learning techniques based on workplace and mental health-related data.

The system helps organizations identify burnout at an early stage and take preventive measures to improve employee well-being.

---

## 🎯 Project Objectives
- Analyze employee data using tables and visualizations
- Identify factors that influence employee burnout
- Build a machine learning model to predict burnout rate
- Evaluate model performance using standard regression metrics

---

## 📊 Dataset Description
The dataset is provided in Excel format and contains employee-related information such as:
- Gender
- Company Type
- Work From Home availability
- Mental Fatigue Score
- Burn Rate (Target Variable)

The dataset is loaded and analyzed using **Pandas**, and initial insights are obtained through tabular exploration.

---

## 🧹 Data Preprocessing
The following preprocessing steps are performed:
- Handling missing values
- Encoding categorical variables into numerical format
- Separating feature variables and target variable
- Splitting the dataset into training and testing sets

These steps ensure clean and meaningful input for the machine learning model.

---

## 📈 Data Visualization
The project includes multiple visualizations to understand patterns and relationships in the data:
- Distribution plots to analyze burnout rate spread
- Scatter plots to observe the relationship between mental fatigue and burnout
- Bar charts to compare burnout levels across different categories

Visualizations help in better understanding the dataset and improving model interpretation.

---

## 🤖 Machine Learning Model
- **Algorithm Used:** Linear Regression
- The model is trained on the training dataset
- Predictions are generated on unseen test data

Linear Regression is used to understand the relationship between independent variables and burnout rate.

---

## 📐 Model Evaluation
The model performance is evaluated using the following metrics:
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R-squared Score (R²)

### 📊 Performance Results
- **Mean Squared Error (MSE):** 0.0031  
- **Root Mean Squared Error (RMSE):** 0.056  
- **Mean Absolute Error (MAE):** 0.045  
- **R² Score:** 0.9188 (~92%)

These results indicate that the model has **high accuracy and strong predictive capability**.

---

## 🛠 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

---

## ▶️ How to Run the Project
1. Clone the repository
2. Open the project folder in VS Code
3. (Optional) Activate virtual environment
4. Install dependencies:
   ```bash
   pip install -r Requirements.txt
    Next Run all cells from top to bottom
   Employee_Burnout_Prediction_1.ipynb

✅ Final Outcome

The project successfully predicts employee burnout levels

Graphs and tables provide clear insights into data patterns

The machine learning model achieves high accuracy

The project is suitable for real-world HR analytics and placement demonstrations

👤 Author

Dhanu
B.Tech Student | Machine Learning & Data Science Enthusiast