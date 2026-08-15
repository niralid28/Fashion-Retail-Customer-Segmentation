# Customer Segmentation for a Fashion Retailer (K-Means Clustering)

## Business Problem
Fashion retailers often treat all customers the same, wasting marketing spend and missing churn risk. This project segments customers based on purchasing behavior so the business can tailor marketing, loyalty programs, and retention efforts to distinct customer groups instead of a one-size-fits-all approach.

## Dataset
- 3,400 transaction records across 166 unique customers
- Fields: Customer ID, Item Purchased, Purchase Amount, Purchase Date, Review Rating, Payment Method
- Data quality issues handled: missing values (~19% purchase amount, ~10% review rating), inconsistent date formats, and 43 outlier transactions caused by likely data-entry errors

## Methods
- **Data cleaning:** standardized mixed date formats, removed outlier transactions, imputed missing values using item-level medians
- **Feature engineering:** aggregated transaction-level data into customer-level RFM-style features (total spend, avg order value, purchase frequency, recency, avg review rating, % paid by credit card)
- **Scaling:** standardized features with `StandardScaler` for distance-based clustering
- **Model selection:** evaluated k=2–10 using the Elbow Method and Silhouette Score
- **Clustering:** trained K-Means (k=4) with scikit-learn

**Tools:** Python, pandas, scikit-learn, matplotlib, seaborn

## Key Visualizations
- Elbow plot and silhouette score comparison for choosing k
- Purchase amount and review rating distributions
- Customer segment scatter plot (total spend vs. purchase frequency)
- Recency-by-segment boxplot

*(see `customer_segmentation.ipynb` for all charts)*

## Results: Four Customer Segments
| Segment | Size | Profile |
|---|---|---|
| **Premium Loyalists** | 39 | Highest satisfaction, high spend, recent purchases |
| **High-Volume, Under-Served Shoppers** | 51 | Largest revenue driver, but lowest satisfaction — a hidden churn risk |
| **Active Value Shoppers** | 42 | Frequent, recent, lower ticket size — price-sensitive |
| **At-Risk / Lapsing Customers** | 34 | Longest time since last purchase, lowest frequency |

## Business Recommendations
- **Protect** Premium Loyalists with a VIP tier and early access to new collections
- **Investigate satisfaction issues** in the High-Volume segment before they churn — biggest revenue at biggest risk
- **Grow order value** among Active Value Shoppers with bundles and tiered discounts
- **Win back** At-Risk Customers with a targeted re-engagement campaign

## Limitations
- Small sample (166 customers) limits cluster stability
- Silhouette scores (0.17–0.21) indicate segments are meaningful but not sharply separated
- Outlier removal was based on a distributional assumption, not confirmed against the source system

## Files
- `customer_segmentation.ipynb` — full analysis notebook
- `fashion_data.csv` — raw dataset
