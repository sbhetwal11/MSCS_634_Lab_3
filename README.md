# Clustering Analysis using K-Means and K-Medoids (Wine Dataset)

**Author:** Sagar Bhetwal  
**Course:** MSCS-634-M20 – Advanced Big Data / Data Mining  
**Instructor:** Dr.Satish Penmasta  
**Institution:** University of the Cumberlands

---

## Overview

This lab explores unsupervised learning techniques using the Wine Dataset available in the `sklearn` Python library. The objective of this assignment is to implement and compare two clustering algorithms: **K-Means** and **K-Medoids**, and evaluate their effectiveness in identifying natural groupings within the dataset.

Clustering is an important data mining technique used to discover hidden patterns in data when class labels are not available. Although the Wine dataset contains known class labels, they are used only for evaluation purposes through external validation metrics.

---

## Dataset Description

The Wine dataset is a well-known benchmark dataset used in machine learning and pattern recognition research. It consists of chemical analysis results of wines derived from three different cultivars grown in the same region in Italy.

### Dataset Characteristics

- **Total samples:** 178  
- **Number of features:** 13  
- **Number of classes:** 3  
- **Feature type:** Continuous numerical variables  

### Example Features

- Alcohol  
- Malic acid  
- Ash  
- Magnesium  
- Total phenols  
- Flavanoids  
- Color intensity  
- Proline  

Although class labels exist, clustering algorithms operate without using them during training.

---

## Methodology

### 1. Data Preparation

The dataset was loaded using `sklearn.datasets.load_wine`. Initial exploration included:

- Examining dataset shape  
- Reviewing feature statistics  
- Observing class distribution  

Since clustering algorithms rely on distance calculations, feature scaling is essential. All features were standardized using **z-score normalization** through `StandardScaler`, ensuring each feature has:

- Mean ≈ 0  
- Standard deviation ≈ 1  

This prevents features with larger numerical ranges from dominating distance calculations.

---

### 2. K-Means Clustering

K-Means clustering partitions data into *k* clusters by minimizing the distance between data points and cluster centroids (means).

#### Steps Performed

- Set number of clusters to **k = 3**, matching the known number of wine classes.  
- Train the K-Means model on the standardized dataset.  
- Assign cluster labels to each sample.  
- Compute evaluation metrics:
  - Silhouette Score  
  - Adjusted Rand Index (ARI)  

K-Means is computationally efficient and performs well when clusters are compact and roughly spherical.

---

### 3. K-Medoids Clustering

K-Medoids is similar to K-Means but differs in how cluster centers are defined. Instead of using the mean of cluster points, K-Medoids selects an actual data point as the cluster center (medoid).

#### Steps Performed

- Implemented using `sklearn-extra`.  
- Number of clusters set to **k = 3**.  
- Model trained on standardized data.  
- Cluster labels obtained.  
- Same evaluation metrics computed:
  - Silhouette Score  
  - Adjusted Rand Index (ARI)  

K-Medoids is generally more robust to noise and outliers because medoids are real observations rather than averaged positions.

---

## Evaluation Metrics

### Silhouette Score

The Silhouette Score measures how well-separated clusters are. It considers both:

- **Cohesion** — how close points are within a cluster  
- **Separation** — how far clusters are from each other  

The score ranges from **-1 to 1**:

- Closer to 1 → well-defined clusters  
- Around 0 → overlapping clusters  
- Negative → incorrect clustering structure  

---

### Adjusted Rand Index (ARI)

The Adjusted Rand Index measures similarity between predicted clusters and true class labels while correcting for random chance.

- **1** → perfect agreement  
- **0** → random labeling  
- **Negative values** → poor agreement  

ARI is used only for evaluation and not during model training.

---

## Visualization

Because the dataset contains 13 features, **Principal Component Analysis (PCA)** was used to reduce the data to two dimensions for visualization purposes.

Side-by-side scatter plots were created showing:

- K-Means cluster assignments  
- K-Medoids cluster assignments  
- Cluster centroids and medoids marked for clarity  

The visualization helps illustrate cluster separation and relative positioning.

---

## Results and Discussion

Both algorithms successfully identified meaningful structure within the dataset. However, differences were observed:

- **K-Means** typically produced more compact and evenly shaped clusters due to centroid-based optimization.  
- **K-Medoids** showed slightly different cluster boundaries because centers were restricted to actual data samples.

In most cases, K-Means achieved slightly higher separation scores due to the natural structure of the Wine dataset, which favors spherical clusters. However, K-Medoids demonstrated improved robustness and interpretability in scenarios where outliers could influence centroid placement.

---

## When to Use Each Algorithm

### K-Means is preferable when:

- The dataset is large  
- Clusters are compact and spherical  
- Computational efficiency is important  
- Data contains limited noise  

### K-Medoids is preferable when:

- Data contains outliers or noise  
- Interpretability of cluster centers matters  
- Robustness is preferred over speed  

---

## Technologies Used

- Python  
- Jupyter Notebook  
- NumPy  
- Pandas  
- Scikit-learn  
- Scikit-learn-extra  
- Matplotlib  

---

## Conclusion

This lab demonstrated how clustering algorithms can reveal hidden structure in data and how evaluation metrics assist in determining clustering quality. The comparison between K-Means and K-Medoids highlights the importance of selecting clustering methods based on data characteristics rather than relying on a single algorithm.

The experiment reinforces the role of preprocessing, visualization, and metric-based evaluation in practical clustering analysis.

---

## References

- Pedregosa, F., Varoquaux, G., Gramfort, A., et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.  
- Scikit-learn Documentation. (2024). Wine Dataset. https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html  
- Kaufman, L., & Rousseeuw, P. J. (2009). *Finding Groups in Data: An Introduction to Cluster Analysis*. Wiley.  
- Tan, P.-N., Steinbach, M., & Kumar, V. (2019). *Introduction to Data Mining* (2nd ed.). Pearson.  
- Han, J., Kamber, M., & Pei, J. (2012). *Data Mining: Concepts and Techniques* (3rd ed.). Morgan Kaufmann.
