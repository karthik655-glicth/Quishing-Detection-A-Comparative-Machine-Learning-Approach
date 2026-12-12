# 🛡️ Quishing Detection: Pre-Decode Phishing QR Code Classifier

An end-to-end Machine Learning security pipeline that detects **QR-code phishing ("quishing")** directly from raw QR module matrices ($69 \times 69$ binary grids) **without decoding or resolving the embedded URL**—eliminating sandbox, crawler, and user exposure risks.

---

## 📌 Key Highlights & Engineering Architecture

- **Zero-Execution Static Analysis:** Classifies malicious vs. benign QR codes purely from visual and structural module patterns prior to URL resolution.
- **Hardened Data Deserialization (`SafeUnpickler`):** Mitigates arbitrary code execution vulnerabilities when loading serialized datasets by restricting pickle class resolution strictly to whitelisted NumPy primitives.
- **Domain-Specific 2D Feature Engineering:** Extracts **50 spatial, topological, and information-theoretic features**—including $2 \times 2$ local binary pattern Shannon entropy, connected-component morphology, run-length encoding (RLE) statistics, and geometric symmetry—combined with 4,761 raw module features.
- **Leak-Free Model Benchmarking & Pruning:** Evaluates 6 algorithms across 3 feature representations (`pixels`, `engineered`, `combined`) using stratified `70/15/15` splits and 3-fold `StratifiedKFold` cross-validation, validating feature-pruning thresholds strictly on validation data before holdout evaluation.
- **Security-Calibrated Decision Policies:** Moves beyond naive `0.50` probability thresholds by calibrating operating points on validation data for **High-Recall Security ($F_2$-optimal)** and **Enterprise Low-Friction ($FPR \le 2\%$)** deployment modes.
- **Production Serialization & Raw Image Support:** Exports a self-contained `.joblib` model artifact alongside a raw `PNG`/`JPG` preprocessing utility ready for REST API inference.

---

## 📊 Model Benchmark & Holdout Results

Evaluated on a stratified holdout test set ($N = 1,499$ QR codes):

| Model | Pixels ROC-AUC | Engineered (50) ROC-AUC | Combined (4,811) ROC-AUC |
| :--- | :---: | :---: | :---: |
| Logistic Regression (Baseline) | 0.866 | 0.834 | 0.866 |
| Naive Bayes | 0.726 | 0.777 | 0.721 |
| Decision Tree | 0.772 | 0.715 | 0.755 |
| Random Forest | 0.898 | 0.844 | 0.896 |
| LightGBM | 0.908 | 0.837 | 0.911 |
| **XGBoost (Tuned)** | **0.910** | **0.842** | **0.914** |

### Spatial Interpretability Findings
Projecting tree-based feature importances back onto the $69 \times 69$ QR grid confirms that the model assigns near-zero importance to static **finder patterns** (the three corner squares) and **quiet zones**, concentrating predictive weight on the **data/masking payload regions** and **format/version information modules** where high-entropy phishing URLs leave structural signatures.

---

## 📂 Repository Structure

```text
quishing-detection-ml/
├── data/                                    # Dataset directory (qr_codes_29.pickle, qr_codes_29_labels.pickle)
├── models/                                  # Serialized production artifacts (quishing_xgb_combined.joblib)
├── quishing_detection_production.ipynb      # Complete end-to-end training, evaluation & inference notebook
├── requirements.txt                         # Pinned Python dependencies
└── README.md                                # Project documentation
```

---

## 🚀 Quickstart

1. **Install Dependencies**
   ```bash
   pip install numpy pandas scipy scikit-learn xgboost lightgbm matplotlib seaborn pillow joblib
   ```

2. **Place Dataset Files**
   Place `qr_codes_29.pickle` and `qr_codes_29_labels.pickle` inside the `data/` folder (or root directory).

3. **Run the Pipeline**
   Open and execute `quishing_detection_production.ipynb` top-to-bottom to run data validation, feature extraction, model benchmarking, security threshold calibration, spatial interpretability plots, and `.joblib` model export.
