# pediatric-exercise-microbiome-ont-ML
 Research analyzing gut microbiome changes in children following a martial arts intervention using Oxford Nanopore full-length 16S sequencing. Combines traditional statistics (ANCOM-BC2, FAPROTAX) with machine learning (Random Forest, XGBoost, SHAP) for taxonomic and functional profiling.


 Thesis Project | Bioinformatics | Oxford Nanopore Sequencing | Machine Learning

This repository contains the code, data, and analysis for a research project investigating the effects of short-term structured exercise (martial arts) on the gut microbiome composition and function of school-aged children using Oxford Nanopore Technologies' full-length 16S rRNA sequencing and advanced computational methods.

📖 Overview
The human gut microbiome plays a crucial role in childhood development and health. While physical activity (PA) is a known modulator of the gut microbiota in adults, its effects from short-term, structured interventions in children are poorly understood. This study employs a cross-sectional design to compare the gut microbiomes of children engaged in general PA versus those also participating in martial arts training for less than a year.

The project leverages the power of long-read sequencing to achieve species-level resolution and utilizes a robust, multi-pipeline bioinformatics approach complemented by statistical and machine learning models to identify subtle yet significant microbial shifts.

🔑 Key Findings
No significant change in overall microbial alpha diversity (richness/evenness) was observed between groups.

Differential abundance analysis (ANCOM-BC2) and machine learning feature selection (Random Forest, XGBoost + SHAP) consistently identified a significant enrichment of the genus Haemophilus (Log2FC ~2.85, q=0.0026) in the martial arts intervention group (BSL).

Functional trait prediction (FAPROTAX) suggested an increase in genetic potential for pathways like fumarate_respiration and nitrate_reduction in the BSL group, alongside an intriguing increase in traits linked to human_pathogens_meningitis and septicemia, potentially indicating an exercise-induced immune modulation or gut stress response.

The Firmicutes/Bacteroidetes (F/B) ratio and abundances of common Short-Chain Fatty Acid (SCFA) producers (e.g., Faecalibacterium, Bifidobacterium) did not differ significantly.

🛠️ Tech Stack & Methods
Sequencing: Oxford Nanopore MinION Mk1B (R10.4.1 flow cell), Full-length 16S rRNA (V1-V9)

Bioinformatics Pipelines:

EPI2ME WF-16S (ONT's cloud-based workflow)

MetONTIIME (QIIME2-based pipeline for ONT data)

PRONAME (A processing pipeline for Nanopore metabarcoding data)

Statistical Analysis: Alpha/Beta Diversity, PERMANOVA, ANCOM-BC2 (Differential Abundance)

Machine Learning: Random Forest, XGBoost, Support Vector Machines (SVM) for classification and feature selection, interpreted with SHAP values.

Functional Annotation: FAPROTAX

Languages: R, Python, Bash

Tools: QIIME2, VSEARCH, Minimap2, NanoPlot, etc.

## 📁 Repository Structure

```
pediatric-exercise-microbiome-ont-ml/
├── data/
│   ├── raw/                 # Raw FASTQ files (not uploaded, SRA link provided)
│   ├── processed/           # Processed feature tables, taxonomy files
│   └── metadata.csv         # Sample metadata
├── notebooks/
│   ├── 01_epi2me_analysis.Rmd
│   ├── 02_metontiime_analysis.ipynb
│   ├── 03_proname_processing.sh
│   ├── 04_ml_analysis_shap.ipynb
│   └── 05_functional_annotation.Rmd
├── results/
│   ├── figures/             # All generated plots and figures
│   └── tables/              # Statistical results, ML feature importance
├── scripts/                 # Helper scripts and functions
├── docs/                    # Thesis text and related documents
│   └── thesis_draft.pdf
├── README.md
└── environment.yml          # Conda environment for reproducibility
```
