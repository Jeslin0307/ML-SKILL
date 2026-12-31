# Mall Customer Segmentation Using K-Means Clustering

## Project Overview

This project focuses on **Mall Customer Segmentation using Machine Learning**. It uses the K-Means Clustering algorithm to group mall customers based on their annual income and spending scores.

Customer segmentation helps businesses understand different types of customers, identify spending patterns, and develop better marketing strategies.

In this project, Python and Machine Learning techniques are used to analyze customer data, visualize spending behavior, and divide customers into five different clusters.

## Project Objectives

- Analyze mall customer data using Python.
- Perform Exploratory Data Analysis (EDA).
- Understand customer annual income and spending score distributions.
- Identify customer spending patterns using data visualization.
- Apply feature scaling using StandardScaler.
- Determine the optimal number of clusters using the Elbow Method.
- Implement K-Means Clustering.
- Visualize customer segments and cluster centroids.
- Evaluate clustering performance using the Silhouette Score.

## Dataset Information

**Dataset Name:** Mall_Customers.csv

The dataset contains information about 200 mall customers with the following five columns:

| Column Name | Description |
|---|---|
| CustomerID | Unique identification number of each customer |
| Gender | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Annual income of the customer in thousands of dollars |
| Spending Score (1-100) | Spending score assigned to the customer between 1 and 100 |

### Dataset Summary

- Total Records: 200
- Total Features: 5
- Missing Values: 0
- Duplicate Records: 0

## Technologies & Libraries Used

The following technologies and Python libraries are used in this project:

| Technology / Library | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Loading and Data Manipulation |
| Matplotlib | Data Visualization |
| Seaborn | Data Visualization Library |
| Scikit-learn | Machine Learning |
| StandardScaler | Feature Scaling |
| K-Means | Customer Clustering Algorithm |
| Silhouette Score | Clustering Evaluation |
| Jupyter Notebook | Development Environment |

## Project Workflow

### 1. Import Required Libraries

Imported the required Python libraries, including Pandas, Matplotlib, Seaborn, and Scikit-learn.

### 2. Load the Dataset

Loaded the Mall_Customers.csv dataset using Pandas.

### 3. Data Exploration

Performed initial data exploration using:

- `head()` – Displays the first five records.
- `shape` – Displays the number of rows and columns.
- `info()` – Provides dataset information.
- `isnull().sum()` – Checks for missing values.
- `duplicated().sum()` – Checks for duplicate records.
- `describe()` – Provides statistical summaries.

### 4. Exploratory Data Analysis (EDA)

Performed data visualization to understand customer characteristics and spending behavior.

Visualizations include:

- Annual Income Distribution Histogram.
- Spending Score Distribution Histogram.
- Annual Income Box Plot.
- Spending Score Box Plot.

### 5. Feature Selection

Selected the following two features for customer segmentation:

- Annual Income (k$)
- Spending Score (1-100)

These features are used as input variables for the clustering model.

### 6. Feature Scaling

Applied StandardScaler to standardize the selected features.

Feature scaling ensures that both features contribute appropriately to the clustering process.

### 7. Finding Optimal Clusters – Elbow Method

Used the Elbow Method to identify a suitable number of clusters.

Calculated Within-Cluster Sum of Squares (WCSS) for cluster values ranging from 1 to 10.

Based on the Elbow Method analysis, selected **5 clusters** for the K-Means model.

### 8. K-Means Clustering

Implemented the K-Means Clustering algorithm with the following configuration:

- Algorithm: K-Means Clustering
- Number of Clusters: 5
- Random State: 42
- N_init: 10

The model assigns each customer to one of the five clusters.

A new column named `Cluster` is added to the original dataset to store the cluster assignments.

### 9. Customer Segmentation Visualization

Created a scatter plot to visualize customer segmentation.

- X-axis: Annual Income
- Y-axis: Spending Score
- Different colors represent different customer clusters.
- Red X markers represent cluster centroids.

The centroids are converted back to the original feature scale using `inverse_transform()`.

### 10. Model Evaluation

Evaluated the clustering model using the **Silhouette Score**.

The Silhouette Score helps measure how well customers are grouped within their respective clusters and how separated the clusters are.

## Key Analysis Performed

- Customer data exploration and statistical analysis.
- Annual income distribution analysis.
- Spending score distribution analysis.
- Outlier visualization using box plots.
- Feature standardization.
- Optimal cluster selection using the Elbow Method.
- Customer segmentation using K-Means.
- Cluster centroid visualization.
- Clustering performance evaluation using Silhouette Score.

## Project Structure

```text
ML-Week-03/
│
├── ML Week - 03.ipynb
│
├── Mall_Customers.csv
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
cd ML-Week-03
```

### Step 3: Install Required Libraries

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `ML Week - 03.ipynb` and execute the cells sequentially.

**Important:** Keep `Mall_Customers.csv` in the same directory as the notebook to ensure the dataset loads correctly.

## Expected Outcomes

After completing this project, the following results can be obtained:

- Understanding of mall customer demographics and spending behavior.
- Identification of customer groups based on income and spending scores.
- Five customer clusters generated using K-Means.
- Visualization of customer segments and their centroids.
- Evaluation of clustering performance using the Silhouette Score.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Python programming for Machine Learning.
- Data preprocessing and data exploration.
- Exploratory Data Analysis (EDA).
- Data visualization techniques.
- Feature scaling using StandardScaler.
- Unsupervised Machine Learning.
- K-Means Clustering algorithm.
- Elbow Method for cluster selection.
- Silhouette Score for model evaluation.

## Conclusion

This project demonstrates how Machine Learning can be used to segment mall customers based on their annual income and spending scores.

By applying the K-Means Clustering algorithm, customers are divided into five groups with similar characteristics.

The analysis helps understand customer spending patterns and demonstrates how customer segmentation can support business decisions and targeted marketing strategies.

---

⭐ If you find this project useful, feel free to explore the notebook and dataset!
