# 🏦 AllLife Bank — Customer Segmentation with Unsupervised Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Clustering-orange?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Type](https://img.shields.io/badge/Type-Unsupervised%20Learning-purple?style=flat-square)

---

## 📌 Project Overview

AllLife Bank wanted to grow its credit card business while reducing operational costs driven by high customer service load. The goal of this project was to **segment the bank's credit card customers** into meaningful groups based on their financial profile and interaction behavior — enabling the marketing and operations teams to take targeted, data-backed actions.

**Techniques used:** K-Means Clustering · Hierarchical Clustering · Principal Component Analysis (PCA)

---

## 🗂️ Dataset

| Property | Details |
|---|---|
| Rows | 660 customers |
| Features | 5 behavioral + financial variables |
| Missing Values | None |
| Duplicates | None |

**Key Features:**

| Feature | Description |
|---|---|
| `Avg_Credit_Limit` | Average credit limit across cards |
| `Total_Credit_Cards` | Number of credit cards held |
| `Total_visits_bank` | Physical branch visits |
| `Total_visits_online` | Digital/online visits |
| `Total_calls_made` | Calls to customer support |

---

## 🔍 Exploratory Data Analysis

- `Avg_Credit_Limit` is heavily **right-skewed** — ~70% of customers fall below ₹50,000, with a small premium tail above ₹1,50,000
- `Total_visits_bank` and `Total_visits_online` show **strong negative correlation (−0.55)** — customers clearly choose one channel
- `Total_calls_made` has **strong negative correlation with credit cards (−0.65)** — higher-card customers call less
- No multicollinearity — all features contribute unique signal

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Dropped identifier columns (`Sl_No`, `Customer Key`)
- Outliers in `Avg_Credit_Limit` **retained** — they represent the premium segment, not data errors
- **StandardScaler** applied — credit limit (thousands) vs. visit counts (single digits) would bias clustering without scaling

### 2. Principal Component Analysis (PCA)
- PCA applied to visualize cluster separation in 2D
- Confirmed that the 5 features carry distinct variance and are not redundant
- Used to validate cluster quality visually post-clustering

### 3. K-Means Clustering
- **Elbow Method**: Clear bend at `k = 3`
- **Silhouette Scores**: k=2 → 0.57 | k=3 → 0.51
- `k = 3` chosen for **business interpretability** — k=2 only splits high vs. low, which is not actionable

### 4. Hierarchical Clustering
- Tested Single, Complete, Average, and Ward linkage methods
- **Cophenetic Correlations**: Average (0.897) > Complete (0.860) > Ward (0.742) > Single (0.739)
- **Ward linkage selected** — produces compact, well-separated clusters and aligns with K-Means results
- Dendrogram clearly supports 3 clusters

---

## 📊 Cluster Profiles

### Cluster 1 — Premium Digital Customers
| Metric | Value |
|---|---|
| Avg Credit Limit | ~₹1,41,000 |
| Total Credit Cards | ~8.7 |
| Online Visits | ~10.9 |
| Bank Visits | ~0.6 |
| Calls Made | ~1.1 |

> High-value, fully self-sufficient, digital-first. Lowest cost to serve. Highest revenue risk if lost.

---

### Cluster 0 — Moderate Offline Customers
| Metric | Value |
|---|---|
| Avg Credit Limit | ~₹33,782 |
| Total Credit Cards | ~5.5 |
| Bank Visits | ~3.5 |
| Online Visits | ~0.98 |
| Calls Made | ~2.0 |

> Average-value customers, branch-dependent. Nearly 6× more bank visits than Cluster 1 — operationally expensive but potentially loyal.

---

### Cluster 2 — Low Value High-Support Customers
| Metric | Value |
|---|---|
| Avg Credit Limit | ~₹12,174 |
| Total Credit Cards | ~2.4 |
| Online Visits | ~3.6 |
| Calls Made | ~6.9 |

> Lowest revenue contribution, highest support load. 6× more calls than premium segment. Possible cause: confusion, UX friction, or low financial literacy.

---

## 🔄 K-Means vs Hierarchical Clustering

Both algorithms independently converged on the **same 3 customer segments** (only cluster labels differ):

| Segment | K-Means | Hierarchical |
|---|---|---|
| Premium Digital | Cluster 1 | Cluster 2 |
| Moderate Offline | Cluster 0 | Cluster 0 |
| Low Value High Support | Cluster 2 | Cluster 1 |

**This agreement across two fundamentally different algorithms confirms the segmentation is stable and reliable.**

- K-Means preferred for deployment (speed, scalability)
- Hierarchical preferred for validation and interpretation

---

## 💡 Business Recommendations

**Premium Customers (Cluster 1)**
Upsell premium cards, travel perks, and exclusive tier benefits. Avoid communication overload — expectations are high and service failures hit harder here.

**Moderate Offline Customers (Cluster 0)**
Drive digital adoption via app tutorials and cashback incentives for online usage. Avoid forcing the shift — physical relationships may underpin their loyalty.

**Low Value High-Support Customers (Cluster 2)**
Invest in self-service tools (chatbot, FAQ, simplified UI). Analyze call reasons before cutting support — this segment may be movable to a higher value tier if friction is resolved.

---

## 🗂️ Project Structure

```
alllife-bank-segmentation/
│
├── AllLife_Bank_Project.ipynb       # Full analysis notebook
├── AllLife_Bank_Segmentation_Report.pdf  # Business report
├── README.md
└── data/
    └── credit_card_data.csv         # Source dataset
```

---

## 🛠️ Tech Stack

- **Python** — pandas, numpy, matplotlib, seaborn
- **Scikit-learn** — KMeans, AgglomerativeClustering, PCA, StandardScaler
- **SciPy** — Dendrogram, Linkage, Cophenetic Correlation

---

## 👤 Author

**Vishal Shaw**
PGP in Data Science & Generative AI — McCombs School of Business, UT Austin
[Portfolio](https://shaw-vishal.github.io) · [GitHub](https://github.com/shaw-vishal)
