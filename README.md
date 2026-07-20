# SmartCart Customer Segmentation System

## Problem Statement
SmartCart is an e-commerce platform with 2240 customers. 
The goal is to segment customers into meaningful groups 
using unsupervised ML to enable personalised marketing.

## Dataset
- 2240 customer records, 22 features
- Demographics, purchase behaviour, spending patterns

## Approach
- Missing value imputation (SimpleImputer)
- Feature engineering (Age, Tenure, Total Spending, 
  Purchase Frequency)
- Outlier removal via pairplot analysis
- StandardScaler normalization
- KMeans + Agglomerative Clustering comparison
- Optimal K selection via Elbow Method + Silhouette Score
- PCA-based 3D visualization

## Results — 4 Customer Segments
| Cluster | Profile | Strategy |
|---------|---------|----------|
| 0 | Budget Family Shoppers | Bundle deals |
| 1 | Premium Loyal Customers | Loyalty rewards |
| 2 | High Value Regular | Personalised recommendations |
| 3 | Churn Risk Customers | Re-engagement campaigns |

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Seaborn, 
Matplotlib, SciPy, Kneed
