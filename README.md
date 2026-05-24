# Sales Prediction using Python - CodeAlpha Internship

## Project Overview
This project builds a Machine Learning regression model to predict sales based on advertising budgets.

The model uses:
- TV Advertising Budget
- Radio Advertising Budget
- Newspaper Advertising Budget

to predict product sales.

---

## Objective
- Load and explore the advertising dataset
- Visualize relationships between advertising platforms and sales
- Train a regression model using Scikit-learn
- Evaluate model performance using regression metrics

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset Information
The dataset contains:
- 200 records
- Advertising budgets for TV, Radio, and Newspaper
- Sales values

The dataset contains no missing values.

---

## Exploratory Data Analysis
The dataset was analyzed using:
- `head()`
- `info()`
- `describe()`
- `isnull().sum()`

Visualizations included:
- Pairplot
- Correlation Heatmap
- Actual vs Predicted Sales Scatter Plot

### Key Findings
- TV advertising has the strongest positive correlation with sales
- Radio advertising also contributes to sales prediction
- Newspaper advertising has weaker impact on sales

---

## Machine Learning Model

### Model Used
Linear Regression

### Workflow
1. Data preprocessing
2. Feature selection
3. Train-test split
4. Model training
5. Prediction
6. Model evaluation

---

## Results

| Metric | Result |
|---|---|
| MAE | 1.27 |
| MSE | 2.90 |
| RMSE | 1.70 |
| R2 Score | 0.91 |

---

## Conclusion
The Linear Regression model successfully predicted sales using advertising data.

The model achieved a strong R2 Score of approximately 0.91, which indicates good prediction performance.

This project demonstrates:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Regression modeling
- Data visualization
- Machine Learning evaluation using Python

---

## Author
Marwan Tamer