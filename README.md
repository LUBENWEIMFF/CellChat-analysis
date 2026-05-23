# X gene-Associated Fibroblast Cell-Cell Communication Analysis in UC

This repository contains R scripts for analyzing fibroblast-specific cell-cell communication in ulcerative colitis (UC) using single-cell RNA sequencing (scRNA-seq) data and the CellChat framework. The analysis focuses on X gene-high and X gene-low fibroblast subpopulations and their communication networks.

---

## 📌 Overview

This study aims to investigate how X gene expression in fibroblasts influences intercellular communication patterns in the UC microenvironment. We integrate scRNA-seq data with CellChat to infer ligand-receptor interactions and pathway-level signaling differences between X gene-high and X gene-low fibroblasts.

---

## 🧬 Key Features

- Fibroblast-specific subsetting from scRNA-seq data
- Stratification based on X gene expression (high vs low)
- Cell-cell communication inference using CellChat
- Identification of ligand-receptor interactions
- Pathway-level signaling analysis (e.g., VEGF, MIF, WNT, SPP1)
- Network visualization (circle plots, heatmaps, bubble plots, chord diagrams)
- Centrality and signaling role analysis

---

## 📂 Repository Structure

---

## ⚙️ Requirements

### R version
- R ≥ 4.1.0

### Required packages

```r
limma
NMF
ggplot2
ggalluvial
svglite
Seurat
CellChat
patchwork
