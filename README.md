# Medical Insurance Cost Prediction using Linear Regression

## Project Overview

This project focuses on predicting individual medical insurance costs using **Linear Regression**, a supervised machine learning algorithm.

The project uses the Medical Cost Personal Dataset from Kaggle to understand how factors such as age, BMI, smoking habits, gender, and number of children influence individual medical insurance expenses.

The model is trained on historical insurance data and evaluated using R-squared and Adjusted R-squared metrics.

## Dataset

- **Dataset:** Medical Cost Personal Dataset
- **Source:** [Kaggle – Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Target Variable:** `charges` (individual medical insurance cost)

### Features Used

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of dependents |
| smoker | Smoking status |

The `region` column was excluded from the model.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Seaborn
- Scikit-learn

## Project Workflow

1. **Data Loading:** Imported the insurance dataset using Pandas.
2. **Exploratory Data Analysis:** Visualized the relationship between BMI, insurance charges, and smoking status using Seaborn.
3. **Data Preprocessing:** Converted categorical variables (`sex` and `smoker`) into numerical representations.
4. **Feature Selection:** Separated independent variables (X) and the target variable (y).
5. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data.
6. **Model Training:** Trained a Linear Regression model using Scikit-learn.
7. **Prediction:** Generated predictions on the test dataset.
8. **Model Evaluation:** Evaluated model performance using R-squared and Adjusted R-squared.

## Model Performance

The Linear Regression model achieved the following results:

| Evaluation Metric | Score |
|---|---:|
| R-squared | 0.7811 |
| Adjusted R-squared | 0.7770 |

These results indicate that the model explains approximately 78.11% of the variation in medical insurance charges on the test dataset.

## Repository Structure

```text
medical-insurance-cost-prediction/
│
├── medical_insurance_cost_prediction.ipynb
├── insurance.csv
└── README.md
```

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/medical-insurance-cost-prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd medical-insurance-cost-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install pandas seaborn scikit-learn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `medical_insurance_cost_prediction.ipynb` and run the cells.

## Future Improvements

- Experiment with other regression algorithms.
- Perform more extensive feature engineering.
- Compare model performance using additional evaluation metrics.
- Improve prediction accuracy through hyperparameter tuning and feature selection.

## Author

**Siddharth**

A machine learning project developed as part of my journey into Machine Learning and Data Science.
