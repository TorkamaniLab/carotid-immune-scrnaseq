# Region-Resolved Single-Cell Profiling Defines a Buffered Immune Interface in Human Carotid Plaques

**Jennifer Chen†, Tammy Khong†, Doug Evans, Phuong Nguyen, Elsie Ross, Tom Alsaigh**  
Division of Vascular and Endovascular Surgery, Department of Surgery, University of California San Diego

† Equal contribution

---

## Overview

This repository contains all analysis code for the study of immune cell transcriptional architecture in anatomically defined regions of human carotid atherosclerotic plaques. We applied region-of-origin single-cell RNA sequencing (scRNA-seq) to paired atherosclerotic core (AC) and proximal adjacent (PA) tissue from three carotid endarterectomy donors, resolving paired immune programs at single-cell resolution.

**Preprint / Publication:** *(link to be added upon publication)*  
**Zenodo archive:** *(DOI to be added)*  
**Raw data:** NCBI GEO accession [GSE159677](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE159677)

---

## Repository Structure

```
.
├── notebooks/
│   ├── preprocessing/       # QC, integration, and cell type annotation
│   ├── tcell/               # T-cell differential expression, markers, and figure panels
│   ├── myeloid/             # Monocyte/macrophage annotation, module scoring, and figure panels
│   ├── figures/             # Final figure assembly (Figures 2 and 3)
│   └── supplemental/        # Metadata plots, additional graphs, and multi-lineage annotation
├── data/
│   └── gsea_results/        # GSEA output CSV files (B cell, monocyte, T cell)
├── LICENSE
└── README.md
```

---

## Notebooks

### Preprocessing

| Notebook | Description |
|---|---|
| `01_clustering.ipynb` | Quality control, filtering, normalization, PCA, and initial Seurat clustering of the aggregated GEO dataset |
| `02_integration.ipynb` | Sample partitioning by donor/region, DoubletFinder doublet removal, downsampling, and CCA-based integration to minimize batch effects |
| `03_azimuth_annotation.ipynb` | Automated cell type annotation using Azimuth (pbmcref), T-cell subset extraction, and re-clustering |

### T Cell

| Notebook | Description |
|---|---|
| `04_tcell_diffex.ipynb` | Differential expression analysis between PA and AC T cells using Wilcoxon rank-sum test (FindMarkers) |
| `05_tcell_markers.ipynb` | T-cell subtype marker identification and differential expression across Azimuth Level 2 subtypes |
| `06_gsea_term_graphs.ipynb` | GSEA Hallmark and GO term enrichment graphs for T-cell populations |
| `08_tcell_volcano_l1_dotplot.ipynb` | EnhancedVolcano plots for T-cell PA vs. AC differential expression; L1 cell type marker dotplot |
| `09_cleaned_marker_graphs.ipynb` | Refined UMAP, DimPlot, and marker visualization panels for all L1 and L2 cell types |
| `12_tcell_graphs.ipynb` | Extended T-cell UMAP and cluster visualization, L2 subtype breakdown by region and donor |
| `tcell_3.ipynb` | AP-1 activation and regulatory brake module scoring per cell; activation-braking state-space analysis with per-donor subtype centroids (Figure 3 panels) |

### Myeloid

| Notebook | Description |
|---|---|
| `mono.ipynb` | Monocyte/macrophage Azimuth annotation, UMAP visualization, and subsetting to CD14 Mono and cDC2 populations |
| `Mono_fig_1.ipynb` | Module scoring for inflammatory/migratory vs. lipid-associated programs; myeloid state classification and Figure 4 panels |
| `heatmap.ipynb` | Pheatmap heatmap of average myeloid marker gene expression across region and subtype |
| `13_cca_gsea.ipynb` | CCA embedding visualization and GSEA pathway term plots in Metascape format for myeloid populations |
| `11_immune_cell_graphs.ipynb` | Broad immune cell UMAP and cluster graphs; ZFP36 and regulatory gene expression exploration |

### Figures

| Notebook | Description |
|---|---|
| `14_figure2.ipynb` | Final assembly of Figure 2 panels: T-cell subtype UMAP, volcano plot, module score violin/box plots, and paired donor overlays |
| `15_figure3.ipynb` | Final assembly of Figure 3 panels: T-cell re-clustering, subtype composition, within-subtype module scores, and state-space diagram |

### Supplemental

| Notebook | Description |
|---|---|
| `07_metadata_l1_graphs.ipynb` | Dataset metadata plots (donor/region composition) and L1 cell type UMAP/DimPlot panels |
| `10_additional_graphs.ipynb` | Additional metadata plots, T-cell and monocyte marker dotplots, Hallmark enrichment dotplots, and PCA elbow plots |
| `immune_test.ipynb` | Multi-lineage Azimuth annotation across monocytes, T cells, B cells, and other cell populations |
| `additional_data.ipynb` | Additional QC and compositional analysis including donor/region stacked bar plots |

---

## Data

Raw count matrices are publicly available at NCBI GEO under accession [GSE159677](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE159677). Download the aggregated `filtered_feature_bc_matrix` h5 file and place it in a local `data/` directory before running the preprocessing notebooks.

The `data/gsea_results/` directory contains GSEA output tables (50th percentile gene ranking) for B cell, monocyte, and T cell populations, and a T-cell Hallmark pathway result table for the PA vs. AC comparison.

---

## Requirements

All analyses were performed in R via JupyterLab notebooks. Key packages:

All analyses were run under R 4.5.0 on Windows 11 x64. Key packages:

| Package | Version | Use |
|---|---|---|
| Seurat | 5.2.1 | Core single-cell analysis framework |
| SeuratObject | 5.1.0 | Seurat object infrastructure |
| Azimuth | 0.5.0 | Automated cell type annotation (pbmcref) |
| SeuratData | 0.2.2.9002 | Reference dataset access |
| DoubletFinder | 2.0.6 | Doublet detection |
| clusterProfiler | 4.14.6 | GSEA with Gene Ontology annotations |
| EnhancedVolcano | 1.28.2 | Differential expression volcano plots |
| ggplot2 | 4.0.1 | Visualization |
| patchwork | 1.3.2 | Figure assembly |
| pheatmap | — | Heatmap generation |
| tidyverse | 2.0.0 | Data wrangling |
| dplyr | 1.1.4 | Data manipulation |
| biomaRt | 2.66.0 | Gene identifier mapping |
| fgsea | 1.35.6 | Fast GSEA implementation |
| ggpubr | 0.6.2 | Publication-ready plot formatting |

A complete session info log with all attached and loaded package versions is available in `environment/session_info.txt`.

---

## Citation

If you use this code, please cite:

> Chen J†, Khong T†, Evans D, Nguyen P, Ross E, Alsaigh T. Region-Resolved Single-Cell Profiling Defines a Buffered Immune Interface in Human Carotid Plaques. *Frontiers in Cardiovascular Medicine.* *(in submission)*

This study is a secondary analysis of the dataset described in:

> Alsaigh T, Evans D, Frankel D, Torkamani A. Decoding the transcriptome of calcified atherosclerotic plaque at single-cell resolution. *Commun Biol.* 2022;5:1084. doi: [10.1038/s42003-022-04056-7](https://doi.org/10.1038/s42003-022-04056-7)

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
