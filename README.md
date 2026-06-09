# MSCS_634_Lab_3
# MSCS 634 Lab 3: Clustering Analysis Using K-Means and K-Medoids Algorithms

## Student Information

**Name:** Sireesha Pudi
**Course:** Advanced Big Data and Data Mining (MSCS-634)
**Assignment:** Lab 3

---

## Purpose of the Lab

The objective of this lab was to explore unsupervised learning techniques using clustering algorithms. Specifically, the lab focused on applying K-Means and K-Medoids clustering methods to the Wine dataset available in the scikit-learn library.

The goal was to evaluate how effectively both algorithms could identify natural groupings within the data and to compare their performance using clustering evaluation metrics.

---

## Dataset Description

The Wine dataset contains chemical analysis measurements collected from three different categories of wine. Each record represents a wine sample and includes multiple numerical attributes such as alcohol content, malic acid, flavanoids, color intensity, and other chemical properties.

The dataset contains 178 observations and 13 numerical features. The target labels were used only for evaluation purposes through the Adjusted Rand Index (ARI) and were not provided to the clustering algorithms during model training.

---

## Data Exploration and Preparation

Before implementing the clustering algorithms, the dataset was explored using several techniques:

* Dataset preview using head()
* Dataset dimensions
* Feature name review
* Descriptive statistical analysis
* Class distribution visualization

Since the dataset contains features with different numerical scales, Z-score normalization was applied using StandardScaler. Standardization ensured that all features contributed equally during clustering and prevented variables with larger values from dominating the distance calculations.

---

## K-Means Clustering

The K-Means algorithm was implemented using three clusters because the Wine dataset contains three actual wine categories.

The algorithm assigned each observation to the nearest cluster centroid and iteratively updated centroid positions until convergence.

Performance was evaluated using:

* Silhouette Score
* Adjusted Rand Index (ARI)

The Silhouette Score measured how well-separated the clusters were, while ARI measured the agreement between cluster assignments and the actual wine categories.

---

## K-Medoids Clustering

The K-Medoids algorithm was also implemented using three clusters.

Unlike K-Means, K-Medoids selects actual observations as cluster centers rather than calculating centroids through averaging. This makes K-Medoids more robust when datasets contain noise or extreme observations.

The same evaluation metrics were calculated:

* Silhouette Score
* Adjusted Rand Index (ARI)

This allowed direct comparison between the two clustering approaches.

---

## Visual Analysis

Cluster visualizations were created for both algorithms using the first two standardized features.

The plots displayed:

* Cluster assignments
* Cluster centers (centroids for K-Means)
* Cluster medoids (for K-Medoids)

These visualizations provided insight into cluster separation and the relative positioning of the identified groups.

---

## Key Findings

The clustering evaluation showed that K-Means outperformed K-Medoids on the Wine dataset.

Results obtained:

- K-Means Silhouette Score: 0.2849
- K-Means ARI: 0.8975
- K-Medoids Silhouette Score: 0.2660
- K-Medoids ARI: 0.7263

The higher Silhouette Score achieved by K-Means indicates better cluster separation and cohesion. The significantly higher ARI score demonstrates that K-Means generated clusters that more closely matched the actual wine categories.

These findings suggest that K-Means was more effective for this dataset, likely because the Wine data contains well-defined cluster structures that are suitable for centroid-based clustering methods.

---

## Challenges and Decisions

One challenge encountered during the lab was selecting an appropriate clustering evaluation strategy because clustering is an unsupervised learning task. To address this issue, both Silhouette Score and Adjusted Rand Index were used to provide complementary evaluation perspectives.

Another important decision was applying Z-score normalization before clustering. Because the Wine dataset contains features with very different scales, standardization was necessary to ensure fair distance calculations.

The choice of three clusters was based on the known structure of the Wine dataset, which contains three wine categories.

---

## Conclusion

This lab demonstrated the application of two important clustering algorithms: K-Means and K-Medoids. After standardizing the Wine dataset and evaluating both models using Silhouette Score and Adjusted Rand Index, K-Means achieved superior performance.

The results showed that K-Means generated more distinct clusters and produced cluster assignments that closely matched the actual wine categories. K-Medoids also produced meaningful clusters but achieved lower evaluation scores.

The experiment reinforced the importance of data preprocessing, clustering evaluation metrics, and algorithm comparison when performing unsupervised learning tasks. It also highlighted how different clustering approaches can produce different results even when applied to the same dataset.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Scikit-Learn-Extra
* Jupyter Notebook
* Visual Studio Code
