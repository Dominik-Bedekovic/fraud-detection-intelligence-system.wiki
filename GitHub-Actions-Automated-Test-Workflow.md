# GitHub Actions Automated Test Workflow

← [Home](Home)

---

## Overview

This page documents the GitHub Actions workflow added to the Fraud Detection Intelligence System.

The workflow automatically runs the backend and machine learning unit tests when code is pushed or when a pull request is opened.

The main goal is to make sure that test failures are visible before code is merged into the main branch.

---

## Purpose

Before this workflow, tests had to be run manually with:

```bash
python -m pytest -q
```

After adding GitHub Actions, the same test command can also run automatically in GitHub.

This helps the team verify that:

- backend unit tests still pass
- ML feature tests still pass
- pull requests do not break existing tested behavior
- contributors get faster feedback before merging changes

---

## Workflow File

The workflow is defined in:

```txt
.github/workflows/tests.yml
```

GitHub automatically detects workflow files placed inside:

```txt
.github/workflows/
```

---

## Workflow Name

The workflow name is:

```txt
Backend and ML Tests
```

This is the name shown in the GitHub Actions tab and in pull request checks.

---

## Trigger Events

The workflow runs on:

- pushes to `main`
- pushes to `feature/**` branches
- pull requests targeting `main`

Example trigger configuration:

```yaml
on:
  push:
    branches:
      - main
      - "feature/**"
  pull_request:
    branches:
      - main
```

This means the test workflow runs automatically when a developer pushes changes to a feature branch or opens a pull request into `main`.

---

## CI Job

The workflow contains one job:

```txt
Run pytest
```

The job runs on:

```txt
ubuntu-latest
```

This provides a clean Linux environment for every workflow run.

---

## Workflow Steps

The workflow performs these steps:

1. Checkout repository
2. Set up Python
3. Install dependencies
4. Run tests

---

## Step 1: Checkout Repository

The workflow checks out the project source code using:

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

This makes the repository files available inside the GitHub Actions runner.

---

## Step 2: Set Up Python

The workflow installs the configured Python version using:

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"
```

Python 3.12 is recommended for the CI workflow because it is stable for the current backend and ML dependencies.

If the project later standardizes on another Python version, this value can be adjusted.

---

## Step 3: Install Dependencies

The workflow installs project dependencies from:

```txt
requirements.txt
```

Command:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

This installs the backend, ML, database, authentication, and test dependencies required for the test suite.

---

## Step 4: Run Tests

The workflow runs:

```bash
python -m pytest -q
```

This executes all tests discovered under:

```txt
tests/
```

The current test structure is:

```txt
tests/
├── backend/
│   └── test_main.py
└── ml/
    └── test_features.py
```

---

## Full Workflow Example

```yaml
name: Backend and ML Tests

on:
  push:
    branches:
      - main
      - "feature/**"
  pull_request:
    branches:
      - main

jobs:
  test:
    name: Run pytest
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt

      - name: Run tests
        run: |
          python -m pytest -q
```

---

## Test Scope

The workflow runs the existing automated unit tests.

Current test coverage includes:

### Backend tests

- database health endpoint
- single prediction endpoint
- batch prediction endpoint
- invalid batch file upload handling

### ML tests

- feature column output
- transaction type normalization
- missing required column handling
- numeric conversion
- negative value clipping
- derived feature creation
- safe ratio calculation
- original DataFrame immutability

---

## Database Requirement

The workflow does not start Docker or PostgreSQL.

This is intentional.

The backend tests use a fake database session and FastAPI dependency overrides, so they can run without a real PostgreSQL database.

This keeps the workflow faster and simpler.

---

## Authentication Handling in Tests

The backend prediction endpoints require authentication.

The unit tests override the authentication dependency and provide a fake authenticated user.

This allows CI to test the endpoint logic without needing to create a real JWT token or connect to a real user database.

---

## Local Validation

Before pushing changes, developers can run the same command locally:

```bash
python -m pytest -q
```

Expected result:

```txt
10 passed
```

Backend tests only:

```bash
python -m pytest tests/backend -q
```

ML tests only:

```bash
python -m pytest tests/ml -q
```

---

## Pull Request Behavior

When a pull request is opened, GitHub will automatically show the workflow result.

A successful workflow means:

```txt
All configured backend and ML tests passed.
```

A failed workflow means one or more tests failed or dependencies could not be installed.

Developers should open the failed workflow log in GitHub Actions to see the exact error.

---

## Current Limitations

The current workflow does not include:

- real PostgreSQL integration tests
- Docker Compose service startup
- frontend tests
- deployment checks
- code coverage reporting
- linting
- formatting checks
- security scanning

These can be added in future workflow improvements.

---

## Future Improvements

Recommended future CI improvements:

1. Add coverage reporting.
2. Add linting with Ruff or Flake8.
3. Add formatting checks with Black.
4. Add integration tests with PostgreSQL service container.
5. Add separate workflow jobs for backend and ML tests.
6. Add dependency caching to speed up workflow execution.
7. Add branch protection so pull requests cannot be merged when tests fail.

---

## Related Files

Relevant files:

```txt
.github/workflows/tests.yml
pytest.ini
requirements.txt
tests/backend/test_main.py
tests/ml/test_features.py
```