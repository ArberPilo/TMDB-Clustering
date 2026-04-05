Unsupervised Learning: K-Means vs DBSCAN Clustering

Description

This project explores unsupervised learning techniques using a real-world movie dataset. The goal is to apply clustering algorithms and compare their performance in grouping similar data points.
The dataset contains movie-related numerical features such as budget and revenue, which were used to identify patterns and group similar movies.

Methods Used:

K-Means Clustering
DBSCAN Clustering
Elbow Method (to find optimal number of clusters)
Silhouette Score (for cluster evaluation)

Results

The Elbow Method suggested an optimal number of clusters of K = 3
K-Means achieved a higher silhouette score, indicating better cluster separation
DBSCAN did not perform well due to parameter sensitivity and lack of scaling

Conclusion

K-Means proved to be more effective for this dataset, producing clear and interpretable clusters. DBSCAN may require additional tuning and preprocessing to perform better.
Future work could include feature scaling and parameter tuning to improve DBSCAN performance.

Technologies

Python
Pandas
Scikit-learn
Matplotlib

How to Run

Open the notebook (.ipynb)
Run all cells step by step
View clustering results and visualizations
