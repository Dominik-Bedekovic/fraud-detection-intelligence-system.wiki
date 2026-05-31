# Introduction

This document defines the software requirements for the frontend component of the Fraud Detection Intelligence System (FDIS).

The purpose of this specification is to provide a clear understanding of the frontend system for users, developers, and future maintenance.

---

# 1. Product Perspective

The frontend is a client-side component of the Fraud Detection Intelligence System (FDIS).

It provides a user interface that enables interaction between the user and the backend system.

## 1.1 Interfaces

- **User interface:** Web browser  
- **System interface:** Communication with backend API via `/predict`  
- **Communication interface:** HTTP/HTTPS requests using JSON format (requests and responses)  
- **Hardware:** Standard personal computer or laptop  
- **Memory usage:** Minimal, managed by the browser environment  

## 1.2 Execution Environment

- Runs in a web browser  
- Requires the backend server to be active  
- Requires local or remote network connectivity  

---

# 2. Product Functions

The frontend provides the following functions:

- User registration
- User authentication (login/logout)
- Role-based access control
- Manual transaction submission
- Batch transaction upload (.csv)
- Fraud prediction requests
- Displaying prediction results
- Transaction history viewing
- Dashboard visualization and analytics
- Viewing flagged transactions
- User profile management
- Administrative user management
- Viewing individual user transaction histories
- Navigation between application modules 

---

# 3. User Characteristics

Users of the system are expected to have:

- Basic computer literacy  
- Ability to use a web browser  
- No programming or technical knowledge required  

---

# 4. Use Case Diagram

This diagram shows the main functionalities available to the user in the frontend system, including entering transaction data, uploading batch files, and viewing fraud prediction results.

<br><br>

![Use Case Diagram](diagrams/use-case-diagram.png)

---

# 5. Sequence Diagram

This diagram illustrates the flow of a prediction request from the user through the frontend, backend and machine learning model, and the return of either a prediction result or an error response.

<br><br>

<img width="661" height="321" alt="frontend-sequence-diagram drawio" sr# Introduction

This document defines the software requirements for the frontend component of the Fraud Detection Intelligence System (FDIS).

The purpose of this specification is to provide a clear understanding of the frontend system for users, developers, and future maintenance.

---

# 1. Product Perspective

The frontend is a client-side component of the Fraud Detection Intelligence System (FDIS).

It provides a user interface that enables interaction between the user and the backend system.

## 1.1 Interfaces

- **User interface:** Web browser  
- **System interface:** Communication with backend API via `/predict`  
- **Communication interface:** HTTP/HTTPS requests using JSON format (requests and responses)  
- **Hardware:** Standard personal computer or laptop  
- **Memory usage:** Minimal, managed by the browser environment  

## 1.2 Execution Environment

- Runs in a web browser  
- Requires the backend server to be active  
- Requires local or remote network connectivity  

---

# 2. Product Functions

The frontend provides the following functions:

- User registration
- User authentication (login/logout)
- Role-based access control
- Manual transaction submission
- Batch transaction upload (.csv)
- Fraud prediction requests
- Displaying prediction results
- Transaction history viewing
- Dashboard visualization and analytics
- Viewing flagged transactions
- User profile management
- Administrative user management
- Viewing individual user transaction histories
- Navigation between application modules 

---

# 3. User Characteristics

Users of the system are expected to have:

- Basic computer literacy  
- Ability to use a web browser  
- No programming or technical knowledge required  

---

# 4. Use Case Diagram

This diagram shows the main functionalities available to the user in the frontend system, including entering transaction data, uploading batch files, and viewing fraud prediction results.

<br><br>

![Use Case Diagram](diagrams/use-case-diagram.svg)

---

# 5. Sequence Diagram

This diagram illustrates the flow of a prediction request from the user through the frontend, backend and machine learning model, and the return of either a prediction result or an error response.

<br><br>

<img width="661" height="321" alt="frontend-sequence-diagram drawio" src="https://github.com/user-attachments/assets/44530dee-9a8e-4370-8d06-cf66c44540d7" />

---

# 6. Constraints

- The frontend depends on the backend API for functionality  
- Must be compatible with modern web browsers  
- Performance is limited by browser capabilities and network latency  
- Input validation and security must be handled to prevent invalid or malicious data  
- Protected routes require authentication
- Administrative functionality requires administrator privileges
- User data must only be accessible to authorized users

---

# 7. Assumptions and Dependencies

The system assumes the following:

- Backend server is running and accessible  
- API endpoint `/predict` is available and functioning correctly  
- Input data follows the required backend format  
- Users have access to a local or remote network  
- Authentication services are operational
- Database services are available
- User roles are correctly configured

---

# 8. Apportioning of Requirements

The following features may be added in future versions:

- Improved UI/UX design  
- Improved error handling and validation  
- Enhanced security mechanisms  
- Real-time fraud monitoring
- Email notifications
- Advanced analytics
- Multi-factor authentication
- Audit logging
- Exporting reportsc="https://github.com/user-attachments/assets/44530dee-9a8e-4370-8d06-cf66c44540d7" />

---

# 6. Constraints

- The frontend depends on the backend API for functionality  
- Must be compatible with modern web browsers  
- Performance is limited by browser capabilities and network latency  
- Input validation and security must be handled to prevent invalid or malicious data  
- Protected routes require authentication
- Administrative functionality requires administrator privileges
- User data must only be accessible to authorized users

---

# 7. Assumptions and Dependencies

The system assumes the following:

- Backend server is running and accessible  
- API endpoint `/predict` is available and functioning correctly  
- Input data follows the required backend format  
- Users have access to a local or remote network  
- Authentication services are operational
- Database services are available
- User roles are correctly configured

---

# 8. Apportioning of Requirements

The following features may be added in future versions:

- Improved UI/UX design  
- Improved error handling and validation  
- Enhanced security mechanisms  
- Real-time fraud monitoring
- Email notifications
- Advanced analytics
- Multi-factor authentication
- Audit logging
- Exporting reports