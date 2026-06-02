This repository contains the R scripts developed for the Master's Thesis:

*"Integrative Proteogenomic Analysis in Early-Onset Extreme Obesity: Study of Convergent Pathophysiological Mechanisms and Candidate Biomarkers"*

The project implements a proteomics-guided genomics framework integrating serum proteomics, functional enrichment analyses, protein–protein interaction networks, association rule mining, and genomic variant prioritization to investigate the molecular basis of severe early-onset obesity.

## **Analytical Workflow**

**1. Proteomic Quality Control**

Quality control procedures applied to LC-MS/MS proteomic data, including:

Data preprocessing and normalization.
Protein filtering.
Sample distribution assessment.
Violin plots and density distributions.
Pearson correlation analysis.
Principal Component Analysis (PCA).
Mahalanobis distance calculation.
Detection of potential outlier samples.
Generation of quality-control figures.

**2. Discriminant Proteomic Analysis**

Identification of obesity-associated proteomic signatures through:

Partial Least Squares Discriminant Analysis (PLS-DA).
Repeated M-fold cross-validation.
Variable Importance in Projection (VIP) scoring.
Differential protein expression analysis.
Multiple testing correction.
Heatmap visualization of discriminant proteins.
Identification of candidate protein biomarkers.

**3. Functional Enrichment Analysis**

Biological interpretation of discriminant proteins through:

Gene Ontology (GO) enrichment analysis.
KEGG pathway enrichment analysis.
Reactome pathway enrichment analysis.
REVIGO semantic summarization.
Upstream regulator prediction.
Transcription factor enrichment analysis.
Functional network characterization.

**4. Apriori Analysis and Gene Co-occurrence Networks**

Identification of recurrent genomic patterns among biologically relevant genes through:

Association rule mining using the Apriori algorithm.
Frequent variant combination discovery.
Co-occurrence matrix generation.
Heatmap construction.
Network analysis.
Circos plot visualization.
Identification of recurrent variant and haplotype patterns.

**5. Variant Filtering and Prioritization**

Identification of potentially relevant genetic variants through:

Population frequency filtering.
Functional annotation.
ACMG-guided prioritization.
Pathogenicity prediction assessment.
Rare variant selection.
Candidate variant prioritization.
Gene burden analysis.
Patient-gene heatmap generation.
Proteomics-guided genomic interpretation.
Required Packages

## Statistical Packages

**All analyses were performed in RStudio (version 2025.05.0).**

**Core Data Manipulation:**
dplyr
tidyr
tidyverse
readr
stringr
tibble
reshape2

**Statistical Analysis:** 
mixOmics
stats
Visualization
ggplot2
patchwork
pheatmap

**Functional Enrichment:**
clusterProfiler
org.Hs.eg.db
ReactomePA
enrichplot
enrichR

**Association Rule Mining:**
arules
arulesViz

**Network Analysis:**
igraph
ggraph
circlize
Data Export
writexl
openxlsx
Main Outputs

## The repository generates:

Proteomic quality-control reports.
PCA visualizations.
PLS-DA score plots.
VIP rankings.
Differential expression tables.
Heatmaps.
GO, KEGG, and Reactome enrichment results.
REVIGO input files.
Upstream regulator analyses.
STRING-based network analyses.
Association rule tables.
Co-occurrence matrices.
Candidate variant tables.
Variant prioritization reports.
Publication-ready figures and supplementary material.
Reproducibility

All analyses described in the Master's Thesis can be reproduced using the scripts available in this repository. Due to ethical and privacy regulations, patient-level genomic and proteomic datasets are not publicly available.

## Author

Jordi Tortosa-Carreres, MSc, PhD
Clinical Laboratory Specialist
Hospital Universitari i Politècnic La Fe
Valencia, Spain
