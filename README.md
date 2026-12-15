# BioBERT Evidence Polarity Classification

This repository contains the implementation and experimental code for the research study:

**Confidence Calibration and Selective Prediction for Biomedical Evidence Polarity Classification: A Claim- and Document-Disjoint Evaluation of BioBERT**

## Overview

This study investigates biomedical evidence polarity classification using BioBERT, with particular emphasis on confidence calibration and selective prediction.

The experiments include:

- Binary classification of SUPPORT and CONTRADICT evidence.
- Claim- and document-disjoint dataset partitioning.
- BioBERT fine-tuning using three random seeds (7, 21 and 42).
- Post-hoc temperature scaling.
- Evaluation using Accuracy, Macro-F1, NLL, Brier Score and ECE.
- Confidence-based selective prediction.

## Repository structure

- `notebooks/`: Google Colab experiment notebooks.
- `src/`: Reusable implementation scripts.
- `configs/`: Experiment configurations.
- `results/`: Experimental metrics and evaluation summaries.

## Model

- Base model: `dmis-lab/biobert-base-cased-v1.1`
- Maximum sequence length: 256
- Training epochs: 4
- Batch size: 4
- Learning rate: 2e-5
- Weight decay: 0.01
- Random seeds: 7, 21 and 42

## Reproducibility

The notebooks document the preprocessing, training, calibration and evaluation procedures.

Refer to `requirements.txt` for the Python dependencies and the experiment configuration for the training settings.

## Data availability

The dataset is derived from SciFact. The processed claim-document partitions and instructions for obtaining the source data will be documented here.

## License

See the LICENSE file.
