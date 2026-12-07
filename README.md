# Mall Customer Segmentation using Unsupervised Learning

**Subject:** Unsupervised Learning | **Project:** Practical Report 1 (PR 1)
**Institute:** Red & White Skill Education
**Student:** YOUR NAME HERE | **Grid ID:** YOUR GRID ID

---

## About the Project

A shopping mall wants to understand its customers better so it can plan the right offers for each type of
customer. In this project I group 200 mall customers into segments using three clustering algorithms and
compare the results. There is no target column here, so this is an **unsupervised learning** project: the
algorithms find the groups on their own.

The clustering uses two features, **Annual Income** and **Spending Score**. I also tested all four features
as an extension (see Results).

## Dataset

- **Name:** Mall Customer Segmentation Data
- **Source:** [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **File:** `Mall_Customers.csv` (200 rows, 5 columns, no missing values, no duplicates)
- **License:** CC0 Public Domain

| Column | Description |
|---|---|
| CustomerID | Unique ID (dropped before modelling) |
| Gender | Male or Female (encoded as Male = 1, Female = 0) |
| Age | Age in years (18 to 70) |
| Annual Income (k$) | Yearly income in thousand dollars (15 to 137) |
| Spending Score (1-100) | Score given by the mall based on how much and how often the customer buys |

## Algorithms Used

**1. K-Means Clustering**
Picks k cluster centres and puts each customer in the group of the nearest centre. I chose k with the
Elbow method and the Silhouette score. Both gave **k = 5**.

**2. Agglomerative Hierarchical Clustering (Ward linkage)**
Starts with every customer as its own cluster and keeps merging the two closest clusters. Ward linkage merges
the pair that increases the spread inside clusters the least. I read the dendrogram and cut it at the longest
vertical gap, which gave **5 clusters**.

**3. DBSCAN**
Groups customers by density. A customer is in a cluster if enough neighbours are within a radius `eps`.
Points in low-density areas are labelled **noise**. I chose `eps = 0.4` and `min_samples = 5` using a
4-NN distance plot and a grid search. It found **4 clusters and 15 noise points**.

## Project Workflow

1. **Data loading and EDA:** inspect the data, rename columns, drop CustomerID, encode Gender, plot histograms,
   pairplot and correlation heatmap.
2. **Preprocessing:** scale Age, Annual_Income and Spending_Score with `StandardScaler`, then create `df_2f`
   (Annual_Income and Spending_Score).
3. **K-Means:** Elbow plot, Silhouette plot, final model, centroids and cluster profile table.
4. **Hierarchical:** Ward dendrogram, Agglomerative model and comparison with K-Means.
5. **DBSCAN:** k-distance plot, grid search of `eps` and `min_samples`, final model and noise points.
6. **Comparison:** three-panel figure, metrics table and business insights.
7. **Extension:** K-Means using all 4 features.

## Results

### Algorithm comparison

| Algorithm | Clusters | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---|---|---|---|
| K-Means | 5 | 0.5547 | 0.5722 | 248.6 |
| Hierarchical (Ward) | 5 | 0.5538 | 0.5779 | 244.4 |
| DBSCAN | 4 (+15 noise) | 0.4781 | 0.5912 | 146.9 |

For DBSCAN the scores are calculated without the noise points. A higher Silhouette and Calinski-Harabasz is
better, and a lower Davies-Bouldin is better. **K-Means scored best on all three.**

### Customer segments (K-Means)

| Segment | Customers | Avg age | Avg income (k$) | Avg spending score |
|---|---|---|---|---|
| High Income, High Spenders | 39 | 32.7 | 86.5 | 82.1 |
| High Income, Low Spenders | 35 | 41.1 | 88.2 | 17.1 |
| Low Income, High Spenders | 22 | 25.3 | 25.7 | 79.4 |
| Low Income, Low Spenders | 23 | 45.2 | 26.3 | 20.9 |
| Average Income, Average Spenders | 81 | 42.7 | 55.3 | 49.5 |

### Key findings

- Elbow and Silhouette both point to **k = 5**, and the dendrogram also suggests 5 clusters.
- K-Means and Hierarchical clustering agree on 196 of the 200 customers. The 4 that differ are on the border
  of the average group.
- DBSCAN found 4 clusters. The groups at lower income touch each other with no empty gap, so DBSCAN merged
  most of them. It did show clearly that the two high-income segments are well separated.
- The two high-income segments are the most stable across all three algorithms.
- Using all 4 features lowered the best Silhouette score from 0.55 to about 0.36, so Annual_Income and
  Spending_Score are the better pair for clustering.

### Recommendation

I recommend **K-Means** for this dataset. It has the best scores, is easy to explain and gives every
customer a segment. Hierarchical clustering is useful when a dendrogram is needed for a presentation,
and DBSCAN is useful for finding unusual customers.

## Screenshots

All images are in the [`screenshots`](screenshots) folder.

| Image | Caption |
|---|---|
| ![Histograms](screenshots/01_histograms.png) | Distribution of Age, Annual Income and Spending Score with KDE curves |
| ![Pairplot](screenshots/02_pairplot.png) | Pairplot of all features, used to spot natural groups |
| ![Heatmap](screenshots/03_correlation_heatmap.png) | Correlation heatmap of the features |
| ![Elbow](screenshots/04_elbow_plot.png) | Elbow method: the curve bends at k = 5 |
| ![Silhouette](screenshots/05_silhouette_plot.png) | Silhouette score is highest at k = 5 (0.5547) |
| ![K-Means](screenshots/06_kmeans_clusters.png) | K-Means clusters with centroids shown as black X |
| ![Dendrogram](screenshots/07_dendrogram.png) | Ward dendrogram with the cut line giving 5 clusters |
| ![Hierarchical](screenshots/08_kmeans_vs_hierarchical.png) | K-Means and Hierarchical results side by side |
| ![k-distance](screenshots/09_k_distance_plot.png) | 4-NN distance plot used to estimate DBSCAN eps |
| ![DBSCAN](screenshots/10_dbscan_clusters.png) | DBSCAN clusters, noise points shown as black x |
| ![Comparison](screenshots/11_three_panel_comparison.png) | Comparison of all three algorithms |
| ![Metrics](screenshots/12_metrics_table.png) | Metrics table for the three algorithms |

## Video Explanation

Watch my project explanation here: **[PASTE YOUR VIDEO LINK HERE](PASTE_YOUR_VIDEO_LINK_HERE)**

## Repository Structure

```
├── UL_PR1.ipynb          # main notebook with all tasks
├── UL_PR1.html           # HTML export of the notebook
├── Mall_Customers.csv    # dataset
├── requirements.txt      # libraries needed
├── screenshots/          # plots used in this README
└── README.md
```

## Tools and Libraries Used

- Python 3
- Jupyter Notebook (Anaconda)
- pandas and numpy: data handling
- matplotlib and seaborn: visualisation
- scikit-learn: StandardScaler, LabelEncoder, KMeans, AgglomerativeClustering, DBSCAN, NearestNeighbors and metrics
- scipy: linkage and dendrogram

## How to Run

1. Clone this repository:
   ```
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   cd YOUR-REPO-NAME
   ```
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Open `UL_PR1.ipynb` in Jupyter Notebook and choose **Kernel > Restart & Run All**.
   Keep `Mall_Customers.csv` in the same folder as the notebook.

## Author

**YOUR NAME HERE**
BCA | Red & White Skill Education
