# 🧬 Single-Cell RNA-seq Analysis of Brain Dataset  
*A step-by-step workflow demonstrating QC, normalization, dimensionality reduction, clustering, and differential expression using Python.*

This repository contains a complete single-cell RNA-seq (scRNA-seq) analysis walkthrough developed as part of my learning in single-cell analysis. Using publicly available **brain counts** and **metadata**, I reproduced a full analysis pipeline using **Scanpy**, including preprocessing, normalization, t-SNE/UMAP visualization, clustering, and differential expression.

All notebooks include **saved outputs**, so they can be viewed directly on GitHub without execution.



## 📂 Repository Structure
```bash
├── 1_preprocessing.ipynb
├── 2_normalizations.ipynb
├── 3.1_tSNE.ipynb
├── 3.2_UMAP.ipynb
├── 4.1_clustering.ipynb
├── 4.2_louvain_clusters.ipynb
├── 5_differential_expression.ipynb
├── brain_counts.csv
├── brain_metadata.csv
└── README.md
```


## 🔍 Analysis Overview

### **1. Preprocessing & Quality Control**  
**[1_preprocessing.ipynb](1_preprocessing.ipynb)**  
- Loaded raw count matrix and metadata  
- Created an `AnnData` object  
- Calculated QC metrics (n_genes, n_counts, mt% genes)  
- Filtered low-quality cells and genes  
- Visualized QC distributions  

### **2. Normalization & Highly Variable Genes**  
**[2_normalizations.ipynb](2_normalizations.ipynb)**  
- Total-count normalization  
- Log-transformation  
- Identification of highly variable genes  
- Scaling for dimensionality reduction  

### **3. Dimensionality Reduction**

#### [3.1_tSNE.ipynb](3.1_tSNE.ipynb)
- PCA computation  
- t-SNE embedding  
- Visualization of cell groups  

#### [3.2_UMAP.ipynb](3.2_UMAP.ipynb)
- kNN graph construction  
- UMAP embedding  
- Visualization of cell populations  

### **4. Clustering approaches**

#### 4.1 Graph-based clustering  
**[4.1_clustering.ipynb](4.1_clustering.ipynb)**  
- Clustering methods 
- Neighborhood graph  
- Evaluation of cluster structure  

#### 4.2 Louvain clustering  
**[4.2_louvain_clusters.ipynb](4.2_louvain_clusters.ipynb)**  
- Louvain clustering at different resolutions  
- UMAP visualization of clusters  
- Effect of resolution on granularity  

### **5. Differential Expression & Marker Genes**  
**[5_differential_expression.ipynb](5_differential_expression.ipynb)**  
- Marker gene identification for each cluster  
- Differential expression analysis  
- Export of results for downstream interpretation  

---

## 📘 What I Learned

Through this analysis workflow, I gained hands-on experience with:

- Single-cell preprocessing: QC metrics, filtering, mitochondrial %  
- Normalization strategies & HVG selection  
- Dimensionality reduction: PCA, t-SNE, UMAP  
- Graph-based clustering & Louvain algorithm  
- Differential expression analysis and marker gene discovery  
- Visualization of scRNA-seq data using Scanpy & matplotlib  
- Interpreting cluster structure and biological signal in single-cell data  

This project demonstrates the foundational skills required for scRNA-seq analysis and prepares me for more advanced workflows such as cell type annotation, trajectory inference, and integration of multiple datasets.

---

## 📦 Data

- **brain_counts.csv** – gene expression matrix  
- **brain_metadata.csv** – cell-level metadata  

These files are loaded directly in the preprocessing notebook.

---

## 🛠 Tools & Environment

## Packages used 

```yaml
  - python 3.12
  - jupyter
  - matplotlib > 3.0
  - numpy > 1.17
  - pandas > 0.25
  - scanpy 1.11.4
  - scikit-image > 0.16
  - scikit-learn > 0.21
  - scipy > 1.3
```
---

Feel free to explore each notebook to see the full workflow and its results.