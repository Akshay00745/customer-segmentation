# 🧑‍🤝‍🧑 Customer Segmentation using Clustering (Day 11)

## 📌 Project Overview
This project focuses on segmenting customers based on their purchasing behavior using unsupervised machine learning (K-Means clustering).  
The goal is to help an e-commerce business understand customer groups for targeted marketing and better decision-making.

Dataset includes transactional data with the following columns:
InvoiceNo, StockCode, Description, Quantity, UnitPrice, CustomerID, Country, day, month, Year, Hour.

---

## 🎯 Objectives
- Perform exploratory data analysis (EDA)
- Build RFM (Recency, Frequency, Monetary) features
- Apply K-Means clustering for customer segmentation
- Visualize customer segments
- Extract actionable business insights

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (KMeans, StandardScaler)

---

## 📊 Exploratory Data Analysis

### 1. Top Products by Quantity Sold
Identified the most frequently purchased products such as:
- World War 2 Gliders Asstd Designs  
- Jumbo Bag Red Retrospot  
- Assorted Colour Bird Ornament  

These products drive large portions of sales volume.

### 2. Monthly Sales Trend
Sales peak around mid-year (May–July), showing strong seasonal demand patterns.

### 3. Sales by Hour
Highest sales occur between **10 AM and 3 PM**, indicating optimal business hours for promotions.

### 4. Top Countries by Sales
The **United Kingdom** dominates total sales by a large margin, followed by Netherlands, Germany, and France.

---

## 🧮 Feature Engineering (RFM Analysis)

For each customer:
- **Recency:** Days since last purchase  
- **Frequency:** Number of transactions  
- **Monetary:** Total amount spent  

These features were standardized before clustering.

---

## 🔍 Clustering (K-Means)

### Elbow Method
The optimal number of clusters selected was **4**.

### Cluster Summary

| Cluster | Recency | Frequency | Monetary | Interpretation |
|--------|---------|-----------|----------|----------------|
| 0 | 333.49 | 23.83 | 363.54 | Inactive / Low-value customers |
| 1 | 84.72 | 58.61 | 1059.16 | Regular customers |
| 2 | 14.80 | 2024.80 | 18554.88 | Loyal high-frequency customers |
| 3 | 49.60 | 451.20 | 48568.60 | Premium high-value customers |

---

## 📈 Visualizations
- Elbow Method for optimal clusters
- Scatter plot of Recency vs Monetary with clusters
- Top products by quantity sold
- Monthly sales trend
- Sales by hour of day
- Country-wise sales distribution

---

## 🧠 Key Business Insights
- A small group of customers (Cluster 3) contributes the highest revenue.
- Cluster 2 represents loyal customers with very high purchase frequency.
- Cluster 0 customers show long inactivity and low spending → potential churn risk.
- Sales are highest during working hours and mid-year months.
- UK is the dominant market and should be prioritized for marketing campaigns.

---

## 🚀 Future Improvements
- Try DBSCAN or Hierarchical Clustering
- Add customer lifetime value (CLV)
- Build a recommendation system
- Deploy as a dashboard (Streamlit / Power BI)

---

## ✅ Conclusion
This project demonstrates how raw transaction data can be transformed into meaningful customer segments using clustering techniques, enabling businesses to design targeted marketing strategies and improve customer retention.
