# Software Requirements Specifications (SRS) for IE Bank Corp's Bank Account Management System

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to provide a detailed description of the software requirements and specifications for the Bank Account Management System of IE Bank Corp. This SRS will serve as a foundational reference for all stakeholders, including developers, testers, project managers, and business analysts, ensuring that all functional and non-functional requirements are clearly defined, understood, and adhered to.

### 1.2 Scope
The Bank Account Management System is envisioned as an end-to-end solution to facilitate efficient and secure bank account operations for IE Bank Corp's customers. It comprises a frontend web application for user interactions, a robust backend system for processing and data management, and a dedicated infrastructure for optimal performance and scalability. This document covers the requirements and specifications for the entire system, including user interfaces, system functionalities, performance metrics, and deployment strategies.

### 1.3 Definitions, Acronyms, and Abbreviations
- **IE Bank Corp**: The financial institution for which the Bank Account Management System is being developed.
- **UAT**: User Acceptance Testing, a phase where the software is tested in a real-world scenario by the intended audience.
- **Azure**: A cloud computing service created by Microsoft for building, testing, deploying, and managing applications and services.
- **Bicep**: A domain-specific language for deploying Azure resources declaratively.
- **Flask**: A micro web framework written in Python.
- **Vue.js**: A progressive JavaScript framework used for building user interfaces.
- **SRS**: Software Requirements Specification, a comprehensive description of the intended purpose and environment for software.

### 1.4 References
- [IE Bank Corp Backend Repository](https://github.com/tatosf/ie-bank-be)
- [IE Bank Corp Frontend Repository](https://github.com/tatosf/ie-bank-fe)
- [IE Bank Corp Infrastructure Repository](https://github.com/tatosf/ie-bank-infra)
- [Azure Documentation](https://docs.microsoft.com/en-us/azure/)
- [Flask Official Documentation](https://flask.palletsprojects.com/en/2.2.x/)
- [Vue.js Official Documentation](https://vuejs.org/)

## 2. Constraints

### 2.1 Technical Constraints
- **Platform Compatibility**: The frontend of the Bank Account Management System, developed using Vue.js, must be compatible across all major web browsers, including Google Chrome, Mozilla Firefox, Safari, and Microsoft Edge.
  
- **Backend Dependencies**: The backend system relies on specific versions of technologies such as Python 3.11.5, Flask 2.2.2, and SQLAlchemy 1.4.41. Any updates or changes to these versions might affect the functionality of the system.

- **Database Compatibility**: The system's backend utilizes PostgreSQL and SQLite databases. Migrations or changes to a different database system would require extensive refactoring.

- **Cloud Services**: The infrastructure of the application is designed to be deployed on Microsoft's Azure platform. Utilizing a different cloud provider might necessitate adjustments to the infrastructure code.

## 3. General System Description

### 3.1 System
The Bank Account Management System for IE Bank Corp is an integrated web-based application designed to streamline the process of bank account operations for its customers. At its core, the system allows users to manage their accounts, view transaction histories, and perform various banking-related tasks seamlessly. The system comprises three main components: the frontend user interface, the backend processing unit, and the dedicated infrastructure on which the application resides.

### 3.2 System Architecture Design
- **Frontend**: Developed using Vue.js, the frontend is responsible for user interactions, displaying information, and providing a seamless user experience. It communicates with the backend through well-defined APIs to fetch or send data.

- **Backend**: Built using Python and Flask, the backend is the heart of the system. It processes user requests, manages data with the PostgreSQL and SQLite databases, and ensures secure and efficient operations.

- **Infrastructure**: Leveraging Microsoft's Azure platform, the infrastructure ensures the application's availability, scalability, and performance. Bicep scripts define the necessary resources such as servers, databases, and networking components.

### 3.3 Release Strategy & Environments Design
- **Development Environment**: A sandboxed environment where developers can freely code, test, and iterate. This environment is isolated from the production data and is primarily used for feature development and bug fixes.

- **User Acceptance Testing (UAT) Environment**: Mirroring the production environment, UAT is where business analysts and stakeholders test new features or changes. It's a pre-production environment that ensures everything works as expected before it reaches the end-users.

- **Production Environment**: The live environment accessible by the end-users. Features deployed here have passed through the development and UAT phases and are deemed ready for general use.

- **Release Strategy**: Utilizing the GitHub flow as the branch-based workflow strategy, the code goes through rigorous checks, tests, and reviews before it's merged into the main branch and deployed. Continuous Integration (CI) and Continuous Deployment (CD) pipelines are set up to automate testing, building, and deployment processes, ensuring code quality and faster release cycles.

## 4. Functional Requirements

### 4.1 User Interface

#### 4.1.1 Home Page
- **Requirement**: When users navigate to the root URL of the website, they must be presented with a home page that offers an overview of the bank's services and a login option.

### 4.2 Account Management

#### 4.2.1 Account Creation
- **Requirement**: Users should be able to create a new bank account.
  - The system must capture and store details such as account holder's name, account type, initial deposit, and the new field: country.

#### 4.2.2 Account Viewing
- **Requirement**: Users should be able to view details of their existing accounts.
  - The details must include the account holder's name, account number, balance, account type, and country.

#### 4.2.3 Account Modification
- **Requirement**: Users should be able to modify certain details of their existing accounts.
  - This includes updating the "country" field as required.

### 4.3 Transactions

#### 4.3.1 Deposit
- **Requirement**: Users should be able to deposit money into their accounts.
  - The system must update the account balance after a successful deposit.

#### 4.3.2 Withdrawal
- **Requirement**: Users should be able to withdraw money from their accounts.
  - The system must check for sufficient balance before allowing the withdrawal.
  - The system must update the account balance after a successful withdrawal.

#### 4.3.3 Transfer
- **Requirement**: Users should be able to transfer money between their accounts or to another user's account.
  - The system must check for sufficient balance in the source account before allowing the transfer.
  - The system must update the account balances of both the source and destination accounts after a successful transfer.

### 4.4 User Management

#### 4.4.1 User Registration
- **Requirement**: New users should be able to register for an account with the bank's web application.
  - The system must capture details like name, email, password, and other relevant personal information.

#### 4.4.2 User Login
- **Requirement**: Registered users should be able to log into the system using their email and password.
  - The system must securely authenticate the user's credentials before granting access.

#### 4.4.3 User Profile Management
- **Requirement**: Users should be able to view and modify their profile details.
  - This includes changing their password, updating contact details, and other personal information.

## 5. Interface Requirements

### 5.1 User Interfaces

#### 5.1.1 Home Page Interface
- **Requirement**: The home page must be intuitive and user-friendly, offering clear navigation options to other sections of the application.

#### 5.1.2 Account Dashboard
- **Requirement**: Once logged in, users should be presented with a dashboard showing an overview of their accounts, recent transactions, and quick action buttons.

#### 5.1.3 Transaction Interface
- **Requirement**: There should be dedicated interfaces for deposit, withdrawal, and transfer actions. These interfaces should offer input validation and feedback mechanisms to guide the user.

#### 5.1.4 User Profile Interface
- **Requirement**: Users should have a separate section where they can view and update their personal details.

### 5.2 Software Interfaces

#### 5.2.1 Backend API
- **Requirement**: The backend should expose RESTful API endpoints to support CRUD operations for accounts, transactions, and user management. 
  - These endpoints should support standard HTTP methods like GET, POST, PUT, and DELETE.

#### 5.2.2 Database Interface
- **Requirement**: The backend system should have a well-defined interface to interact with the database (PostgreSQL and SQLite). 
  - This includes operations for data retrieval, insertion, update, and deletion.

### 5.3 Hardware Interfaces

#### 5.3.1 Server Interaction
- **Requirement**: The application should be optimized for interactions with cloud servers on the Azure platform. This includes effective utilization of server resources and efficient handling of server requests.

#### 5.3.2 Device Compatibility
- **Requirement**: While primarily a web application, the system's interface should be responsive and compatible with various devices, including desktops, laptops, tablets, and smartphones.

## 6. Non-functional Requirements

### 6.1 System Maintenance and Support

#### 6.1.1 Maintenance
- **Requirement**: Regular maintenance of the system should be scheduled during off-peak hours to minimize disruptions to users. This includes software updates, security patches, and any necessary database migrations.

#### 6.1.2 Support
- **Requirement**: Users should have access to a dedicated support team for any issues, queries, or feedback related to the application. This can be through a built-in chat support, email, or phone hotline.

- **Requirement**: A comprehensive documentation should be available to guide users on different features of the system. This can be in the form of FAQs, user manuals, and video tutorials.

## 7. Software Modelling

### 7.1 Use Case and Sequential Model

#### 7.1.1 Use Case Model
The use case model visually represents the interactions between the system and its users. Some potential use cases include:
- User registration
- User login
- Create bank account
- Deposit money
- Withdraw money
- Transfer money
- View account details

**Note**: Ideally, here you'd include a Use Case Diagram showing actors (like "User", "Bank Admin") and the interactions mentioned above.

#### 7.1.2 Sequential Model
This model depicts the sequence of interactions in a given scenario. For instance, for the "Transfer Money" scenario:
1. User selects "Transfer Money".
2. System prompts user to select source account and enter destination account details.
3. User submits the details.
4. System validates the details and confirms sufficient balance.
5. System transfers money and provides a transaction receipt.

**Note**: A Sequence Diagram would be ideal here, showing objects/participants like "User", "Frontend", "Backend", and "Database", and the sequence of interactions among them.

### 7.2 Class Model
This model represents the main objects or classes within the system and their relationships.

Some potential classes:
- User
  - Attributes: UserID, Name, Email, Password
  - Methods: Register(), Login(), UpdateProfile()

- Account
  - Attributes: AccountID, UserID (foreign key), Balance, AccountType, Country
  - Methods: CreateAccount(), Deposit(), Withdraw(), Transfer()

### 7.3 Database Modelling
This model defines the structure of the database, including tables, columns, and relationships.
Potential tables:

- **Users Table**: Columns might include UserID (Primary Key), Name, Email, EncryptedPassword.
- **Accounts Table**: Columns could be AccountID (Primary Key), UserID (Foreign Key), Balance, AccountType, Country.

## 8. Software Quality Assurance (SQA) Requirements

Ensuring the quality of software is paramount, especially for applications like a bank account management system that deal with sensitive user data and financial transactions. This section outlines the quality assurance measures and the associated test plan for the system.

### 8.1 Quality Assurance Measures

- **Code Review**: Before merging any new code changes to the main branch, a thorough code review process should be in place. This ensures that code adheres to coding standards and doesn't introduce new bugs.
  
- **Automated Testing**: Implementing a suite of automated tests that run whenever changes are made helps in early detection of defects.
  
- **Performance Testing**: Regular performance tests should ensure that the system can handle the expected load and remains responsive.

- **Security Audits**: Given the sensitive nature of financial data, regular security audits and penetration tests should be conducted to identify and address vulnerabilities.

- **Continuous Integration and Continuous Deployment (CI/CD)**: A CI/CD pipeline ensures that code is continuously tested and can be deployed seamlessly.

### 8.2 Test Plan

#### 8.2.1 Unit Tests
- **Objective**: To test individual units or components of the software in isolation.
- **Tools**: Depending on the tech stack, tools like `pytest` for Python and `Jest` for JavaScript can be used.
- **Scenarios**: 
  - Test the creation of a new bank account.
  - Test deposit and withdrawal operations.
  - Test money transfer between accounts.

#### 8.2.2 Functional Tests
- **Objective**: To test complete functionality of some application areas.
- **Tools**: Selenium, Cypress or similar tools.
- **Scenarios**:
  - Test user registration and login flow.
  - Test the complete process of creating an account, depositing money, withdrawing, and transferring.

#### 8.2.3 Integration Tests
- **Objective**: To test the interactions between different components of the system.
- **Tools**: Postman, SoapUI or similar tools for API testing.
- **Scenarios**:
  - Test the integration between the frontend and backend systems.
  - Test the integration between the backend system and the database.

#### 8.2.4 Performance and Load Tests
- **Objective**: To ensure the system works under the load of many users.
- **Tools**: JMeter, LoadRunner.
- **Scenarios**:
  - Simulate the load of 100, 500, 1000 users concurrently accessing the system.

#### 8.2.5 Security Tests
- **Objective**: To identify vulnerabilities in the system.
- **Tools**: OWASP ZAP, Burp Suite.
- **Scenarios**:
  - Test against common vulnerabilities like SQL injection, Cross Site Scripting, CSRF.

#### 8.2.6 User Acceptance Testing (UAT)
- **Objective**: To ensure the system meets the requirements and is ready for release.
- **Method**: Manual testing by a dedicated team or selected end-users.
- **Scenarios**:
  - Perform end-to-end testing of all major workflows in the system.

