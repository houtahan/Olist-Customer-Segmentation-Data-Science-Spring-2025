# Customer Segmentation Using Clustering — Brazilian Marketplace Olist

A Data Science project focused on customer behavior analysis and segmentation using the Brazilian E-Commerce Public Dataset by Olist.

**Course:** Data Science — Assignment 3  
**University:** Shahid Beheshti University  
**Semester:** Spring 2025

---

## Project Overview

The objective of this project is to identify meaningful customer segments in the Brazilian Olist marketplace using unsupervised machine learning techniques.

The project follows an end-to-end data science workflow, including exploratory data analysis, multi-table data integration, customer-level feature engineering, clustering, model evaluation, and business interpretation.

Rather than treating individual orders as separate observations, the revised workflow aggregates transactional information to create a customer-level dataset using `customer_unique_id`.

## Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist, containing approximately 100,000 orders from 2016 to 2018.

The analysis uses nine interconnected CSV datasets:

- Customers
- Geolocation
- Orders
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Product Category Translation

**Dataset source:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The raw datasets are not included in this repository. They must be downloaded separately before running the notebook.

## Methodology

### 1. Exploratory Data Analysis
- Dataset inspection and statistical summaries.
- Missing-value and duplicate analysis.
- Purchase, payment, product, and delivery pattern exploration.
- Distribution analysis and visualization.

### 2. Data Preprocessing and Feature Engineering
- Aggregation of one-to-many transactional tables at the order level.
- Customer-level aggregation using `customer_unique_id`.
- Construction of purchasing, monetary, product, review, and delivery features.
- Missing-value imputation, logarithmic transformation, and standardization.

### 3. Clustering Models

**Baseline K-Means**
- Initial customer segmentation using 11 numerical features.
- Two-cluster solution.

**Hierarchical Clustering**
- Agglomerative clustering using Ward linkage.
- Evaluation on a representative customer sample.

**Feature-Selected K-Means**
- Spearman correlation analysis.
- Reduction of redundant features.
- Evaluation of cluster counts from 2 to 8.
- Selection of a four-cluster solution.

**RFM Segmentation**
- Independent segmentation based on Recency, Frequency, and Monetary value.
- Evaluation of cluster counts from 2 to 6.
- Selection of a two-cluster solution.

### 4. Model Evaluation and Interpretation

The models are evaluated using:
- Silhouette Score
- Davies–Bouldin Index
- Elbow Method
- PCA visualization
- Cluster size and customer-profile analysis

Additional exploratory analysis includes temporal stability evaluation using Gaussian Mixture Models (GMM).

## Key Results

| Model | Clusters | Silhouette | Davies–Bouldin |
|---|---:|---:|---:|
| Baseline K-Means | 2 | 0.2101 | 1.7125 |
| Hierarchical Clustering | 2 | 0.2115 | 2.0930 |
| Feature-Selected K-Means | 4 | 0.2191 | 1.3333 |
| RFM Clustering | 2 | 0.7139 | 0.4691 |

*Note: Silhouette scores are calculated using sampled observations as described in the project report. The hierarchical model is also fitted on a sample.*

### Final Customer Segments

The feature-selected K-Means model identifies four customer groups:

| Cluster | Customer Segment | Share |
|---|---|---:|
| 0 | Higher-Value Product Baskets | 36.40% |
| 1 | Lower-Spend Customers with Positive Experiences | 52.72% |
| 2 | Delivery-Friction Customers | 7.88% |
| 3 | Repeat-Purchase and Higher-Value Customers | 3.00% |

The independent RFM model identifies two groups:

- Repeat-purchase customers: 2,801 (3%).
- Predominantly one-time customers: 90,557 (97%).

These segments provide complementary perspectives on customer purchasing behavior and potential business opportunities.

## Business Insights

Based on the resulting customer profiles, the analysis suggests several potential business strategies:

- Personalized cross-selling and product bundling for higher-value customers.
- Targeted retention and repeat-purchase campaigns.
- Delivery performance investigation and service recovery for customers experiencing delays.
- Loyalty incentives for repeat purchasers.

These recommendations are exploratory and should be validated through controlled experiments before implementation.

## Repository Contents

| File | Description |
|---|---|
| `Olist-Customer-Segmentation.ipynb` | Complete Jupyter Notebook containing the analysis, preprocessing, feature engineering, clustering experiments, visualizations, and theoretical assignment responses. |
| `Olist-Customer-Segmentation-Report.pdf` | Final project report documenting the methodology, experimental results, customer profiles, and business recommendations. |
| `Brazilian-Marketplace-Olist-Doc.pdf` | Original university project brief and assignment documentation. |

## Installation and Execution

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn folium jupyter
```

Download the Olist dataset from Kaggle and extract the required CSV files into the working directory.

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Olist-Customer-Segmentation.ipynb` and execute the cells in order.

## Limitations

- The final feature-selected K-Means model demonstrates modest cluster separation.
- The RFM model primarily distinguishes repeat purchasers from predominantly one-time customers.
- Temporal stability results indicate limited agreement across the analyzed years.
- The free-shipping uplift prototype does not establish a causal treatment effect because actual treatment assignment is unavailable.
- The dataset represents historical transactions from 2016–2018.

## Conclusion

This project demonstrates an end-to-end customer segmentation workflow using real-world e-commerce data.

By combining customer-level feature engineering, multiple clustering approaches, model evaluation, and business interpretation, the analysis provides insights into purchasing behavior, customer value, and delivery experience.

The comparison between feature-based K-Means and RFM segmentation highlights how different unsupervised learning approaches can reveal complementary aspects of customer behavior.
