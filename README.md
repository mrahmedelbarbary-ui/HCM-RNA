# End-to-End Bulk RNA-seq Transcriptomic Pipeline: Hypertrophic Cardiomyopathy (HCM)

This repository contains the complete, reproducible transcriptomic pipeline for identifying differentially expressed genes (DEGs) and enriched pathways in Left Ventricle (LV) myocardium tissue of **Hypertrophic Cardiomyopathy (HCM / HOCM)** patients compared to non-failing healthy controls.

---

## 📊 Study Metadata & Dataset
* **NCBI GEO accession:** [`GSE141910`](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE141910) (MAGNet Consortium Left Ventricle study)
* **Platform:** Illumina HiSeq 2500 (Homo sapiens)
* **Sample Size Compiled:** $n = 194$ samples (28 HCM, 166 Control)
* **Covariates Adjusted:** Biological Sex

---

## 🛠️ Pipeline Architecture

The entire analytical workflow was automated end-to-end within Google Colab using a state-of-the-art Python bioinformatics suite:

1. **Data Acquisition & Synthesis (GEOparse):** Programmatically queries NCBI GEO, fetches series metadata, detects supplementary raw archives, extracts individual count files, and compiles them into a unified gene expression count matrix.
2. **Preprocessing & Quality Control:** Aligns clinical samples with transcriptomic count matrix variables. Performs sample-level library-size diagnostic plotting and removes low-expression genes (filtering criteria: $\ge 10$ raw counts in $\ge 20\%$ of samples).
3. **Differential Expression Analysis (PyDESeq2):** Implements Negative Binomial Generalized Linear Models (GLM) with biological sex controlled as a confounding clinical covariate. Estimates dispersion parameters, fits Wald test statistics, and applies Benjamini-Hochberg (BH) False Discovery Rate (FDR) corrections alongside log2 fold change (LFC) shrinkage.
4. **Dimensionality Reduction (PCA):** Performs Principal Component Analysis (PCA) on top 500 highly variable, variance-stabilized genes to assess global experimental variance structure.
5. **Supervised & Unsupervised Visualization:** Generates publication-ready figures including **PCA plots**, **Volcano plots** with annotated top-tier DEGs, and a hierarchical **Clustered Heatmap** of the top 40 DEGs (using row Z-score normalization).
6. **Functional Annotation & Pathway Profiling (GSEApy):** Ranks the entire transcriptome based on PyDESeq2 Wald statistics, then runs Preranked Gene Set Enrichment Analysis (GSEA) against the **MSigDB Hallmark Gene Sets** to discover dysregulated physiological processes.

---

## 📂 Repository Contents

```bash
results/
├── figures/
│   ├── 01_library_size_qc.png         # Preprocessing library size diagnostic plot
│   ├── 02_pca_hcm_vs_control.png      # PCA projection of top 500 variable genes
│   ├── 03_volcano_hcm_vs_control.png   # Differential expression volcano plot with annotations
│   ├── 04_heatmap_top40_degs.png      # Hierarchically clustered heatmap of top 40 DEGs
│   └── 05_gsea_hallmark_barplot.png   # Statistically significant Hallmark pathways bar plot
└── tables/
    ├── deseq2_hcm_vs_control.csv      # Complete differential expression statistical results
    └── gsea_hallmark_hcm.csv          # Preranked GSEA hallmark pathway enrichment scores
```

---

## 🏆 Key Biological Highlights
* **Top Dysregulated Pathways:** Significant enrichment (FDR $< 0.05$) was found for crucial biological pathways such as the **Epithelial-Mesenchymal Transition (EMT)** (associated with cardiac fibrosis), **Myogenesis**, and **Interferon Alpha/Gamma Responses** (underlining the inflammatory component in myocardial remodeling).
* **Highly Significant DEGs:** Identification of crucial marker genes like **ALOX15B**, **IL33R**, and **SFRP4** showing substantial differential expression patterns within diseased tissue.

---

## 🚀 How to Run locally / in Colab
All computational requirements are prepackaged. You can run the entire pipeline top-to-bottom without local installations:
1. Open the notebook in Google Colab.
2. Click **Runtime -> Run all**.
3. Enter your GitHub Personal Access Token (PAT) when prompted at the final step to push updated figures directly back to this repository.
