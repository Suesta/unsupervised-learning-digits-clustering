# Unsupervised Learning for Handwritten Digits

This repository contains a Python project focused on **unsupervised learning** techniques applied to the **Digits dataset** from scikit-learn. The work explores how clustering and dimensionality reduction can be used to analyze handwritten digit images, identify latent structure, inspect representative patterns, and detect anomalous samples.

The project was developed in a Jupyter Notebook format and covers core unsupervised learning tasks such as:

- **K-Means clustering**
- **DBSCAN**
- **Hierarchical clustering**
- **PCA**
- **t-SNE**
- **UMAP**
- **Cluster evaluation with Adjusted Rand Index (ARI)**
- **Confusion matrix analysis based on cluster-mode label assignment**
- **Centroid interpretation**
- **Image interpolation in latent space**
- **Outlier detection with Isolation Forest**

---

## Project Overview

The repository is structured around a practical notebook that studies two main settings:

### 1. Classical clustering on synthetic datasets
The first part uses artificially generated datasets to illustrate how different clustering methods behave under different geometries.

It includes:
- K-Means clustering on blob-shaped data
- Elbow method for selecting the number of clusters
- Failure of K-Means on non-convex structures such as concentric circles
- Recovery of circular structures with density-based methods such as DBSCAN
- Hierarchical clustering with different linkage criteria
- Feature engineering through transformation to radius-angle space

### 2. Unsupervised learning on handwritten digits
The second part applies dimensionality reduction and clustering to the handwritten digits dataset.

It includes:
- PCA projection of Iris and Digits datasets
- Comparison of PCA, t-SNE, and UMAP for 2D visualization
- Reconstruction analysis under PCA
- Qualitative analysis of t-SNE and UMAP representations
- K-Means clustering in original and reduced spaces
- ARI-based comparison of clustering quality
- Confusion matrix built from cluster-majority label assignment
- Visualization of K-Means centroids as canonical digit patterns
- Interpolation between centroids
- Anomaly detection with Isolation Forest

---

## Repository Structure

```text
.
├── M2.891_20252_PEC2_Victor_Suesta_Arribas.ipynb
├── env_m2_891_20252_pec2.yml
└── README.md
````

### Files

* **M2.891_20252_PEC2_Victor_Suesta_Arribas.ipynb**
  Main notebook containing the full implementation, visualizations, and analysis.

* **env_m2_891_20252_pec2.yml**
  Conda environment file with the required dependencies to reproduce the project.

* **README.md**
  Project documentation.

---

## Main Techniques Used

### Clustering

* **K-Means** for partition-based clustering
* **DBSCAN** for density-based clustering
* **Hierarchical clustering** with different linkage strategies

### Dimensionality Reduction

* **PCA** for linear projection and reconstruction analysis
* **t-SNE** for nonlinear visualization focused on local structure
* **UMAP** for nonlinear projection and neighborhood preservation

### Evaluation and Interpretation

* **Adjusted Rand Index (ARI)** to compare clustering quality against known labels
* **Confusion matrix** to study which digits tend to be grouped together
* **Centroid visualization** to inspect representative cluster patterns
* **Isolation Forest** to detect unusual or atypical handwritten digits

---

## Dataset

This project uses the **Digits dataset** available in `scikit-learn`.

Key properties:

* **1797 samples**
* **64 features per sample**
* Each sample represents an **8×8 grayscale image**
* Labels range from **0 to 9**

Although the workflow is unsupervised in its core modeling steps, the original labels are used afterward for evaluation and interpretation purposes.

---

## Environment and Reproducibility

The project was developed using a Conda environment defined in:

```bash
env_m2_891_20252_pec2.yml
```

To create the environment:

```bash
conda env create -f env_m2_891_20252_pec2.yml
conda activate env_m2_891_20252_pec2
```

Then launch Jupyter Notebook and open the project notebook.

---

## How to Run

1. Clone this repository
2. Create the Conda environment from the `.yml` file
3. Open the notebook
4. Run all cells sequentially from the beginning

---

## Key Takeaways

From a Data Science perspective, this project highlights several important ideas:

* The choice of clustering algorithm must match the geometry of the data
* Feature engineering can transform an apparently difficult clustering problem into a simpler one
* Dimensionality reduction can greatly improve visualization, but may affect downstream clustering differently depending on the method
* Nonlinear methods such as **t-SNE** and **UMAP** can reveal structure that PCA does not separate as clearly
* Cluster interpretation is not limited to metrics: centroids, confusion matrices, and anomaly inspection provide valuable qualitative insight

---

## Skills Demonstrated

This project demonstrates practical experience with:

* Python for data analysis
* Jupyter Notebook workflows
* Unsupervised learning with scikit-learn
* Dimensionality reduction techniques
* Cluster evaluation and interpretation
* Data visualization with matplotlib and seaborn
* Reproducible environment setup with Conda

---

## Notes

This repository is intended as an academic and portfolio-oriented Data Science project showcasing practical applications of **unsupervised learning** on structured image data.

---
