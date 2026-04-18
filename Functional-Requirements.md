ID | Name | Requirement
-- | -- | --
F1 | Dataset loading | The system shall load the training dataset from data/AIML Dataset.csv using UTF-8 encoding and comma-separated format.
F2 | Dataset existence validation | The training workflow shall terminate with an explicit error if the dataset file is missing or inaccessible.
F3 | Target column validation | The training workflow shall verify that the dataset contains the target column isFraud and terminate with an explicit error if it is missing.
F4 | Column exclusion | The training workflow shall exclude the columns nameOrig, nameDest, and isFlaggedFraud from model inputs when present in the dataset.
F5 | Large dataset sampling | If the dataset contains more than 1,000,000 rows, the workflow shall create a stratified random sample of 1,000,000 rows while preserving class distribution.
F6 | Dataset splitting | The workflow shall split the dataset into training, validation, and test subsets using stratified sampling based on the target variable.
F7 | Required raw features | The feature engineering stage shall operate on the following raw columns: step, type, amount, oldbalanceOrg, newbalanceOrig, oldbalanceDest, and newbalanceDest.
F8 | Missing-column fallback | If any required raw column is missing, the system shall create it with a default value of 0 to ensure pipeline execution.
F9 | Categorical normalization | The feature engineering stage shall normalize the transaction type (type) to uppercase string format.
F10 | Derived features | The feature engineering stage shall derive the following features: amount_log = log1p(amount), orig_balance_delta = oldbalanceOrg - newbalanceOrig, dest_balance_delta = oldbalanceDest - newbalanceDest, orig_zero_balance = 1 if oldbalanceOrg = 0 else 0, dest_zero_balance = 1 if oldbalanceDest = 0 else 0, and amount_to_oldbalance_ratio = amount / (oldbalanceOrg + 1e-6).
F11 | Preprocessing pipeline | The system shall preprocess numeric features using median imputation and standardization, and categorical features using most-frequent imputation and one-hot encoding.
F12 | Candidate models | The training workflow shall evaluate at least the following classifiers: Logistic Regression, Random Forest, and Extra Trees.
F13 | Validation scoring | The workflow shall compute validation ROC AUC and validation PR AUC for each candidate model.
F14 | Threshold selection | The workflow shall select a classification threshold that maximizes validation F1 score based on predicted probabilities.
F15 | Threshold bounds | The selected threshold shall be constrained to the range [0.05, 0.80] after optimization.
F16 | Best model selection | The workflow shall select the best-performing model using validation PR AUC as the primary comparison metric.
F17 | Final retraining | The workflow shall retrain the selected model on the combined training and validation datasets.
F18 | Model export | The workflow shall export the trained pipeline, selected threshold, model name, feature version, and evaluation metrics to backend/model/fraud_pipeline.joblib.
F19 | Model inspection | The inspection script shall load the exported model bundle and display the stored model name, threshold, feature version, and evaluation metrics.
F20 | Allowed transaction types | The system shall accept only the following transaction types: CASH-IN, CASH-OUT, DEBIT, PAYMENT, and TRANSFER.


