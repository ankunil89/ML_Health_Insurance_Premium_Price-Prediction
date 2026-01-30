# Health Insurance Premium Prediction

## Project Overview

This project builds a **machine learning model** that predicts **health insurance premiums**.

The goal is to help insurance underwriters quickly estimate premiums based on customer details such as **age, BMI, smoking habits, and medical history**.

This is **Phase 1 (MVP)** of the project. In this phase, we focus on model accuracy, deployment, and usability through a web application.

---

## Business Goal

* Reduce manual effort in premium calculation
* Provide fast and consistent premium estimates
* Enable underwriters to access predictions from anywhere

---

## Phase 1 Objectives

* Build a **high-accuracy prediction model (>97%)**
* Ensure **95% of predictions** have **less than 10% error** compared to actual values
* Deploy the model on the cloud
* Build a simple and interactive **Streamlit web app** for underwriters

---

## Dataset Description

The dataset contains historical insurance data.

### Input Features

* Age
* Gender
* Body Mass Index (BMI)
* Smoking status
* Number of dependents
* Region
* Medical history indicators

### Target Variable

* **Insurance Premium Amount**

---

## Notebook Workflow

### 1. Data Loading

* Loaded the dataset using Pandas
* Checked data shape and column details

### 2. Exploratory Data Analysis (EDA)

* Analyzed distributions of age, BMI, and premium
* Compared premiums across smokers vs non-smokers
* Checked correlations between features
* Identified missing values and outliers

### 3. Data Cleaning & Preprocessing

* Handled missing values
* Removed or capped outliers
* Converted categorical variables into numerical format
* Prepared final feature set for modeling

### 4. Model Training

Multiple regression models were trained:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor

### 5. Model Evaluation

Models were evaluated using:

* R² Score
* Mean Absolute Percentage Error (MAPE)

The best-performing model was selected based on accuracy and error constraints.

### 6. Final Model Selection

After comparing all models, the **Gradient Boosting Regressor** was selected as the final model.

**Why Gradient Boosting?**

* High prediction accuracy
* Handles non-linear relationships well
* Performs better with mixed feature types
* Reduces error by learning from previous mistakes

This model met the business requirement of:

* **>97% accuracy**
* **<10% error for at least 95% of predictions**

### 7. Model Saving

* The trained Gradient Boosting model was saved using `joblib`
* The saved model is loaded directly by the Streamlit application

---

## Streamlit Application

The Streamlit app allows underwriters to easily use the model.

### App Features

* Simple input form for customer details
* Real-time premium prediction
* Input validation to avoid incorrect values

### How It Works

1. User enters customer information
2. Data is processed in the background
3. Model predicts the insurance premium
4. Result is displayed instantly

---

## Deployment

* The application is deployed on the cloud
* Can be accessed through a web browser
* Designed to be secure and scalable

---

## Testing & Validation

* Tested on unseen data
* Ensured:

  * Model accuracy above 97%
  * Less than 10% prediction error for at least 95% of cases

---

## Deliverables

* Trained machine learning model
* Deployed Streamlit application
* Project documentation
* Training material for underwriters

---

## Future Work

* Straight-through processing (STP) for insurance quotes
* Full automation of premium generation
* Integration with policy systems
* Model monitoring and retraining pipelines
