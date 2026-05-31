← [[Home]]

# WBS

## Alpha checkpoint

### 1. Project Setup

1.1. Define the project name and goal  
1.2. Create a shared GitHub repository  
1.3. Agree on a branching strategy  
1.4. Create the initial directory structure  
1.5. Assign tasks to team members  
1.6. Define deadlines and milestones

### 2. Dataset and Data Documentation

2.1. Select a Kaggle dataset  
2.2. Download the dataset  
2.3. Store CSV files in the `data/` directory  
2.4. Document attributes and data structure in `docs/`  

### 3. Machine Learning Baseline

3.1. Review data quality  
3.2. Perform basic data cleaning  
3.3. Split into train/test sets  
3.4. Select an initial algorithm  
3.5. Train the initial model  
3.6. Perform basic model evaluation  
3.7. Export the model for backend use

### 4. Backend 

4.1. Set up a FastAPI application  
4.2. Define the input schema  
4.3. Implement `POST /predict`  
4.4. Integrate initial prediction logic into the backend  
4.5. Return results: `fraud / not_fraud`  
4.6. Testing (Swagger UI)

### 5. Documentation

5.1. Describe the architecture of the first version  
5.2. Provide setup instructions  
5.3. Describe the dataset  
5.4. Describe the ML baseline model  
5.5. Record team workflow and merge process

### 6. Frontend

6.1. Create a React/Vite application  
6.2. Transaction input form  
6.3. API integration with the backend  
6.4. Display prediction results

---

## Beta checkpoint

### 7. Dashboard and Flagging

7.1. Display transaction history  
7.2. Flagged transactions  
7.3. Confirm / reject logic  
7.4. Analytics and results overview

### 8. Database and Authentication

8.1. Database design  
8.2. User and transaction tables  
8.3. Store prediction results  
8.4. User registration and login

### 9. Integration and Finalization

9.1. Integrate frontend, backend, and ML  
9.2. End-to-end testing  
9.3. Final documentation  
9.4. Deployment / Docker

→ [[Pert Chart|PERT]]
