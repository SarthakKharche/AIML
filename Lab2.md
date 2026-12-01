##To apply K-Means clustering and PCA to discover and visualize patterns in unlabelled data

import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA

iris = load_iris()
X = iris.data
X_scaled = StandardScaler().fit_transform(X)

kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)
clusters = kmeans.fit_predict(X_scaled)
print(clusters)

pca = PCA(n_components=2)
X_pca = pca.fit_transform(X_scaled)
print("Explained Variance:", pca.explained_variance_ratio_)

plt.scatter(X_pca[:,0], X_pca[:,1], c=clusters)
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.title("K-Means Clustering using PCA")
plt.grid(True)
plt.show()
