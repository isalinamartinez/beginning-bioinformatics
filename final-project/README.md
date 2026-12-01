
# Analysis of hspg2 Gene Expression Across Cell Populations in 5 dpf Danio rerio (Zebrafish)

**Author:** Isalina Martinez  
**Course:** Beginning Bioinformatics  
**Project:** Individual Final Project

## Project Overview

This project explores how hspg2 gene expression varies across tissue populations in zebrafish at 5 days post-fertilization (5 dpf). The hspg2 gene encodes perlecan, a component of the extracellular matrix involved in tissue structure and development.

My original project involved body-length measurements and genotyping data from zebrafish collected in Dr. Quintana's lab. Due to delays in obtaining genotyping results, I decided to use publicly available single-cell RNA-seq data instead.

## Research Question

What does hspg2 gene expression variation look like across cell populations in Danio rerio (zebrafish) at 5 days post-fertilization (5 dpf)?

## Dataset

- Source: Daniocell
- GEO accession: GSE223922
- Organism: Danio rerio
- Original dataset: 489,686 cells and 36,250 genes
- Developmental stage: 120 hpf (5 dpf)
- Filtered dataset: 21,087 cells across 18 tissue categories

Data sources:
- https://daniocell.nichd.nih.gov/
- https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE223922

## Analysis Workflow

1. Download the metadata, expression matrix, and gene and cell identifier files.
2. Filter the metadata to include cells at 5 dpf.
3. Identify and extract raw hspg2 counts using gzip and awk.
4. Match expression counts to their corresponding cell IDs.
5. Assign zero counts to cells without recorded hspg2 counts.
6. Calculate the number and percentage of cells with detectable expression by tissue.
7. Calculate total counts per cell and verify them against the nUMI values in the metadata.
8. Normalize hspg2 counts using counts per 10,000 (CP10K).
9. Generate figures and summary tables.

Detectable expression was defined as a raw hspg2 count of at least one.

Normalization was calculated by dividing each cell's raw hspg2 count by its total UMI count and multiplying by 10,000. Mean normalized expression was calculated across all cells within each tissue category, including cells with zero counts.

## Main Findings

- 1,088 of the 21,087 cells (5.16%) had detectable hspg2 expression.
- Muscle had the highest percentage of cells with detectable expression (23.22%).
- Mesenchyme had the highest number of cells with detectable expression (259 cells).
- Mural tissue had the highest mean normalized expression (0.952 CP10K).
- Tissue rankings differed between detection percentages and mean normalized expression.

## Repository Contents

- `HSPG2_Expression_Zebrafish_5dpf.ipynb`: Complete analysis notebook.
- `README.md`: Project overview and reproducibility information.
- `ai_usage.md`: Documentation of AI assistance.
- `figures/`: Three figures generated during the analysis.
- `results/`: Summary tables containing raw and normalized expression results.

## Reproducing the Analysis

The analysis was completed in Google Colab.

1. Open the notebook in Google Colab.
2. Connect to a runtime.
3. Mount Google Drive when prompted.
4. Run the notebook cells in order.
5. Follow the instructions for downloading and extracting the dataset.

The original expression matrix is approximately 2.68 GB when compressed and is not included in this repository. Download and extraction times may vary depending on the runtime and available resources.

## Software and Versions

- Python: 3.13.18
- pandas: 2.2.3
- NumPy: 2.4.6
- Matplotlib: 3.10.0
- gzip: 1.12
- mawk: 1.3.4

## Limitations

This was an exploratory analysis. Tissue populations contained different numbers of cells, and cells with zero recorded counts may still have expression that was not detected. No statistical significance testing was performed.

## AI Usage

ChatGPT was used to assist with project planning, understanding the dataset, code development, troubleshooting, visualization, and scientific writing. Additional details are provided in `ai_usage.md`.

## Dataset Reference

Sur, A., Wang, Y., Capar, P., Margolin, G., Prochaska, M. K., & Farrell, J. A. (2023). Single-cell analysis of shared signatures and transcriptional diversity during zebrafish development. Developmental Cell, 58(24), 3028–3047.e12.

https://doi.org/10.1016/j.devcel.2023.11.001
