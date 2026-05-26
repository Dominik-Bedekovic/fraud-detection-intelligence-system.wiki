← [Home](Home)

---
## Overview

This page documents the backend and machine learning unit tests added to the Fraud Detection Intelligence System.

The purpose of these tests is to verify the most important backend prediction flows and the machine learning feature preparation logic without requiring a real PostgreSQL database, Docker container, or dataset download.

The tests are separated into two groups:

```txt
tests/backend/  → FastAPI backend tests
tests/ml/       → machine learning feature tests
```

---
## Purpose

The testing setup improves confidence that:

- backend prediction endpoints return the expected response format
- prediction requests trigger database persistence logic
- batch CSV prediction requests are handled correctly
- invalid batch uploads are rejected
- ML feature engineering produces the expected output columns
- missing or invalid ML input data is handled safely

The current test scope focuses on **unit tests**, not full integration tests.

---
## Technology Stack

| Area | Tool |
|---|---|
| Test runner | pytest |
| Backend test client | FastAPI TestClient |
| HTTP test dependency | httpx |
| DataFrame test data | pandas |
| Numeric assertions | numpy / pytest approx |
| Database handling | fake database session |

---
## Test Dependencies

The following dependencies were added for testing:

```txt
pytest
httpx
```

They are included in:

```txt
requirements.txt
```

Install dependencies with:

```bash
python -m pip install -r requirements.txt
```

or, depending on the local environment:

```bash
python3 -m pip install -r requirements.txt
```

---
## Pytest Configuration

The project uses a root-level pytest configuration file:

```txt
pytest.ini
```

Configuration:

```ini
[pytest]
testpaths = tests
pythonpath = .
```

This ensures that tests are discovered from the `tests/` folder and that project imports work correctly from the repository root.

---
## Test Folder Structure

The test files are organized as:

```txt
tests/
├── __init__.py
├── backend/
│   ├── __init__.py
│   └── test_main.py
└── ml/
    ├── __init__.py
    └── test_features.py
```

This separates backend tests from ML-specific tests.

---
## Backend Tests

Backend tests are located in:

```txt
tests/backend/test_main.py
```

These tests cover FastAPI endpoint behavior and prediction persistence logic.

---
## Backend Test Strategy

The backend currently stores prediction data in the database after each prediction request.

To keep the tests fast and independent from Docker/PostgreSQL, backend tests use a fake database session instead of a real database.

The fake database session provides the minimum methods needed by the backend code:

- `execute()`
- `add()`
- `commit()`
- `refresh()`

This allows the tests to verify that objects are added and committed without requiring a running PostgreSQL container.

---
## Backend Tests Covered

### Database health endpoint

Endpoint:

```txt
GET /db/health
```

Test verifies:

- endpoint returns HTTP 200
- response body is correct
- database session execute call is triggered

Expected response:

```json
{
  "database": "connected"
}
```

---
### Single prediction endpoint

Endpoint:

```txt
POST /predict
```

Test verifies:

- endpoint returns HTTP 200
- response contains prediction, label, and probability
- transaction object is created
- prediction result object is created
- transaction is marked with `source = "single"`
- database commit is called

The prediction service is mocked so the test does not depend on the real trained ML model output.

---
### Batch prediction endpoint

Endpoint:

```txt
POST /predict/batch
```

Test verifies:

- endpoint accepts a CSV file
- endpoint returns prediction results for all CSV rows
- batch transactions are stored
- prediction results are linked to stored transactions
- transactions are marked with `source = "batch"`
- database commit is called

The prediction service is mocked so the test does not depend on a real model prediction.

---
### Invalid batch file upload

Endpoint:

```txt
POST /predict/batch
```

Test verifies:

- non-CSV files are rejected
- endpoint returns HTTP 400
- response message explains that a CSV file is required

Expected response:

```json
{
  "detail": "Invalid file format. Please upload a CSV file."
}
```

---
## ML Tests

ML tests are located in:

```txt
tests/ml/test_features.py
```

These tests focus on:

```txt
ml/features.py
```

Specifically, they test the `FeatureSelector` transformer.

---
## ML Test Strategy

The ML tests do not train a model and do not download the dataset.

They only test the feature transformation logic on small in-memory Pandas DataFrames.

This keeps the tests fast, deterministic, and safe to run in local development or CI.

---
## ML Tests Covered

### Output feature columns

Verifies that `FeatureSelector` returns exactly the expected feature columns defined by:

```python
MODEL_FEATURES
```

This protects the model pipeline from accidental feature order or feature name changes.

---
### Transaction type normalization

Verifies that transaction type values are normalized to uppercase.

Example:

```txt
transfer → TRANSFER
```

This keeps training and inference behavior consistent.

---
### Derived feature creation

Verifies that derived fields are calculated correctly:

- `amount_log`
- `orig_balance_delta`
- `dest_balance_delta`
- `orig_zero_balance`
- `dest_zero_balance`
- `amount_to_oldbalance_ratio`

These features are used by the ML pipeline for fraud prediction.

---
### Missing required columns

Verifies that missing required columns are added safely.

If a required numeric column is missing, it is filled with `0`.

If `type` is missing, it is filled with:

```txt
UNKNOWN
```

---
### Invalid numeric values and negative values

Verifies that:

- invalid numeric values are converted safely
- negative amount and balance values are clipped to `0`
- missing numeric values are filled safely

This prevents invalid frontend or CSV input from breaking the feature pipeline.

---
### Safe ratio calculation

Verifies that `amount_to_oldbalance_ratio` does not produce invalid values when the original balance is zero.

This protects the model from division-by-zero problems.

---
### Original DataFrame immutability

Verifies that `FeatureSelector` does not mutate the original input DataFrame.

This is important because feature transformation should be predictable and side-effect free.

---
## Running Tests

Run all tests:

```bash
python -m pytest -q
```

Run backend tests only:

```bash
python -m pytest tests/backend -q
```

Run ML tests only:

```bash
python -m pytest tests/ml -q
```

If the local system uses `python3` instead of `python`:

```bash
python3 -m pytest -q
```

---
## Validation Result

The tests were executed successfully.

All tests:

```txt
10 passed
```

Backend tests:

```txt
4 passed
```

ML tests:

```txt
6 passed
```

---
## Current Test Scope

The current tests are unit tests.

They do not require:

- Docker
- real PostgreSQL database
- real database volume
- dataset download
- model retraining
- frontend browser testing

This keeps them fast and suitable for regular development.

---
## Current Limitations

The current testing setup does not yet include:

- real PostgreSQL integration tests
- Docker-based database tests
- Alembic migration tests
- frontend tests
- authentication tests
- performance tests
- full model training tests
- end-to-end tests from frontend to database

These can be added later as the project grows.

---
## Files Added or Updated

Relevant files:

```txt
pytest.ini
requirements.txt
tests/__init__.py
tests/backend/__init__.py
tests/backend/test_main.py
tests/ml/__init__.py
tests/ml/test_features.py
```

---
## Future Improvements

Recommended next steps:

1. Add integration tests with a real test database.
2. Add rollback handling tests for database errors.
3. Add CSV validation tests for missing required batch columns.
4. Add tests for authentication once login is implemented.
5. Add tests for prediction history when user-linked predictions are implemented.
6. Add CI workflow to run tests automatically on pull requests.
7. Add coverage reporting.

---
