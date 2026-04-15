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

The current project scope includes:

- Local dataset-based training  
- Feature engineering and preprocessing  
- Candidate model training and comparison  
- Threshold-based classification  
- Export of a reusable model bundle  
- FastAPI backend endpoints for status and prediction  
- Swagger UI-based testing  
- Project documentation and team workflow tracking  

#### Out of Scope (Alpha Checkpoint)

The following are **not included** in the current implementation:

- Production frontend  
- Database persistence  
- Authentication and authorization  
- Dashboard analytics  
- Deployment automation  
- Case review workflow  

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