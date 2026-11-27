# 🛍️ Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that groups mall customers into distinct segments based on **Annual Income** and **Spending Score** using the **K-Means clustering** algorithm. The segments help businesses design targeted marketing strategies, improve retention, and increase revenue.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Installation & Usage](#-installation--usage)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🔍 Overview
Businesses often treat all customers the same, which wastes marketing effort. This project uses K-Means clustering to discover natural groupings in customer data so each group can be targeted with a tailored strategy.

## 🎯 Problem Statement
Given customer data, identify distinct customer groups without predefined labels, and interpret what makes each group unique so that marketing teams can act on them.

## 📊 Dataset
- **File:** `customers.csv` (included in this repository)
- **Source:** [Add dataset name / Kaggle link]
- **Records:** [number of rows]
- **Features used for clustering:**
  - `Annual Income (k$)`
  - `Spending Score (1-100)`

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- **Environment:** Jupyter Notebook / Google Colab

## ⚙️ Project Workflow
1. **Data Loading** – Import and inspect the dataset
2. **Data Cleaning & EDA** – Check missing values, distributions, and feature relationships
3. **Feature Selection** – Select Annual Income and Spending Score as clustering features
4. **Finding Optimal K** – Run K-Means for K = 1 to 10 and plot WCSS (Elbow Method)
5. **Model Training** – Fit K-Means with `init='k-means++'`, `n_clusters=5`, `random_state=42`
6. **Cluster Visualization** – Scatter plot of the 5 clusters with centroids
7. **Segment Profiling** – Interpret each customer segment

## 📈 Results
- **Algorithm:** K-Means (`k-means++` initialization, `random_state=42`)
- **Optimal number of clusters (K):** 5 (chosen using the Elbow Method)
- **Elbow value (WCSS at K=5):** [add value]
- **Silhouette Score:** [add value]

### Customer Segments

| Cluster | Income | Spending | Segment Profile | Suggested Strategy |
|---------|--------|----------|-----------------|--------------------|
| [ID] | High | High | Target customers | Loyalty programs, premium offers, early access |
| [ID] | High | Low | Careful spenders | Personalized campaigns to raise engagement |
| [ID] | Low | High | Impulsive spenders | Discounts, bundles, and promotions |
| [ID] | Low | Low | Sensible customers | Low-cost engagement, budget deals |
| [ID] | Medium | Medium | Standard customers | General offers and upselling |

> Verify each cluster's profile against the plot in the notebook before finalizing.

All plots (Elbow curve and cluster visualization) are available inside the notebook.

## 📁 Project Structure
```
customer-segmentation-kmeans/
│
├── customer_segmentation.ipynb   # Main notebook (analysis + model)
├── customers.csv                 # Dataset
├── requirements.txt              # Python dependencies
└── README.md
```

## 🚀 Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/shaikmofficial-ai/customer-segmentation-kmeans.git
   cd customer-segmentation-kmeans
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook customer_segmentation.ipynb
   ```

Make sure `customers.csv` stays in the same folder as the notebook so the data loads correctly.

## 🔮 Future Improvements
- Add more features such as Age and Gender
- Compare with DBSCAN, Hierarchical Clustering, and Gaussian Mixture
- Evaluate using Silhouette and Davies-Bouldin scores
- Deploy as a Streamlit web app to predict the segment of a new customer

## 👤 Author
**Shaik**
- GitHub: [@shaikmofficial-ai](https://github.com/shaikmofficial-ai)
- LinkedIn: https://www.linkedin.com/in/shaik-abdulla-449923380/

## ⭐ Support
If you found this project useful, please give it a star!
