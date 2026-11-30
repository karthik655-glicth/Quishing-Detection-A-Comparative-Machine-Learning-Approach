# Quishing Detection: A Comparative Machine Learning Approach for Identifying Phishing QR Codes

Course: CS4431 – Machine Learning for Cyber Security, RV University  
Team: Karthik S M (1RVU23CSE215), Amogh L (1RVU23CSE043)

Quishing is QR-code phishing: a malicious link is hidden inside a QR code, so text-based email filters
cannot see it. This project classifies QR codes as **phishing (1)** or **benign (0)** directly from the QR
image (a 69x69 binary module matrix), without decoding or visiting the embedded link.

## Files in this submission

| File | Contents |
|---|---|
| `Quishing_Detection.ipynb` | The complete project: data loading, EDA, features, models, tuning, evaluation, demo. Outputs are saved in the notebook. |
| `requirements.txt` | Python packages needed |
| `README.md` | This file |

## Dataset

- **Name:** Quishing dataset (9,987 QR codes: 5,005 benign, 4,982 phishing), stored as 69x69 binary arrays.
- **Source:** https://github.com/fouadtrad/Detecting-Quishing-Attacks-with-Machine-Learning-Techniques-Through-QR-Code-Analysis
  (file `QuishingDataset.zip`)
- **Licence:** CC-BY-4.0
- **Paper:** F. Trad and A. Chehab, "Detecting Quishing Attacks with Machine Learning Techniques Through QR Code Analysis",
  arXiv:2505.03451, 2025. https://arxiv.org/abs/2505.03451

The dataset is **not** bundled in the submission. The notebook downloads it automatically (see below).

## How to run

```bash
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Quishing_Detection.ipynb
```

Then choose **Kernel -> Restart & Run All**.

- **Dataset download:** the first code cells use `git` to clone the public repository into a folder `src/` and extract the
  two `.pickle` files into `data/`. This needs `git` and an internet connection. If that is not possible, download
  `QuishingDataset.zip` from the link above, place it at `src/QuishingDataset.zip`, and run the cell again.
- **Run time:** about 10 minutes on 2 CPU cores.
- **Hyperparameter search:** the randomised search for Random Forest, XGBoost and LightGBM takes about 20 to 25 extra minutes,
  so by default the notebook reuses the best parameters found by that search (`RUN_TUNING = False` in the setup cell).
  Set `RUN_TUNING = True` to repeat the search.
- Tested with Python 3.13, scikit-learn 1.9, XGBoost 3.4, LightGBM 4.7, NumPy 2.5, pandas 3.0. All random seeds are fixed (42).

## What the notebook does

1. Loads the dataset with a restricted unpickler (only NumPy array types are allowed, because pickle files can run code).
2. Checks the data and plots the class distribution and example QR codes.
3. Splits it with a stratified 70 % train / 15 % validation / 15 % test split.
4. Builds three feature sets: raw pixels (4,761), 50 engineered structural features, and both combined.
5. Trains six models on each feature set, with Logistic Regression as the baseline: Logistic Regression, Naive Bayes,
   Decision Tree, Random Forest, XGBoost and LightGBM.
6. Chooses the feature set on the validation split, tunes the tree ensembles, and keeps the most informative pixels (851 of 4,761).
7. Reports accuracy, precision, recall, F1, false-positive rate, ROC-AUC, a confusion matrix and ROC curves on the untouched
   test split, and ends with a demonstration on unseen QR codes.

## Results (test split, 1,499 QR codes)

| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Logistic Regression (baseline) | 0.792 | 0.788 | 0.865 |
| Random Forest (tuned) | 0.825 | 0.827 | 0.910 |
| XGBoost (tuned) | 0.829 | 0.826 | 0.913 |
| LightGBM (tuned) | 0.829 | 0.826 | 0.915 |
| XGBoost (tuned, 851 selected pixels) | 0.837 | 0.832 | 0.914 |

Differences among the top models are within sampling noise (standard error about 1 percentage point).

## Notes and limitations

- The dataset is synthetic: QR codes were generated from URL lists with one library and fixed settings, so results may not
  generalise to QR codes found in the real world.
- Pixel-based detection does not read the QR payload; it only learns structural patterns that correlate with phishing in this dataset.
- Results come from a single split and seed, and robustness against adversarial QR codes was not tested.
