## Introduction

### General System Description

**Purpose**:
The IE Bank Corp bank account management system upgrade is being developed to improve the functionality, usability, and overall performance of the current platform. The upgrade aims to address existing technical debt, add new features requested by business analysts, and ensure the system is ready for deployment into production after thorough testing. 

**Important Features and Capabilities**:
A home page will be added with a button to access the Accounts page, and a "country" field will be added to the bank account creation form. The system will undergo thorough testing through unit and functional tests to ensure reliability. GitHub Flow will be implemented as the branching strategy to ensure effective development and deployment processes. The project includes setting up a User Acceptance Testing (UAT) environment that mirrors production, allowing for pre-release testing. The backend will handle business logic, while the frontend will provide a user-friendly interface. A PostgreSQL database will store account data, including the new "country" field. 

**End Goal**:
The goal of the software upgrade is to enhance user experience by introducing a more user-friendly interface and to comply with updated business requirements, particularly regarding account country data. The system will also undergo testing in a UAT environment to identify and resolve issues before the production launch. Another goal is to address technical debt, ensuring future scalability and maintainability of the system.

**Decision to Develop This Software**:
The decision to upgrade the existing system rather than replacing it was made to leverage the current infrastructure while meeting new business requirements. The addition of the "country" field and deployment to a UAT environment addresses functionality and compliance needs. Given the need for a secure, efficient, and scalable solution, this upgrade approach allows the system to meet immediate business objectives without requiring a complete overhaul.


### System Context

The IE Bank Corp account management system is a web-based application for managing customer bank accounts, hosted on Azure for scalability and reliability. It integrates with existing banking infrastructure and uses Azure App Services and PostgreSQL. The system will first be deployed in a User Acceptance Testing (UAT) environment to ensure stability before production release. 


The system comprises three main components: the Frontend, Backend, and Database.

- Frontend: Built with Vue.js, it provides the user interface and manages user interactions, displaying account data and handling account operations. It communicates with the backend via RESTful APIs, sending requests (GET, POST, PUT, DELETE) and processing JSON responses, which the frontend displays to the user. The frontend adapts to different environments (development, UAT, production).
- Backend: Developed using Python and Flask, it handles the application's business logic, including account creation, deletion, updates, and retrieval. It processes API requests from the frontend and interacts with the PostgreSQL database (or SQLite for local development). 
- Database: A PostgreSQL database stores user account information (e.g., ID, name, account number, balance, currency, status, created_at, country) in a relational format, ensuring data consistency and durability.

**Dependencies**:
- Cloud Platform: Hosted on Azure using App Services and PostgreSQL.
- Database: Manages account data, including the new "country" field.
- Frameworks: Frontend and backend interact through RESTful APIs, with Flask backend logic.
- Testing: Uses pytest for unit and functional testing.
**Expected Number of Users**: initial estimate of 50-200 concurrent users.

### Assumptions

1. Availability of Cloud Platform: Microsoft Azure will remain available and stable throughout the development, testing, and deployment phases.
2. Technological Compatibility: The current frontend and backend frameworks (Flask and Node.js) will continue to have successful build and deployment, ensuring smooth integration with Azure services.
3. Availability of Testing Tools: Tools for unit testing and functional testing (Pytest) will be available and properly configured throughout development.
4. No Major Changes in Business Processes: The current version of the bank account management system (deployed in UAT) is fully functional and available for development and testing.
Competent development team: The development team will have access to Github and use proper branching and merging approach before deploying to the UAT environment.

### Constraints

1. Schedule: The project must meet a strict timeline, scheduled for delivery on October 15.
2. Budget: The project has a limited budget, restricting the use of additional tools and advanced cloud services beyond the essentials provided by Microsoft Azure. The resources deployed in the Dev environment will be removed daily for financial saving.
3. Preferred Software Programming Languages: for backend Python, for frontend components are created with Vue.js, but other files are coded in Python as well. 
4. Required Development Tools: The project is constrained to using specific development tools, including GitHub for version control, PostgreSQL for the database, Pytest for testing, and Azure for cloud deployment.


## Software Requirements
### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

1. Local environment

This is the initial environment where code is built, tested, and debugged. All changes are validated here before being pushed to shared environments. 

- Components: 
  - Source code (cloned from julioad09)
  - Local PostgreSQL database (whose schema mirrors the production PostgreSQL DB)
  - Vue.js frontend service run on local host
  - Flask backend service run on local host
  - Tools (Version control (Git) and IDE (VSCode)
  - Unit testing framework (Pytest)

2. Cloud development environment

This environment simulates production, created to ensure feature validation before being given to users.

- Components:
  - Azure web app: The frontend and backend applications are hosted on Azure’s Web App service. This ensures that the system runs in a cloud environment similar to production.
  - PostgreSQL Database (Cloud Instance): A PostgreSQL database hosted in Azure is connected to the backend, ensuring proper data handling and storage.
  - CI/CD Pipeline: The system is continuously integrated and deployed using GitHub Actions. Artifacts are built and deployed automatically to this environment when changes are pushed to the dev branch.
  - Node.js and Python Environments: Cloud services are configured to run the required versions of Node.js and Python for the frontend and backend, respectively.
 

3. User acceptance test environment

This is the final, production-like environment where final testing is done. In a realistic scenario, this occurs from both the developers and non developers. This environment is used to validate that the system meets the requirements and functions as expected in a real-world scenario before the changes are pushed to production.
- Components:
  - Azure Web App (UAT Instance): The UAT environment hosts a separate instance of the frontend and backend applications on Azure. This mirrors the production setup, allowing stakeholders to interact with the system in a live, yet isolated, environment.
  - PostgreSQL Database (UAT Instance): A separate cloud PostgreSQL instance is connected to the UAT environment. This database contains a snapshot of production data (or sample data) to simulate real usage scenarios.
  - CI/CD Pipeline (UAT): Changes that are merged into the main branch trigger the UAT deployment process via GitHub Actions. Artifacts are deployed to the UAT environment for final testing.

### Release strategy

1. Branching Strategy Overview

The project follows a Git Feature Workflow, designed to ensure code stability, organization, and ease of development.
This branching strategy includes three primary branches: main, dev, and UAT branch.

2. Main Branch (main)

Purpose: The main branch is the stable branch that holds the final version of the code. It should only contain production-ready code.

Protection Rules:
No direct commits are allowed to main. All changes must be merged via pull requests from the dev branch.
Deletions and force pushes to main are restricted to maintain code integrity.

3. Development Branch (dev)

Purpose: The dev branch is used for integrating new features and changes before they are merged into main. It acts as a testing ground for work that is near completion. Since this is a solo project, I will not require a pull request to push to the dev branch.

Workflow:
New features or bug fixes are first developed in feature branches.
Once a feature is complete, it is merged into the dev branch.
When all features for a release are stable, the dev branch is merged into main through a final pull request.

4. UAT Branch (UAT)

Purpose: After I have a functional dev environment, I will create this branch to implement everything in the UAT environment. 
Once the UAT branch is complete and tested, the UAT branch is merged into main.

5. Branch Protection Rules

Main Branch: Protected from direct commits, deletions, and force pushes. ALL changes must go through pull requests from dev.
Dev Branch: Not heavily protected, tested code is merged into it for further testing.
Pull Requests: Required for merging only into the main branch to ensure proper version control and prevent errors in the codebase.

## Software Quality Assurance (SQA) requirements

### Test Plan

#### Scope of Testing
The test plan covers both **unit tests** and **functional tests** for the backend API. Each API route is tested to ensure that it handles valid and invalid inputs correctly. Model-level validation is also performed to ensure the functions and data conform to the expected results.

#### Testing Approach
The system will undergo the following types of tests:

- **Unit Tests**: Validate individual components, such as the `Account` model, by testing various input conditions, including edge cases like empty or invalid fields.
- **Functional Tests**: Test the full behavior of the API routes, including creation, update, deletion, and retrieval of resources.

#### Unit Tests

| **Test Name**                        | **Description**                                                                 | **Expected Result**                           |
|--------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------|
| `test_create_account`                | Validates the creation of a new account with valid fields.                      | Account created with valid fields.           |
| `test_create_account_empty_name`     | Tests creation with an empty `name` field.                                      | `ValueError` is raised for an empty `name`.  |
| `test_create_account_missing_country`| Tests creation with a missing `country` field.                                  | `ValueError` is raised for missing `country`.

#### Functional Tests

| **Test Name**                        | **Description**                                                                 | **Expected Result**                           |
|--------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------|
| `test_get_accounts`                  | Tests fetching the list of accounts.                                            | Returns 200 and a list of accounts.          |
| `test_create_account`                | Tests account creation via a POST request.                                      | Returns 200 and the newly created account.   |
| `test_update_account`                | Tests updating an existing account via a PUT request.                           | Returns 200 and the updated account.         |
| `test_delete_account`                | Tests deleting an account via a DELETE request.                                 | Returns 200 and removes the account.         |
| `test_dummy_wrong_path`              | Tests an invalid API route.                                                     | Returns 404 for an invalid route.            |

#### Test Data

- **Valid Data**:
  - `name`: `"John Doe"`
  - `currency`: `"€"`
  - `country`: `"Spain"`

- **Invalid Data**:
  - `name`: `""` (Empty name)
  - `currency`: `"@"` (Invalid currency symbol)
  - `country`: `None` (Missing country)
