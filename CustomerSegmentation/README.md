# Customer Segmentation using K-Means Clustering

This project performs **Customer Segmentation** (market basket analysis) on mall customer data using the **K-Means Clustering** algorithm in Python. Customer segmentation is a crucial technique used by businesses to divide customers into groups based on shared characteristics (such as age, gender, annual income, and spending habits) to target them with personalized marketing strategies.

---

## 📊 Dataset Structure

The dataset `customer.csv` contains the following attributes of 200 mall customers:
*   `CustomerID`: Unique ID assigned to the customer.
*   `Gender`: Gender of the customer (`Male` / `Female`).
*   `Age`: Age of the customer.
*   `Annual Income (k$)`: Annual income of the customer in thousands of dollars.
*   `Spending Score (1-100)`: Score assigned by the mall based on customer behavior and spending nature.

---

## 🛠️ Implementation Steps

The analysis is structured into the following phases:
1.  **Exploratory Data Analysis (EDA):** Descriptive statistics and visual distributions of customer features (Gender count comparison, Age distribution, Annual Income density, and Spending Score analysis).
2.  **Determining Optimal Clusters ($K$):**
    *   **Elbow Method:** Plotting total intra-cluster sum of squares (WCSS) for $K = 1 \dots 10$.
    *   **Silhouette Method:** Measuring the quality of clustering for $K = 2 \dots 10$ using silhouette coefficients.
    *   **Gap Statistic:** Comparing total intra-cluster variation for different values of $K$ with their expected values under a null reference distribution.
3.  **K-Means Clustering:** Applying $K$-Means clustering with the optimal number of clusters ($K = 6$).
4.  **Dimensionality Reduction & Visualization:**
    *   Plotting clusters using 2D projection of features.
    *   Utilizing **Principal Component Analysis (PCA)** to project multi-dimensional customer features into 2 principal components for cluster separation.

---

## 🚀 Setup & Installation

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system.

### 2. Install Dependencies
Install all the required python packages using:
```bash
pip install -r requirements.txt
```

---

## 💻 Usage

You can run the segmentation code using either the Python script or the Jupyter Notebook:

### Run the Notebook
Open the notebook [segmentation.ipynb](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CustomerSegmentation/segmentation.ipynb) using Jupyter Lab, Jupyter Notebook, or VS Code:
```bash
jupyter notebook segmentation.ipynb
```

### Run the Python Script
Alternatively, run the script [segmentation.py](file:///d:/AI-ML%20Project%20Tutorials/TR-103%20Training/CustomerSegmentation/segmentation.py) directly:
```bash
python segmentation.py
```
