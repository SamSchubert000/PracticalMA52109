# Explanation for Task 2

## Lines changed in `demo/cluster_plot.py`

Line numbers refer to the original script. In each case I commented out the original
line and put the corrected line directly underneath.

| Original line | Original code | Changed to |
|---|---|---|
| 46 | `Z = pca.fit_transform(X)` | `Z = pca.fit_transform(X_std)` |
| 49 | `indices = np.argsort(pca.explained_variance_ratio_)` | `indices = np.argsort(pca.explained_variance_ratio_)[::-1]` |
| 53 | `labels, centroids = kmeans(X_std, k=3, random_state=42)` | `labels, centroids = kmeans(Z_reduced, k=3, random_state=42)` |
| 57 | `plt.scatter(..., c=range(len(labels)), ...)` | `plt.scatter(..., c=labels, ...)` |

## What was wrong and how I fixed it

The header of the script says it should standardise the four features, run PCA on the
standardised data, keep the two main principal components, cluster those using k-means with 3 clusters, and plot the result showing each cluster in a different colour. It ran without crashing, but the output was not as described.

1. **PCA was run on the raw data (line 46).** `X_std` was calculated but never used, so
   PCA ran on the unscaled features. PCA combines the four features into new ones, chosen so the first captures as much of the spread in the data as possible. A feature on a bigger scale naturally has a bigger spread, so PCA would focus on it and the other features would count less than they should. Running PCA on the standardised data puts every feature on the same scale, so each one counts equally. I fixed this by changing pca.fit_transform(X) to pca.fit_transform(X_std), so PCA now uses the standardised data that was already calculated a few lines earlier.

2. **The wrong two components were kept (line 49).** `np.argsort` sorts from smallest to
   largest, so `indices[:2]` picked the two components with the *least* variance. For
   this data those explain only about 0.1% and 0.2% of the variance, so the plot was
   mostly noise. Adding `[::-1]` reverses the order, so the two strongest components
   (about 51% and 49%) are kept.

3. **k-means clustered the wrong data (line 53).** It was originally run on the four standardised
   features instead of the two reduced components. This meant the labels didn't come from
   the data being plotted, and the centroids had four coordinates (X1 to X4), so plotting
   their first two values on the PC1/PC2 axes put the red crosses in the wrong places. I
   changed it to cluster `Z_reduced` so that the clustering and the plot use the same two components.

4. **Points were coloured by row number (line 57).** `c=range(len(labels))` gave every
   point its row number, so that each point got its own shade and the plot
   looked like a rainbow instead of showing each separate cluster by colour. I fixed this by using `c=labels` as this gives one colour per cluster.

## What the corrected demo does

Run from the project root with:

```bash
python demo/cluster_plot.py data/demo_data.csv
```

It reads the four features X1 to X4, standardises them, and uses PCA to reduce them to
the two principal components that carry almost all the variance which in this case is about 99.7%. It then
runs the package's own k-means clustering with k = 3 on those two components and shows a scatter
plot of PC1 against PC2. Each point is coloured by its cluster and the three centroids are
marked with red crosses. The plot shows three clearly separated groups, with each
centroid in the middle of its group.
