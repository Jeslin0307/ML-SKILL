# Electric Vehicle Price Prediction Using Ridge Regression

## Project Overview

This project focuses on predicting the prices of Electric Vehicles (EVs) in India using Machine Learning.

The project uses the **Ridge Regression algorithm**, which is a regularized version of Linear Regression, to predict electric vehicle prices based on different vehicle specifications such as brand, model, driving range, power, and battery capacity.

Python libraries are used for data preprocessing, feature scaling, model training, prediction, and performance evaluation.

The main goal of this project is to understand the relationship between electric vehicle specifications and their prices and build a Machine Learning model that can predict EV prices.

## Project Objectives

- Analyze the Electric Vehicle dataset.
- Understand different electric vehicle specifications.
- Perform data exploration and statistical analysis.
- Check missing values and duplicate records.
- Convert categorical features into numerical values.
- Apply feature scaling using StandardScaler.
- Split the dataset into training and testing sets.
- Build a Ridge Regression model.
- Predict electric vehicle prices.
- Evaluate model performance using MAE, RMSE, and R² Score.
- Compare different Alpha values to identify a suitable Ridge Regression configuration.
- Visualize actual and predicted vehicle prices.

## Dataset Information

**Dataset Name:** ev_car_India_dataset.csv

The dataset contains information about electric vehicles available in India.

### Dataset Features

| Column Name | Description |
|---|---|
| Brand | Manufacturer or brand of the electric vehicle |
| Model | Model name of the electric vehicle |
| Price | Price of the electric vehicle (target variable) |
| Range | Driving range of the electric vehicle |
| Power | Power specification of the electric vehicle |
| Battery | Battery capacity of the electric vehicle |

### Dataset Summary

- Total Records: 26
- Total Columns: 6
- Brand Categories: 12
- Unique Vehicle Models: 26
- Missing Values: 0
- Duplicate Records: 0

## Technologies & Libraries Used

| Technology / Library | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Loading and Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Scikit-learn | Machine Learning |
| Train Test Split | Splitting Dataset |
| StandardScaler | Feature Scaling |
| Ridge Regression | Price Prediction |
| MAE | Model Evaluation |
| RMSE | Model Evaluation |
| R² Score | Model Performance Evaluation |
| Jupyter Notebook | Development Environment |

## Project Workflow

### 1. Import Required Libraries

Imported the necessary Python libraries:

- Pandas
- NumPy
- Matplotlib
- Scikit-learn

These libraries are used for data manipulation, numerical calculations, visualization, model building, and evaluation.

### 2. Load the Dataset

Loaded the EV dataset using Pandas.

```python
df = pd.read_csv("ev_car_India_dataset.csv")
```

### 3. Data Exploration

Performed initial data exploration to understand the dataset.

The following functions were used:

- `head()` – Displays the first five records.
- `shape` – Displays the number of rows and columns.
- `info()` – Provides information about dataset columns and data types.
- `describe()` – Provides statistical summaries.
- `columns.tolist()` – Displays column names.
- `isnull().sum()` – Checks missing values.
- `duplicated().sum()` – Checks duplicate records.

### 4. Data Preprocessing

Converted categorical columns into numerical format using Pandas `get_dummies()`.

```python
df = pd.get_dummies(df, drop_first=True)
```

This process converts categorical features such as Brand and Model into numerical dummy variables.

The `drop_first=True` parameter removes the first category from each encoded feature to avoid redundant dummy variables.

### 5. Feature Selection

Separated the input features and target variable.

**Input Features (X):**

All columns except Price.

**Target Variable (y):**

Price.

```python
X = df.drop("Price", axis=1)
y = df["Price"]
```

The model uses vehicle specifications to predict the electric vehicle price.

### 6. Train-Test Split

Divided the dataset into training and testing sets.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

The training dataset is used to train the model, while the testing dataset is used to evaluate its performance.

### 7. Feature Scaling

Applied StandardScaler to standardize the input features.

```python
scaler = StandardScaler()

X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```

Feature scaling helps bring numerical features into a comparable scale.

The scaler is fitted only on the training data to avoid data leakage.

### 8. Ridge Regression Model

Implemented the Ridge Regression algorithm.

```python
model = Ridge(alpha=1.0)
model.fit(X_train, y_train)
```

Ridge Regression is a regularized Linear Regression algorithm that uses L2 regularization to reduce overfitting.

**Model Configuration:**

- Algorithm: Ridge Regression
- Alpha: 1.0
- Test Size: 20%
- Random State: 42

The model learns the relationship between vehicle specifications and prices using the training dataset.

### 9. Model Coefficients and Intercept

Extracted the model coefficients and intercept.

```python
print("Coefficients:", model.coef_)
print("Intercept:", model.intercept_)
```

- Coefficients represent the influence of input features on the predicted price.
- Intercept represents the baseline prediction value.

### 10. Price Prediction

Generated predictions for both training and testing datasets.

```python
y_train_pred = model.predict(X_train)
y_test_pred = model.predict(X_test)
```

The predicted prices are compared with actual prices to understand model performance.

### 11. Model Evaluation

Evaluated model performance using the following metrics:

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted prices.

**Root Mean Squared Error (RMSE)**

Measures prediction errors by calculating the square root of the Mean Squared Error.

**R² Score**

Measures how well the model explains the variation in the target variable.

### 12. Alpha Parameter Comparison

Tested different Alpha values to understand their effect on Ridge Regression performance.

```python
alphas = [0.01, 0.1, 1, 10, 100]
```

For each Alpha value, the model was trained and evaluated using:

- MAE
- RMSE
- R² Score

The results were stored in a DataFrame for comparison.

The Alpha values help understand the effect of regularization strength on model performance.

### 13. Data Visualization

Created different visualizations to analyze model performance.

**Alpha vs R² Score**

Displays how the R² Score changes with different Alpha values.

**Alpha vs RMSE**

Displays how the reported RMSE changes with different Alpha values.

**Alpha vs MAE**

Displays how the MAE changes with different Alpha values.

**Actual Price vs Predicted Price**

A scatter plot is used to compare actual electric vehicle prices with predicted prices.

### 14. Best Alpha Selection

Selected the Alpha value with the minimum reported RMSE from the comparison DataFrame.

The notebook identifies:

- Best Alpha
- Best MAE
- Best RMSE
- Best R² Score

This helps compare the tested Ridge Regression configurations.

## Model Evaluation Results

The notebook records the following training results for the initial Ridge Regression model:

| Evaluation Metric | Recorded Value |
|---|---:|
| Training MAE | 0.3741 |
| Training RMSE (reported) | 0.6116 |
| Training R² Score | 0.9994 |

### Alpha Comparison Results

The notebook reports the following results:

| Alpha | MAE | Reported RMSE | R² Score |
|---:|---:|---:|---:|
| 0.01 | 11.3233 | 3.3650 | 0.5745 |
| 0.1 | 11.3096 | 3.3630 | 0.5745 |
| 1 | 11.1864 | 3.3446 | 0.5740 |
| 10 | 11.2952 | 3.3608 | 0.5514 |
| 100 | 16.3202 | 4.0398 | 0.3212 |

**Best Alpha identified by the notebook:** 1.0

**Important Metric Note:** The current notebook calculates the column named RMSE using `np.sqrt(mean_absolute_error(...))`, rather than the standard RMSE formula. Therefore, the RMSE values above are the notebook's reported values and should not be interpreted as mathematically correct RMSE results.

The correct RMSE calculation is:

```python
rmse = np.sqrt(mean_squared_error(y_test, pred))
```

The same correction should be applied to the training RMSE calculation. The evaluation results should be regenerated after correcting this formula.

## Project Structure

```text
ML-Week-04/
│
├── ML Week - 04.ipynb
│
├── ev_car_India_dataset.csv
│
└── README.md
```

## Installation & Execution

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd ML-Week-04
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `ML Week - 04.ipynb` and execute the notebook cells sequentially.

**Note:** Keep `ev_car_India_dataset.csv` in the same directory as the notebook so that the dataset can be loaded correctly.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Data loading and data exploration using Pandas.
- Data preprocessing techniques.
- Categorical feature encoding using get_dummies().
- Feature scaling using StandardScaler.
- Training and testing dataset splitting.
- Understanding Linear Regression and Ridge Regression.
- L2 Regularization.
- Predicting numerical values using Machine Learning.
- Evaluating regression models using MAE, RMSE, and R² Score.
- Comparing different Alpha values.
- Visualizing model performance using Matplotlib.

## Conclusion

This project demonstrates the application of Machine Learning for predicting Electric Vehicle prices in India using Ridge Regression.

By analyzing vehicle specifications such as brand, model, driving range, power, and battery capacity, the model learns patterns that help predict electric vehicle prices.

The project provides practical experience in data preprocessing, feature scaling, regression modeling, hyperparameter comparison, and model evaluation.

It also demonstrates how Machine Learning techniques can be applied to real-world automotive datasets to understand and predict vehicle pricing.

---
