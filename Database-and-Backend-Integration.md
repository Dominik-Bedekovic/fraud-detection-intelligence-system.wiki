# Database and Backend Integration

← [Home](Home)

---
## Overview

The database and backend integration layer is responsible for storing submitted transaction data and fraud prediction results in a PostgreSQL database.

The implementation connects the FastAPI backend with the prepared database schema by using SQLAlchemy models and a shared database session dependency.

The high-level flow is:

```txt
frontend input → FastAPI endpoint → ML prediction → transaction storage → prediction result storage → API response
```

---
## Purpose

This implementation supports the Beta milestone by adding database persistence for prediction workflows.

The goal is to make prediction results traceable instead of only returning them temporarily to the frontend.

The database layer currently supports:

- local PostgreSQL development
- SQLAlchemy database connection
- ORM models for project tables
- database connectivity health check
- single prediction storage
- batch prediction storage
- prediction result storage
- model metadata storage

---
## Technology Stack

| Layer | Technology |
|---|---|
| Database | PostgreSQL |
| Backend framework | FastAPI |
| ORM / database toolkit | SQLAlchemy |
| Database driver | psycopg2-binary |
| Environment loading | python-dotenv |
| Local development | Docker Compose |

---
## Local Database Setup

The local PostgreSQL database is started with Docker Compose:

```bash
docker compose up -d
```

The local database connection string is:

```txt
postgresql://fdis_user:fdis_password@localhost:5432/fdis
```

The backend reads the database connection from:

```env
DATABASE_URL=postgresql://fdis_user:fdis_password@localhost:5432/fdis
```

The real `.env` file should not be committed to Git.

---
## Database Schema

The SQL schema is stored in:

```txt
docs/database-schema.sql
```

The schema defines the following tables:

- `roles`
- `users`
- `transactions`
- `prediction_results`
- `email_verification_tokens`

---
## Database Tables

### roles

Stores available application roles.

Default roles:

- `user`
- `admin`
- `analyst`

These roles are inserted when the schema is applied.

---
### users

Stores registered application users.

Important fields:

- `email`
- `password_hash`
- `full_name`
- `role_id`
- `is_active`
- `is_email_verified`
- `created_at`
- `updated_at`

This table is prepared for future registration and login implementation.

Passwords must be stored only as hashes, never as plain text.

---
### transactions

Stores transaction input data submitted to the fraud detection model.

Important fields:

- `user_id`
- `step`
- `type`
- `amount`
- `oldbalanceOrg`
- `newbalanceOrig`
- `oldbalanceDest`
- `newbalanceDest`
- `source`
- `created_at`

The `source` field identifies whether the transaction came from:

- `single`
- `batch`

The `user_id` field is nullable because authentication is not fully connected yet.

---
### prediction_results

Stores the machine learning output for each saved transaction.

Important fields:

- `transaction_id`
- `prediction`
- `label`
- `probability`
- `model_name`
- `model_version`
- `threshold`
- `created_at`

Each prediction result is linked to one stored transaction by `transaction_id`.

---
### email_verification_tokens

Prepared for future email verification support.

Important fields:

- `user_id`
- `token`
- `expires_at`
- `used_at`
- `created_at`

Email verification is not required for the current implementation, but the database structure is prepared for it.

---
## Backend Database Connection

The database connection is implemented in:

```txt
backend/app/database.py
```

Responsibilities:

- load environment variables
- read `DATABASE_URL`
- create SQLAlchemy engine
- create database session factory
- expose `get_db()` for FastAPI dependency injection

Core connection flow:

```txt
.env / DATABASE_URL → SQLAlchemy engine → SessionLocal → FastAPI dependency
```

The backend uses this fallback local connection string if `DATABASE_URL` is not set:

```txt
postgresql://fdis_user:fdis_password@localhost:5432/fdis
```

---
## ORM Models

The SQLAlchemy ORM models are implemented in:

```txt
backend/app/models.py
```

Models:

- `Role`
- `User`
- `Transaction`
- `PredictionResult`
- `EmailVerificationToken`

These models represent the prepared PostgreSQL tables in Python code.

---
## Column Mapping

The SQL schema contains dataset-style field names such as:

- `oldbalanceOrg`
- `newbalanceOrig`
- `oldbalanceDest`
- `newbalanceDest`

PostgreSQL stores unquoted column names in lowercase internally.

Because of that, the SQLAlchemy model maps these fields explicitly:

```python
oldbalanceOrg = Column("oldbalanceorg", Float, nullable=False)
newbalanceOrig = Column("newbalanceorig", Float, nullable=False)
oldbalanceDest = Column("oldbalancedest", Float, nullable=False)
newbalanceDest = Column("newbalancedest", Float, nullable=False)
```

This keeps the Python attributes aligned with the frontend and ML naming while matching the actual PostgreSQL column names.

---
## Database Health Check

A health check endpoint was added:

```txt
GET /db/health
```

The endpoint executes:

```sql
SELECT 1
```

Expected response:

```json
{
  "database": "connected"
}
```

This confirms that the backend can connect to PostgreSQL successfully.

---
## Single Prediction Storage

Endpoint:

```txt
POST /predict
```

Flow:

1. User submits one transaction from the frontend.
2. FastAPI validates the request with the `Transaction` Pydantic model.
3. The ML pipeline calculates the fraud probability.
4. The transaction is saved in the `transactions` table.
5. The prediction result is saved in the `prediction_results` table.
6. The API returns the prediction result to the frontend.

The transaction is stored with:

```txt
source = "single"
```

Because authentication is not ready yet, `user_id` is not assigned.

---
## Batch Prediction Storage

Endpoint:

```txt
POST /predict/batch
```

Flow:

1. User uploads a CSV file.
2. FastAPI reads the uploaded file.
3. Pandas loads the CSV into a DataFrame.
4. The ML pipeline predicts fraud probability for each row.
5. Each transaction row is saved in the `transactions` table.
6. Each prediction result is saved in the `prediction_results` table.
7. The API returns all prediction results to the frontend.

Batch transactions are stored with:

```txt
source = "batch"
```

---
## Stored Prediction Metadata

The backend stores additional model information when available from the exported model bundle.

Stored metadata:

- `model_name`
- `model_version`
- `threshold`

This makes prediction records easier to trace and review later.

---
## Verification

### Start PostgreSQL

```bash
docker compose up -d
```

### Start backend

```bash
python -m uvicorn backend.app.main:app --reload
```

or:

```bash
python3 -m uvicorn backend.app.main:app --reload
```

### Check database connection

Open:

```txt
http://127.0.0.1:8000/db/health
```

Expected response:

```json
{
  "database": "connected"
}
```

### Test prediction storage

Open:

```txt
http://127.0.0.1:8000
```

Submit a prediction through the frontend.

Then inspect the database.

---
## Useful Database Commands

Enter PostgreSQL:

```bash
docker exec -it fdis-postgres psql -U fdis_user -d fdis
```

If Docker requires elevated permissions:

```bash
sudo docker exec -it fdis-postgres psql -U fdis_user -d fdis
```

List tables:

```sql
\dt
```

Check roles:

```sql
SELECT * FROM roles;
```

Check transactions:

```sql
SELECT * FROM transactions;
```

Check prediction results:

```sql
SELECT * FROM prediction_results;
```

Exit PostgreSQL:

```sql
\q
```

---
## Reset Local Database

To fully reset the local PostgreSQL database:

```bash
docker compose down -v
docker compose up -d
```

Warning:

```txt
docker compose down -v
```

removes the local PostgreSQL volume and deletes all locally stored data.

---
## Files

Relevant files:

- `backend/app/database.py`
- `backend/app/models.py`
- `backend/app/main.py`
- `docs/database-schema.sql`
- `docker-compose.yml`
- `.env.example`
- `requirements.txt`
- `README.md`

---
## Current Limitations

The current implementation does not yet include:

- production database hosting
- Neon database migration
- user registration logic
- login logic
- authenticated prediction history
- admin review dashboard
- Alembic migrations
- rollback handling for partial batch insert failures
- advanced CSV validation before batch insert

---
## Future Improvements

Recommended next steps:

1. Add Alembic migrations.
2. Add a dedicated CRUD/service layer.
3. Add transaction rollback handling.
4. Connect stored predictions to authenticated users.
5. Add prediction history in the frontend.
6. Add admin/analyst review functionality.
7. Move the database from local Docker PostgreSQL to Neon or another managed PostgreSQL provider.

---