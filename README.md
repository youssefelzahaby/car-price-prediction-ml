# Car Price Prediction Project

This project is a simple Machine Learning application that predicts car prices based on different car features.  
The main goal of the project is to understand the relationship between car attributes and their prices through data analysis and machine learning modeling.

---

## Project Workflow

### 1. Data Cleaning
- Removed duplicate records to ensure data quality.
- Handled missing values by dropping incomplete rows.
- Checked dataset structure and data types.

---

### 2. Exploratory Data Analysis (EDA)
In this stage, I explored and understood the dataset using visualizations:
- Studied distribution of important features.
- Visualized relationships between features and car price.
- Detected patterns and correlations between variables.

Tools used:
- Histograms
- Scatter plots
- Box plots
- Line plots

---

### 3. Feature Selection
The most important features used for training the model were:

- enginesize
- horsepower
- curbweight
- citympg
- highwaympg
- carwidth
- carlength

These features were selected because they have strong influence on car price.

---

### 4. Model Training & Testing
- The dataset was split into training and testing sets:
  - 80% for training
  - 20% for testing
- A Machine Learning model was trained using the training data.
- The model learns patterns between car features and price.

---

### 5. Model Used
- Random Forest Regressor

---

### 6. Model Evaluation
The model was evaluated using:

- Mean Squared Error (MSE)
- R² Score

These metrics help measure how accurate the predictions are.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Goal
The main objective of this project is to practice:
- Data Cleaning
- Data Visualization
- Feature Selection
- Machine Learning Modeling
- Model Evaluation

and understand how real-world datasets can be used to build prediction models.

---

## Author
Yousef Elzahaby 
