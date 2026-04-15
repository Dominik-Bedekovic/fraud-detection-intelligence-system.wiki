## Architecture Overview

### High-Level Architecture

The solution is split into four logical layers:

1. **Data Layer** — local CSV dataset storage  
2. **ML Layer** — feature engineering, preprocessing, training, selection, export  
3. **Backend Layer** — FastAPI endpoints and predictor service  
4. **Presentation Layer** — reserved future frontend integration  

### Main Components

**Dataset Component**  
Provides the local training source file at `data/AIML Dataset.csv`.

**Feature Engineering Component**  
Implemented in `ml/features.py`. It normalizes raw inputs, creates fallback values for missing fields, and derives additional features.

**Training Component**  
Implemented in `ml/train.py`. It loads the dataset, performs splitting, builds pipelines, compares candidate models, selects the threshold, evaluates the final model, and exports the bundle.

**Model Inspection Component**  
Implemented in `ml/evaluate.py`. It loads the saved model bundle and prints stored metadata and metrics.

**Backend API Component**  
Implemented in `backend/app/main.py`. It exposes `GET /`, `GET /health`, and `POST /predict`.

**Predictor Component**  
Implemented in `backend/app/predictor.py`. It loads the model bundle, applies inference, and returns the final label.

**Schema Validation Component**  
Implemented in `backend/app/schemas.py`. It validates input payloads and normalizes transaction type values.

### Execution Flow Summary

The overall execution flow is:

1. Load the dataset  
2. Validate the target column  
3. Drop unused columns  
4. Optionally sample large datasets  
5. Split into train / validation / test  
6. Train candidate pipelines  
7. Evaluate candidates on validation data  
8. Choose the threshold using validation F1  
9. Select the best model by validation PR AUC  
10. Retrain on train + validation  
11. Evaluate on test data  
12. Export the model bundle  
13. Load the bundle in the backend  
14. Validate API request data  
15. Predict fraud probability  
16. Apply the saved threshold  
17. Return the response
