# COPD Cough Research Challenge

Can the public Cough-COPD (CC) dataset support reliable
COPD classification based on acoustic features?

## Overview

This project investigates 853 cough recordings across 289
folders using MFCC features, baseline models, and
folder-grouped cross-validation.

**Key finding:** A model using recording details achieved
a ROC-AUC of 0.821, outperforming the MFCC model (0.650)
on the full dataset. This suggests that collection and
processing characteristics may contribute to classification
performance.

![Model comparison](outputs/figures/model_comparison.png)

## How to run

1. Download the dataset from https://zenodo.org/records/10209837
   and extract it.
2. Place the `COPD` and `Healthy` folders inside `data/raw/`.
3. Run `pip install -r requirements.txt`.
4. Run `notebooks/data_inventory.ipynb`, followed by
   `notebooks/modeling_and_evaluation.ipynb`.

## Contents

- `notebooks/`: Data exploration, feature extraction and modeling
- `outputs/`: Figures and results
- `report/`: One-page scientific summary and significance statement
- `decisions.md`: Methodological decisions and the reasoning
