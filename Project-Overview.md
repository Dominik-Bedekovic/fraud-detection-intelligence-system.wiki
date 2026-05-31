# Project Overview
## Fraud Detection System

**Version:** 1.0  
**Status:** Draft for Alpha Checkpoint / Foundation Version  
**Prepared for:** Project Documentation and Review  

---

## 1. Introduction

### 1.1 Purpose

This document defines the software requirements for the **Fraud Detection System**.  
The system is intended to detect potentially fraudulent financial transactions by combining a machine learning pipeline with a backend API that exposes prediction functionality for local testing and future frontend integration.

This document supports:
- implementation  
- demonstration  
- project review  
- future system extension  

It serves as a formal reference for the **Alpha checkpoint scope**, while also reserving space for future **Beta extensions**.

---

### 1.2 Scope

The project scope includes:

###Alpha Checkpoint

- Local dataset-based training
- Data preprocessing and feature engineering
- Candidate model training and comparison
- FastAPI backend implementation
- Prediction API endpoints
- Basic frontend application
- Transaction input form
- Backend/frontend integration
- Project documentation and team workflow tracking

###Beta Checkpoint

- Dashboard implementation
- Transaction history management
- Flagged transaction monitoring
- Analytics and reporting views
- Database integration
- User management
- User registration and authentication
- Persistent storage of transactions and predictions
- End-to-end system integration
- Deployment preparation
- Docker containerization
- Testing and documentation

---

### 1.3 Definitions, Acronyms, and Abbreviations

| Term      | Definition                                             |
|-----------|--------------------------------------------------------|
| API       | Application Programming Interface                      |
| AUC       | Area Under the Curve                                   |
| CSV       | Comma-Separated Values                                 |
| F1-score  | Harmonic mean of precision and recall                  |
| ML        | Machine Learning                                       |
| PR AUC    | Precision-Recall Area Under the Curve                  |
| ROC AUC   | Receiver Operating Characteristic Area Under the Curve |
| SRS       | Software Requirements Specification                    |

---

### 1.4 References

- Repository source code and project structure  
- Project documentation maintained in the GitHub Wiki  
- Dataset file: `data/AIML Dataset.csv`  
- FastAPI documentation  
- scikit-learn documentation  

---