#  Machine Learning

← [[Home]]

---

## Overview

Machine Learning (ML) pipeline is responsible for transforming raw transaction data into a trained fraud detection model and preparing it for backend inference.

The pipeline follows this high-level flow:

```
dataset → preprocessing → feature engineering → model training → evaluation → selection → export
```

---

## Feature Engineering

The feature engineering stage prepares raw dataset columns into model-ready inputs.

### Input features

The pipeline expects the following raw attributes:

* `step`
* `type`
* `amount`
* `oldbalanceOrg`
* `newbalanceOrig`
* `oldbalanceDest`
* `newbalanceDest`

### Transformations

The system performs:

* normalization of categorical values (`type → uppercase`)
* fallback handling for missing columns
* creation of derived features:

**Derived features:**

* `amount_log`
* `orig_balance_delta`
* `dest_balance_delta`
* `orig_zero_balance`
* `dest_zero_balance`
* `amount_to_oldbalance_ratio`

These features improve model performance by capturing transaction behavior patterns.

---

## Preprocessing

The preprocessing pipeline ensures consistent input format for all models.

### Numeric features

* missing values → filled with median
* scaling → standardization

### Categorical features

* missing values → most frequent value
* encoding → one-hot encoding

This is implemented as a unified sklearn pipeline to ensure **train-serving consistency**.

---

## Model Training

The training workflow is executed via:

```bash
python -m ml.train
```

### Steps

1. Load dataset from `data/AIML Dataset.csv`
2. Validate presence of `isFraud` target column
3. Remove unused columns
4. Optionally sample large datasets
5. Split dataset:

   * training
   * validation
   * test

---

## Sequence Diagram

![Sequence Diagram](https://raw.githubusercontent.com/wiki/Dominik-Bedekovic/fraud-detection-intelligence-system/diagrams/Sequence_Diagram.png  "Sequence Diagram")

---

## Model Evaluation

Each candidate model is evaluated using:

* ROC AUC
* PR AUC (primary metric)

### Threshold Selection

* threshold is selected based on **best validation F1-score**
* constrained between **0.05 and 0.80**

---

## Model Selection

The system evaluates multiple candidate models:

* Logistic Regression
* Random Forest
* Extra Trees

### Selection criteria

* primary metric: **PR AUC**
* best-performing model is selected
* model is retrained on **train + validation data**

---

## Model Export

After training, the final pipeline is exported:

```
backend/model/fraud_pipeline.joblib
```

### Exported content

* trained sklearn pipeline
* selected model
* decision threshold
* metadata (metrics, model name)

---

## Inference Consistency

The same pipeline used during training is reused in the backend:

* no duplicated preprocessing logic
* ensures identical feature transformation
* reduces risk of prediction mismatch

---

## Model Inspection

The exported model can be inspected using:

```bash
python -m ml.evaluate
```

This displays:

* model name
* threshold
* feature version
* evaluation metrics

---

## Limitations

* depends on dataset schema (PaySim-like structure)
* no hyperparameter tuning (baseline only)
* no model versioning yet

---

## Potential Future Improvements

The following items represent possible directions for future development. 
They are not part of the current project scope and may be implemented depending on project needs and priorities:

- additional models
- feature selection techniques
- model versioning
- experiment tracking

---


