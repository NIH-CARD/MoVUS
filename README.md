# MoVUS: Model for Variants of Unknown Significance

A random forest-based classifier to improve annotation and discovery of VUS in Alzheimer’s and other neurological disorders

## Overview
Variants of Uncertain Significance (VUS) are a major bottleneck in both genetic discovery and clinical interpretation in Alzheimer’s disease and related disorders (ADRD). To address this, we developed MoVUS: a machine learning pipeline that integrates 25 functional prediction scores into a balanced random forest classifier to improve the classification of missense variants.

MoVUS provides:
* High confidence, explainable predictions using SHAP
* Discovery-ready thresholds to prioritize actionable variants
* A browser-based interface to explore predictions across 100+ ADRD genes

## Web App
Explore predictions using our web app:
[MoVUS Variant Explorer (Streamlit)](https://movus-variant-explorer-441353018952.us-central1.run.app)

* Interactive pathogenicity threshold tuning
* Searchable variant browser
* SHAP-based interpretability plots

## Citation

Manuscript:
> Random forest model improves annotation and discovery of variants of uncertain significance in Alzheimer’s and other neurological disorders. 
> *In preparation* 

If you use MoVUS in your research, please cite this work.

## Repository Structure
```
MoVUS/
├── movus.ipynb       # Model development notebook (full pipeline)
├── LICENSE           # Apache 2.0
└── README.md         # You're reading it!
```

##  Methods Summary
### Training Data
* Source: dbNSFP v5.1a, ClinVar, HGMD
* Classes: Pathogenic and Benign only (high-confidence)
* Features: 25 harmonized rankscore annotations
* Filtering: Removed multicollinear features (r > 0.9)

### Model
* Classifier: Balanced Random Forest (scikit-learn + imbalanced-learn)
* Optimization: GridSearchCV with 5-fold cross-validation
* Explainability: SHAP global and local explanations

### Evaluation
* Train/Test split: 70/30
* Held-out accuracy: 98.4%
* AUC: 99.8%
* External test sets: HGMD-only, ClinVar-only, UCSF, and CARD variants
* Discovery thresholds: 0.1 / 0.9 for clinical utility

### Collaborator Discovery Sets
* CARD iNDI: 58 ADRD-relevant variants
* UCSF MAC: 5 curated variants in AD/FTD genes
* MoVUS classified ~62% of ADRD VUS; several predictions supported by clinical data


## For questions or feedback:
* Corresponding authors: mike@datatecnica.com; hampton@datatecnica.com
