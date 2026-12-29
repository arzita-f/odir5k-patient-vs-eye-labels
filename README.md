# Patient-Level Versus Eye-Level Labels on ODIR-5K

An exploratory paired comparison of how label granularity affects eight-class multi-label fundus classification on the ODIR-5K dataset.

ODIR-5K provides diagnostic flags per **patient**, which are often copied to both eyes for training. It also provides diagnostic keywords per **eye**. This project rebuilds eye-level labels from those keywords and asks two questions:

1. **How often do the two labelings disagree?**
2. **Does training on eye-level labels change classifier performance?**

## Key results

| | Value |
|---|---|
| Eyes analysed (after cleaning) | 6,965 eyes from 3,497 patients |
| Eyes whose patient-level label differs from the eye-level label | 1,466 (21.0%) |
| Macro-AUROC on the neutral test key, eye-level vs patient-level training | 0.893 vs 0.881 |
| Difference (95% patient-level bootstrap CI) | +0.012 (+0.005 to +0.018) |

The overall difference is consistent across resamples but smaller than the post hoc practical margin of 0.02 macro-AUROC. Gains were concentrated in the Normal, Diabetes (diabetic retinopathy), and Other classes. The remaining five classes had too few test eyes with differing labels to be interpreted.

*The neutral test key is the subset of test eyes on which both labelings agree, so neither model is scored against its own training labels.*

## Methods in brief

- **Data audit:** checks for missing values, unreadable or very dark images, and duplicated photographs. Ungradable eyes were excluded by predefined keyword rules.
- **Eye-level labels (K):** built from the per-eye diagnostic keywords with a fixed keyword-to-class mapping. Patient-level labels (P) are the original flags copied to both eyes.
- **Split:** patient-grouped multi-label stratified split (20% locked test set, five development folds), so both eyes of a patient always stay in the same part.
- **Model:** ImageNet-pretrained ResNet-18 (PyTorch), trained once on P and once on K for each of five paired seeds.
- **Evaluation:** macro-AUROC and macro-AP on three answer keys, with 1,000 patient-level bootstrap resamples for confidence intervals. All analysis rules were fixed before model results were seen, except the practical margin, which was added post hoc.

## Repository contents

```
odir5k_patient_vs_eye_labels.ipynb   full pipeline, from data audit to result tables
requirements.txt                     Python dependencies
```

## Data

The ODIR-5K images and annotations are **not included** in this repository. Download them from the [ODIR-2019 Grand Challenge dataset page](https://odir2019.grand-challenge.org/dataset/) and place them as follows:

```
data/ODIR-5K/
├── ODIR-5K_Training_Annotations(Updated)_V2.xlsx
└── ODIR-5K_Training_Dataset/      (fundus .jpg files)
```

## How to run

**Google Colab (recommended, GPU needed for training):**
1. Upload the ODIR-5K folder to `MyDrive/ODIR-5K` in your Google Drive.
2. Open the notebook in Colab and select a GPU runtime.
3. Run all cells. Outputs are saved to `MyDrive/odir_outputs`.

**Local:**
```bash
pip install -r requirements.txt
jupyter notebook odir5k_patient_vs_eye_labels.ipynb
```
Edit `DATA_DIR` in section 0.3 if your data is stored elsewhere.

The reported results were produced on a Tesla T4 GPU with Python 3.13, PyTorch 2.14, and torchvision 0.29.

## Status

Manuscript in preparation.

## Author

Arzita Diandra Diva Fadhilla, Faculty of Medicine, Universitas Abdurrab, Indonesia
ORCID: [0009-0002-2247-3020](https://orcid.org/0009-0002-2247-3020)

Supervised by Thalita Dewi Rahmaniar, Telkom University.
