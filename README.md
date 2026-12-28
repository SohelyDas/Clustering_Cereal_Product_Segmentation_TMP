# Cereal Product Segmentation for Nutritional Strategy

## Project Overview

An unsupervised machine learning project that segments
cereal products according to nutritional composition
using K-Means, Hierarchical Clustering and DBSCAN.

This project is part of The Manhattan Project
Data Science Masterclass.

## Problem Statement

Identify meaningful nutritional product segments
for exploratory portfolio analysis, competitive
benchmarking and product differentiation.

## Dataset

- Original dataset: cereal.csv
- Total cereal products: 74
- Nutritional features: 5
- Missing values imputed: 1

Features:

- Calories
- Protein
- Fat
- Sugars
- Vitamin and Minerals

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

## Algorithms Implemented

### K-Means Clustering

- Elbow method
- Silhouette analysis
- Cluster-count optimization
- Centroid-based product segmentation

Selected cluster count: 6

### Hierarchical Clustering

- Agglomerative clustering
- Dendrogram visualization
- Linkage method comparison
- Cluster-count optimization

Selected cluster count: 2

Selected linkage: average

### DBSCAN

- K-distance analysis
- Epsilon optimization
- Min-samples comparison
- Density-based segmentation
- Noise detection

Selected epsilon: 2.0512

Selected min_samples: 3

## Dimensionality Reduction

- Original dimensions: 5
- PCA visualization dimensions: 2
- Explained variance: 62.66%

## Comparative Model Performance

| Algorithm    |   Number of Clusters |   Noise Points |   Coverage (%) |   Silhouette Score |   Davies-Bouldin Index |   Calinski-Harabasz Score |
|:-------------|---------------------:|---------------:|---------------:|-------------------:|-----------------------:|--------------------------:|
| K-Means      |                    6 |              0 |       100      |             0.3422 |                 0.9649 |                   31.9114 |
| Hierarchical |                    2 |              0 |       100      |             0.3969 |                 0.4373 |                    4.2668 |
| DBSCAN       |                    2 |              2 |        97.2973 |             0.4015 |                 0.9101 |                   17.6052 |

DBSCAN internal metrics exclude noise points.
Coverage must be considered alongside cluster scores.

## Cluster Analysis

- Nutritional cluster profiling
- Representative product identification
- Manufacturer distribution analysis
- Cluster size analysis
- Noise product analysis

## Business Recommendations

- Benchmark similar cereal products.
- Analyze product portfolio diversity.
- Investigate distinctive nutritional profiles.
- Explore potential product development opportunities.
- Validate market opportunities using additional
  consumer and commercial data.

## Repository Structure

- Original cereal dataset
- Cereal_KMeans_Clustering.ipynb
- Cereal_Hierarchical_Clustering.ipynb
- Cereal_DBSCAN_Clustering.ipynb
- README.md

## How to Run

1. Download or clone the repository.
2. Open the desired notebook in Google Colab.
3. Upload the original dataset.
4. Run all notebook cells sequentially.
5. Review model evaluation and cluster profiles.

## Limitations

Nutritional similarity does not establish medical
suitability, consumer demand or commercial success.

Clustering is an exploratory process without
ground-truth segment labels.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology

## Academic Project

The Manhattan Project - Data Science Masterclass
