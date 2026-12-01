# Event Spend Analytics – Linear Regression

## Project Overview
Event Spend Analytics is a Machine Learning project that uses **Linear Regression** to analyze event-related data and predict important event requirements.

The project focuses on predicting three key outcomes:

- **Actual Attendance:** Predict the number of people attending an event.
- **Food Quantity (KG):** Estimate the quantity of food required.
- **Total Event Budget (INR):** Predict the overall event expenditure.

The main objective is to understand event data, identify relationships between different variables, and build predictive models to support better event planning and budget management.

## Project Objectives
- Analyze event-related data using Python.
- Perform data cleaning and preprocessing.
- Explore patterns and relationships through Exploratory Data Analysis (EDA).
- Build Linear Regression models for three prediction targets.
- Evaluate model performance using different evaluation metrics.
- Improve model performance through feature selection and hyperparameter tuning.

## Technologies & Libraries Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Loading and Understanding
- Load the event dataset.
- Understand dataset structure, columns, and data types.
- Check dataset information and statistical summaries.

### 2. Data Cleaning and Preprocessing
- Check missing values and duplicate records.
- Separate input features and target variables.
- Handle missing numerical values using median imputation.
- Handle missing categorical values using most frequent imputation.
- Apply One-Hot Encoding to categorical features.

### 3. Exploratory Data Analysis (EDA)
Performed different visualizations to understand the dataset:

- Event Type Distribution
- Actual Attendance Distribution
- Food Quantity Distribution
- Total Event Budget Distribution
- Catering Type Distribution
- Invited Guests vs Actual Attendance
- Actual Attendance vs Food Quantity
- Attendance vs Total Event Budget
- Average Budget by Event Type
- Food Quantity by Catering Type
- Correlation Heatmap
- Pairplot of Important Numerical Variables

### 4. Model Building
Built three separate Linear Regression models to predict:

1. Actual Attendance
2. Food Quantity (KG)
3. Total Event Budget (INR)

The dataset was divided into:
- 80% Training Data
- 20% Testing Data

### 5. Model Evaluation
Evaluated model performance using:

- **R² Score:** Measures how well the model explains variations in the target variable.
- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **MSE (Mean Squared Error):** Measures the average squared prediction error.

### 6. Model Improvement
Applied feature selection using SelectKBest and F-Regression to identify important features.

### 7. Hyperparameter Tuning
Used:
- GridSearchCV
- RandomizedSearchCV
- K-Fold Cross-Validation

Compared model performance before and after tuning.

### 8. Model Visualization
Created:
- Actual vs Predicted graphs
- Residual Analysis plots
- Residual Distribution graphs
- Model Performance Comparison charts

## Project Structure

```text
Event_Spend_Analytics_Linear_Regression/
│
├── Event_Spend_Analytics
