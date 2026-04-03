# BioMedCLIP for Dermoscopic Skin Lesion Classification

This repository contains the implementation and experiment scaffold for the paper:

**Evolutionary Adaptation of Biomedical Vision-Language Models for Dermoscopic Skin Lesion Classification**

## Overview

We investigate how BioMedCLIP can be adapted for dermoscopic classification through three stages:

1. **Zero-shot inference (Prompt Ensemble)**
2. **Prompt-fusion refinement + Calibration**
3. **Supervised Linear Probe Adaptation**

## Dataset

HAM10000 dataset:

https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

Expected layout:

```text
HAM10000_metadata.csv
HAM10000_images_part_1/
HAM10000_images_part_2/
```

## Installation

```bash
pip install -r requirements.txt
```

## Run Experiments

### Zero-shot
```bash
python experiments/zero_shot.py --csv HAM10000_metadata.csv --img-dirs HAM10000_images_part_1 HAM10000_images_part_2
```

### Prompt Fusion + Calibration
```bash
python experiments/prompt_fusion.py --csv HAM10000_metadata.csv --img-dirs HAM10000_images_part_1 HAM10000_images_part_2
```

### Linear Probe
```bash
python experiments/linear_probe.py --csv HAM10000_metadata.csv --img-dirs HAM10000_images_part_1 HAM10000_images_part_2
```

## Metrics

- Accuracy
- Macro-F1
- Balanced Accuracy
- AUROC

## Notes

- BioMedCLIP backbone used
- Image encoder is frozen in all stages
- Temperature scaling is used in Stage 2 and Stage 3
- This repo is a cleaned GitHub-ready scaffold extracted from notebook-based experiments

## License

MIT License
