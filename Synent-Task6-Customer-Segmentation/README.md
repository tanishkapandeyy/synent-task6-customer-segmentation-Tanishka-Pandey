# Customer Segmentation Using K-Means Clustering

## Project Overview

This project applies K-Means clustering to segment 200 mall customers based on their annual income and spending score.

The objective is to identify groups of customers with similar characteristics and spending behaviour, helping businesses develop more targeted marketing strategies.

## Dataset

**Dataset:** Mall Customer Segmentation Dataset

**Records:** 200 customers

**Original columns:**
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

1. Data loading and inspection
2. Data quality checks
3. Exploratory Data Analysis (EDA)
4. Feature selection
5. Feature scaling using StandardScaler
6. Optimal cluster selection using the Elbow Method
7. Cluster evaluation using the Silhouette Score
8. K-Means clustering
9. Customer segment analysis
10. Business recommendations

## Model Selection

Five clusters were selected based on the Elbow Method and Silhouette Score.

**Best Silhouette Score:** 0.5547 at K = 5.

## Customer Segments and Key Findings

| Cluster | Customers | Average Income ($k) | Average Spending Score |
|---|---:|---:|---:|
| 0 | 81 | 55.30 | 49.52 |
| 1 | 39 | 86.54 | 82.13 |
| 2 | 22 | 25.73 | 79.36 |
| 3 | 35 | 88.20 | 17.11 |
| 4 | 23 | 26.30 | 20.91 |

### Identified Segments

- Cluster 0: Average-income, average-spending customers.
- Cluster 1: High-income, high-spending customers.
- Cluster 2: Low-income, high-spending customers.
- Cluster 3: High-income, low-spending customers.
- Cluster 4: Low-income, low-spending customers.

## Key Business Insights

- Customers with similar incomes can demonstrate very different spending behaviours.
- High-income, high-spending customers represent an opportunity for premium marketing campaigns.
- High-income, low-spending customers may benefit from targeted engagement strategies.
- The largest segment consists of customers with average income and average spending scores.
- Different customer segments can be approached with different promotional strategies.

## Project Structure

```text
Synent-Task6-Customer-Segmentation/
│
├── data/
│   ├── Mall_Customers.csv
│   ├── Customer_Segments.csv
│   └── Cluster_Summary.csv
│
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── visuals/
│
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone this repository.
2. Install dependencies:

   `pip install -r requirements.txt`

3. Open the notebook:

   `notebooks/Customer_Segmentation.ipynb`

4. Run the notebook cells sequentially.

## Output Files

- `Customer_Segments.csv`: Customer records with assigned cluster labels.
- `Cluster_Summary.csv`: Summary statistics for each customer segment.
- `visuals/`: Project charts and visualisations.

## Conclusion

K-Means clustering successfully identified five customer segments based on annual income and spending score. The findings demonstrate how unsupervised machine learning can help businesses understand customer behaviour and develop more personalised marketing strategies.

## Internship

Synent Technologies — Data Science Internship

**Task:** Customer Segmentation

**Author:** Tanishka Pandey