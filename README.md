# RCG-NMF: Region Contrastive Graph Regularized Non‑negative Matrix Factorization for Multi‑slice Spatial Domain Identification

[![R](https://img.shields.io/badge/R-4.1%2B-blue)](https://www.r-project.org/)


**RCG-NMF** is an R implementation of a novel multi‑slice spatial domain identification method for spatial transcriptomics data. It integrates:

- **Single‑cell RNA‑seq reference** to guide factor learning,
- **Multi‑order spatial smooth adjacency graphs** to capture local and long‑range tissue structure,
- **Cross‑slice contrastive learning** based on region centroids to align biological domains across sections.

The method has been validated on the human DLPFC dataset (4 slices: 151507‑151510) and can be easily extended to other datasets (e.g., SCC, MOB) with minor modifications.

---

## 📊 Method Overview

The following diagram illustrates the overall workflow of RCG‑NMF, from data input to domain identification:

![RCG‑NMF Overview](RCG-NMF_overview.png)

---

## 🔧 Requirements

### Software & R version
- **R** ≥ 4.1.0 (tested with 4.3.1 on Windows 11 / Linux)
- RStudio recommended but not required

### Required R packages
Install all dependencies before running the script:

```r
install.packages(c("Seurat", "dplyr", "RANN", "Matrix", "proxy", "mclust"))
install.packages("rliger")   # For HVG selection
## 🔧 Requirements

### Software & R version
- **R** ≥ 4.1.0  
- The script was developed on **Windows 10/11**, but should work on Linux/macOS with appropriate path adjustments.

### Required R packages
Install all dependencies before running the script:

```r
install.packages(c("Seurat", "dplyr", "RANN", "Matrix", "proxy", "mclust"))
install.packages("rliger")  # For HVG selection
```

If you encounter issues with `proxy` or `rliger`, try installing from GitHub:
```r
if (!require("remotes")) install.packages("remotes")
remotes::install_github("welch-lab/liger")
```

---

## 📥 Data availability

### 1. Single‑cell reference data
- File: `scRef_input_mainExample.RDS`  
- This RDS file must contain a list with three components:
  - `sc_count` : gene expression matrix (genes × cells)
  - `sc_meta`  : data frame with cell‑type annotations
  - `ct.varname` : column name in `sc_meta` that stores cell type labels
  - `sample.varname` : column name for sample identifier (optional)

> **Note**: You can generate this file from the public DLPFC scRNA‑seq reference.  
> Download from [Synapse (syn18485175)](https://www.synapse.org/#!Synapse:syn18485175).

### 2. Spatial transcriptomics data (10x Visium)
The script expects the following folder structure for each sample (e.g. `151507`):

```
<base_dir>/<sample_id>/
├── filtered_feature_bc_matrix.h5
├── metadata.csv          # Must contain a column "ground_truth"
└── spatial/
    └── tissue_positions_list.csv
```

- **metadata.csv** – at least one column named `ground_truth` with integer labels (1‑7 for DLPFC layers, NA for unlabelled spots).  
- **tissue_positions_list.csv** – standard 10x Visium output (columns: barcode, in_tissue, array_row, array_col, x, y).

**Download DLPFC data** from [spatialLIBD](http://spatial.lib.org/spatialLIBD/).  
Select samples `151507`, `151508`, `151509`, `151510`.

---

## 🚀 How to run the code

### 1. Set the correct paths
Edit the **second step** of the script:

```r
base_dir <- "/your/absolute/path/to/DLPFC"   # Change this!
```

The script currently uses Windows paths (`E:/PyWorkSpace/pycharm/DLPFC`).  
**Always use forward slashes or double backslashes** in R.

### 2. Load the single‑cell reference
Place `scRef_input_mainExample.RDS` in the working directory.

### 3. Run the script
Open `RCG-NMF.R` in RStudio or an R console, then execute it line by line or source it:

```r
source("RCG-NMF.R")
```

### 4. Expected output
The script will:
- Load and preprocess the 4 DLPFC slices.
- Build multi‑order spatial adjacency matrices (`A_final_list`).
- Run RCG‑NMF with a grid search over `lambda1` (currently set to a single value 5280; you can uncomment the loop to test multiple values).
- Compute **ARI**, **NMI**, and **Purity** for each slice using k‑means on the learned `P` matrix.
- Print the ARI for each slice and the average.

**Last updated**: June 2026  
**R version used**: 4.3.1  
**Platform**: Windows 11 / RStudio 