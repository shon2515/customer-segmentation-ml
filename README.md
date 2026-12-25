
# Customer Segmentation Using Machine Learning

An end-to-end machine learning and business analytics project that segments retail customers based on their purchasing behavior using RFM analysis and K-Means clustering.

## Project Overview

This project transforms historical retail transactions into actionable customer segments, helping businesses understand customer behavior, identify high-value customers, and develop targeted marketing strategies.

## Key Results

| Metric | Result |
|---|---:|
| Original Transaction Records | 541,909 |
| Analyzed Customers | 4,338 |
| Customer Segments | 4 |
| Final Silhouette Score | 0.33 |
| Statistical Baseline Score (K=2) | 0.43 |
| Champions Customer Share | 16.9% |
| Champions Revenue Share | 65.2% |

**Key Business Finding:** Approximately 16.9% of customers contribute 65.2% of total purchase revenue.

## Customer Segments

| Segment | Customers | Customer Share | Revenue Share |
|---|---:|---:|---:|
| Champions | 731 | 16.9% | 65.2% |
| Regular Customers | 1,177 | 27.1% | 23.8% |
| Promising Customers | 889 | 20.5% | 4.9% |
| Inactive Customers | 1,541 | 35.5% | 6.1% |

## Business Dashboard

![Customer Segmentation Dashboard](images/customer_segment_dashboard.png)

## Customer Segmentation Visualization

![PCA Visualization](images/customer_segmentation_pca.png)

An interactive 3D visualization is also available in the images directory.

## Revenue Contribution

![Revenue Contribution](images/customer_vs_revenue_share.png)

## RFM Analysis

Customer behavior is represented using three features:

- **Recency:** Days since the last purchase.
- **Frequency:** Number of unique purchase invoices.
- **Monetary:** Total customer spending.

![RFM Distributions](images/rfm_distributions.png)

## Machine Learning Workflow

1. Data loading and inspection
2. Data cleaning and validation
3. Exploratory data analysis
4. RFM feature engineering
5. Log transformation
6. Feature standardization
7. Optimal cluster evaluation
8. K-Means clustering
9. PCA and interactive 3D visualization
10. Customer profiling
11. Business recommendations
12. Report export and model persistence

## Model Evaluation

Multiple K-Means configurations from K=2 to K=10 were evaluated using:

- Elbow Method
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Score

![Model Evaluation](images/clustering_evaluation.png)

Although K=2 achieved stronger internal clustering metrics, K=4 was selected to provide more detailed and interpretable business segments.

## Customer Segment Heatmap

![RFM Heatmap](images/customer_segment_heatmap.png)

## Business Recommendations

| Segment | Recommended Strategy |
|---|---|
| Champions | VIP rewards and exclusive offers |
| Regular Customers | Loyalty programs and personalized offers |
| Promising Customers | Repeat purchase incentives and cross-selling |
| Inactive Customers | Win-back campaigns and targeted promotions |

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- OpenPyXL
- Joblib
- Jupyter Notebook
- Visual Studio Code

## Dataset

UCI Online Retail Dataset

Source: https://archive.ics.uci.edu/dataset/352/online+retail

Download the dataset and place it in the data directory using the filename specified in the notebook.

## Project Structure

```text
customer-segmentation-ml/
├── data/
├── images/
├── models/
├── outputs/
├── customer_segmentation.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Clone the repository and open the project directory.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open customer_segmentation.ipynb in VS Code or a compatible Jupyter environment and execute the notebook sequentially.

## Deliverables

- Customer segmentation notebook
- Customer-level segmentation results
- Business analytics dashboard
- Model evaluation visualizations
- Interactive 3D visualization
- CSV reports
- Formatted Excel report
- Reusable trained model and preprocessing artifacts

## Limitations

- The model uses historical transaction data.
- RFM does not capture every aspect of customer behavior.
- Revenue represents positive purchases rather than net revenue or profit.
- K=4 prioritizes business interpretability over the strongest internal clustering scores.
- Marketing recommendations require real-world validation.

## Applications

- Retail analytics
- E-commerce customer segmentation
- Customer relationship management
- Targeted marketing
- Customer retention analysis
- Business intelligence

## Author

**Shakhzod Boymatov**

AI Research | Machine Learning | Data Analytics
