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

1. Account Creation
The system must allow creating new accounts via the /accounts (POST) endpoint, requiring input such as name, currency, and country.
The system validates inputs (e.g., name is a non-null string up to 32 characters, currency is '€' or '$', country is a non-null string).
It generates a 20-character unique account number, sets the balance to 0.0, and defaults the status to "Active."
Response: JSON object with account details and a 201 HTTP status code.
2. Account Retrieval
The system must provide functionality to retrieve account details using the /accounts (GET) endpoint.
It can return all accounts or a specific account using /accounts/{id}.
Validation ensures that the provided ID is an integer.
Output: JSON object containing account details or an error if the account does not exist.
3. Account Update
The system allows updating account details through the /accounts/{id} (PUT) endpoint.
The ID is validated as an integer, and the name is checked as a non-null string up to 32 characters.
If the account exists, the specified fields are updated; otherwise, an error message is returned.
Output: Confirmation message upon successful update.
4. Account Deletion
The system supports deleting accounts through the /accounts/{id} (DELETE) endpoint.
It validates the ID as an integer and verifies if the account exists.
If found, the account is deleted, and a success message is returned; otherwise, an error response is provided.
5. Account Validation
The system ensures that the account ID is an integer, the name is a non-null string of up to 32 characters, and the account number is a unique 20-character string.
Validation occurs during account creation and update.
Output: Error messages are provided for any validation failures.
6. Balance Constraints
The system enforces that the balance is a non-null, non-negative floating-point number, initialized to 0.0 during account creation.
Input values outside this range result in an error response.
Output: Updated balance details if the operation is successful.
7. Account Status Management
The system manages account status through a "status" field (e.g., "Active," "Closed").
Status changes follow predefined business rules.
Output: Updated status is reflected in subsequent API responses.
8. Timestamp Management
The system automatically records a timestamp (created_at) for each new account, reflecting the creation time in UTC.
The timestamp cannot be modified after creation.
Output: The timestamp is included in all account details responses.
9. Frontend and Backend Interaction
The system enables the frontend to interact with the backend through RESTful API calls.
The frontend sends HTTP requests to backend endpoints, which process the requests and return JSON data.
Output: JSON responses from backend API endpoints, handled and displayed by the frontend.
10. Display Accounts Table
The system displays account information (e.g., balance, status, account number) in a tabular format on the frontend.
The frontend retrieves data via API calls and renders it in a table view.
Output: Real-time account data displayed in a structured format.
11. Account Actions on Frontend
The frontend allows users to create, update, and delete accounts through forms and action buttons.
User interactions trigger corresponding backend API calls.
Output: Updated account data is displayed, along with confirmation or error messages.
12. Frontend Input Validation
The frontend validates user inputs before sending requests to the backend, ensuring required fields like name and country are non-null.
If validation fails, the system displays appropriate error messages.
Output: Only validated data is submitted for further processing.
13. Homepage Navigation
The frontend provides navigation from the homepage to the accounts page, allowing users to access account management features.
A button on the homepage redirects users to the accounts page.
Output: Seamless page transitions within the web application.
14. Testing (Unit and Functional)
The system supports unit and functional testing locally using testing frameworks like pytest.
Unit tests verify individual account functions, while functional tests ensure end-to-end account operations work as intended.
Output: Test results, identifying any issues in code functionality.
15. Automated Testing and Building
The system automatically tests and builds both the backend and frontend before deployment.
If tests fail or the build encounters errors, deployment is halted.
Output: Detailed logs for debugging failed tests or build errors.
16. Environment-Specific Configurations
The system manages configurations for different environments (development, UAT, production) using .env files.
Configurations include API URLs, database credentials, and debugging settings.
Output: The appropriate environment settings are loaded during initialization.
17. Deployment via GitHub Actions
The system uses GitHub Actions for continuous integration and deployment (CI/CD).
It defines workflows for development and UAT environments, triggering deployments based on branch rules.
Output: Automated deployment logs for tracking deployment activities.
18. Separate Databases for Environments
The system uses separate databases for development, UAT, and production environments.
Configuration settings ensure each environment accesses its own database.
Output: Data isolation, preventing cross-environment interference.
API URL Switching
19. The frontend automatically switches API URLs based on the environment.
Development environments use local APIs, while UAT and production use cloud-hosted APIs.
Output: API requests are directed to the appropriate server without manual adjustments.
20. Branch Protection
The main branch requires all changes to be merged through a pull request, following branch protection rules.
This ensures that code is reviewed and tested before integration.
Output: Enhanced code quality and stability in the production environment.

## Requirements Traceability Matrix (RTM)

| **Requirement ID** | **Functional Requirement** | **Design Specification** | **Development Task** | **Test Case** |
|--------------------|----------------------------|--------------------------|---------------------|---------------|
| 1                  | Account Creation           | API design for `/accounts` endpoint | Develop POST method for account creation | TC-001: Verify account creation with valid data |
| 2                  | Account Retrieval          | API design for `/accounts` and `/accounts/{id}` endpoints | Develop GET method for account retrieval | TC-002: Verify retrieval of all accounts |
| 3                  | Account Update             | API design for `/accounts/{id}` endpoint | Develop PUT method for account updates | TC-003: Verify updating account details |
| 4                  | Account Deletion           | API design for `/accounts/{id}` endpoint | Develop DELETE method for account deletion | TC-004: Verify deletion of account |
| 5                  | Account Validation         | Input validation rules for account creation/update | Implement validation logic | TC-005: Verify input validation errors |
| 6                  | Balance Constraints        | Business rules for balance management | Implement balance logic | TC-006: Verify balance constraints |
| 7                  | Account Status Management  | Status management logic | Implement status change functionality | TC-007: Verify status updates |
| 8                  | Timestamp Management       | Auto-generation of `created_at` timestamp | Implement timestamp logic | TC-008: Verify creation timestamp |
| 9                  | Frontend-Backend Interaction | API interaction methods | Integrate frontend with API | TC-009: Verify frontend communication with API |
| 10                 | Display Accounts Table     | Table view design in AppAccounts.vue | Develop account display logic | TC-010: Verify account data rendering in table |
| 11                 | Account Actions on Frontend | User interface for create, update, delete actions | Develop UI components | TC-011: Verify UI interactions for account actions |
| 12                 | Frontend Input Validation  | Input validation methods in forms | Implement form validation | TC-012: Verify frontend validation error messages |
| 13                 | Homepage Navigation        | Navigation flow design | Develop navigation logic | TC-013: Verify navigation to accounts page |
| 14                 | Testing (Unit and Functional) | Test strategy document | Write unit and functional tests | TC-014: Verify all unit tests pass |
| 15                 | Automated Testing and Building | CI/CD pipeline configuration | Setup GitHub Actions for testing | TC-015: Verify automated tests before deployment |
| 16                 | Environment Configurations | `.env` file structure | Develop environment-specific config handling | TC-016: Verify correct environment configurations |
| 17                 | Deployment via GitHub Actions | CI/CD workflow design | Implement GitHub Actions workflows | TC-017: Verify successful deployment to UAT |
| 18                 | Separate Databases         | Database configuration for each environment | Setup database connections | TC-018: Verify data isolation between environments |
| 19                 | API URL Switching          | URL switching logic based on environment | Implement API URL management | TC-019: Verify correct API URL usage |
| 20                 | Branch Protection          | Branch protection rules | Configure GitHub branch protection | TC-020: Verify enforcement of branch protection |


### Non-functional requirements

#### Security

1. Enforce HTTPS for Secure Communication
Azure App Service is configured to enforce HTTPS, ensuring data encryption during transmission and disabling insecure HTTP connections across all environments.

2. Database Access Control with Firewall Rules
Azure Database for PostgreSQL is secured with firewall rules to restrict access to specific IP addresses, preventing unauthorized network access.

3. Role-Based Access Control (RBAC)
RBAC is used to manage permissions for Azure resources, allowing only authorized users to access and perform specific actions.

4. Secure Secrets Management with Azure Environment Variables
Sensitive data like database connection strings and API keys are stored using Azure Environment Variables and GitHub Secrets, securely passed to each environment during deployment.

5. Application Insights for Security Monitoring
Application Insights monitors the production environment, providing real-time logging and alerts to detect and address security incidents promptly.

#### Availability and reliability

1. Uptime Requirement
The system must ensure an uptime of 99.9% or higher in the production environment, maximizing application availability and building customer trust.

2. Automatic Failover Mechanism
The system must implement an automatic failover mechanism using Azure Availability Zones, ensuring that if a service or server instance fails, another instance takes over immediately without impacting availability, especially for databases and web services.

3. Auto-Scaling Capability
The system must automatically scale up or down based on traffic load using Azure App Services auto-scaling rules, preventing resource exhaustion and ensuring continuous availability during high-traffic periods.

4. Separate Environments for Testing
The system must maintain distinct environments for development, UAT, and production to ensure reliability by thoroughly testing changes in environments similar to production before release, reducing the risk of downtime from untested changes.

5. Continuous Monitoring and Testing
Azure Application Insights and Azure Monitor alerts will be configured to monitor the health of Azure App Services and PostgreSQL databases. Additionally, frequent testing will occur to ensure the front and back end is running smoothly. 

#### Recoverability

1. Recovery Time Objective 
- The system must be recoverable within a maximum of 1 hour after a failure or disaster, minimizing downtime.
- Recoverability Controls: Use Azure Traffic Manager to redirect traffic to a healthy region and set up automated scaling to ensure quick recovery.

2. Recovery Point Objective
- The system must ensure that no more than 5 minutes of data is lost during a failure.

3. Automated Backups and Retention
-The system must create backups of critical application and database data every 15 minutes to minimize data loss.
-Recoverability Controls: Schedule automated backups of Azure App Service configurations and database snapshots with a 30-day retention policy.

4. Automated Failover and Redundancy
-The system must automatically fail over to a secondary region if the primary region fails, reducing the need for manual intervention.
-Recoverability Controls: Use geo-replication for Azure Database for PostgreSQL and set up redundant Azure App Service instances across multiple regions.

5. Regular Disaster Recovery Testing
- The system must conduct disaster recovery drills every 6 months to ensure the effectiveness of recovery procedures.

#### Business Continuity

1. Essential Service Continuity
   - The system must ensure that critical functions, such as access to customer accounts and transaction processing, remain operational during a disaster.
   - Business Continuity Controls: Host essential services across multiple regions using Azure App Service and configure PostgreSQL to switch to a backup region automatically.
   - Continuity Metric: Critical services must experience no more than 5 minutes of downtime during a disaster.

2. Data Redundancy
   - The system must maintain copies of account data across multiple geographically distributed datacenters to prevent data loss.
   - Business Continuity Controls: Use geo-replication for Azure Database for PostgreSQL and store backups in geographically redundant storage (GRS).
   - Continuity Metric: Ensure that backup data is accessible in case of a regional failure with no more than 5 minutes of data loss.

3. Redundant Systems
   - The system must use redundant systems, including load balancers and failover servers, to reroute traffic automatically to functional components during a failure.
   - Business Continuity Controls: Implement load balancers and set up failover mechanisms using Azure Traffic Manager.
   - Continuity Metric: Failover should occur within 2 minutes, ensuring minimal disruption to users.

4. Disaster Recovery Drills
   - The organization must conduct disaster recovery drills every 6 months to ensure personnel are prepared and the recovery plan is effective.
   - Business Continuity Controls: Simulate failover scenarios for both Azure App Services and PostgreSQL, validating recovery processes against recovery time objectives.
   - Continuity Metric: Recovery procedures must meet the defined RTO of 1 hour during testing.

5. Clear Communication Plan
   - A communication plan must be in place to inform users of service status during a disaster, including ongoing issues and expected recovery times.
   - Business Continuity Controls: Use automated messaging systems integrated with Azure Monitor to notify users of service disruptions.
   - Continuity Metric: Users must be informed of service status within 10 minutes of any significant issue.


#### Cost management

1. Resource Auto-Scaling and Cost Optimization
   - Description: The system automatically scales resources up or down based on real-time demand to avoid over-provisioning and reduce costs.
   - Cost Management Controls:
     - Azure App Service Plan for Linux (B1): Enable auto-scaling rules that increase or decrease instances based on CPU and memory usage to ensure resources are optimized during peak and low-demand periods.
     - Azure PostgreSQL Flexible Server: Configure auto-scaling for database storage and compute to adapt to varying workloads, minimizing resource waste.
   - Cost Metric: Achieve a 20% reduction in costs by ensuring that instances and database resources are only allocated as needed, preventing overuse during low-traffic periods.

2. Cost Monitoring and Alerts
   - Description: The system continuously monitors resource consumption and provide alerts when spending exceeds predefined thresholds, ensuring cost control.
   - Cost Management Controls:
     - Azure Cost Management and Billing: Implement cost monitoring for all environments (development, UAT, production) with alerts set at 80% and 100% of the monthly budget to prevent overspending.
     - Monthly Budget Planning: Set budget limits for Azure App Service and PostgreSQL based on historical data and expected usage, adjusting as necessary each quarter.
   - Cost Metric: Send alerts to the finance team when monthly spending reaches 80% of the allocated budget, allowing for proactive adjustments.

3. Reserved Instance Utilization
   - Description: The system leverages Azure Reserved Instances to reduce costs for predictable workloads in the production environment.
   - Cost Management Controls:
     - Azure App Service: Purchase 1-year or 3-year reserved instances for the production App Service Plan, reducing hourly costs by up to 30%.
     - Azure Database for PostgreSQL: Utilize reserved pricing for compute and storage resources, locking in lower rates for long-term database needs.
   - Cost Metric: Reduce production costs by up to 30% by shifting workloads with stable usage patterns to reserved instance plans.

4. Optimize Storage and Data Retention Policies
   - Description: The system reduces storage costs by implementing efficient data retention policies and utilizing lower-cost storage tiers for less critical data.
   - Cost Management Controls:
     - Azure Blob Storage: Move infrequently accessed logs and backups to the "Cool" or "Archive" storage tiers, significantly reducing storage costs.
     - Azure Database for PostgreSQL: Implement automatic archiving of older transaction data and logs, retaining only necessary data in active storage to minimize costs.
   - Cost Metric: Reduce overall storage costs by 25% through targeted data archiving and tiered storage strategies.

5. Cost Reporting and Forecasting
   - Description: The system generates detailed cost reports and forecasts to provide insights into current spending and predict future expenses.
   - Cost Management Controls:
     - Azure Cost Management: Set up monthly and quarterly cost reports broken down by services (App Service, PostgreSQL, Storage) to identify high-cost areas.
     - Forecasting Models: Use historical usage data to forecast monthly and yearly costs, allowing the team to adjust resource allocation and budget plans.
   - Cost Metric: Maintain forecast accuracy within 95%, enabling the team to plan budgets more effectively and minimize unexpected cost increases.


#### System maintenance and support

1. Regular Software Updates
   - The system schedules regular software updates to apply security patches and performance improvements, minimizing disruptions for users.
   - Maintenance and Support Controls: Schedule updates during off-peak hours, such as weekends or early mornings, to ensure minimal user impact.
   - Maintenance Metric: Ensure all updates are completed within a 2-hour window with no more than 1% of updates requiring manual intervention.

2. Monitoring System
   - The system tracks performance metrics, error logs, and overall system health, enabling quick detection and resolution of issues.
   - Maintenance and Support Controls: Use Azure Monitor and Application Insights to track metrics like response times, error rates, and resource utilization.
   - Maintenance Metric: Detect and alert on any critical issues within 2 minutes, ensuring prompt resolution to maintain uptime.

3. User Support
   - The system provides a dedicated help desk or support ticketing system to address customer inquiries and technical problems promptly.
   - Maintenance and Support Controls: Implement a support ticket system with tiered support levels to ensure that issues are resolved based on priority.
   - Maintenance Metric: Achieve a response time of 15 minutes for critical support requests and resolve 90% of all Level 1 issues on the first contact.

4. Documentation
   - The system maintains and regularly updates documentation for system architecture, APIs, and user procedures to assist developers and users.
   - Maintenance and Support Controls: Store documentation in a centralized, easily accessible repository and update it with every software release.
   - Maintenance Metric: Ensure documentation is updated within 48 hours of a change, providing accurate guidance for users and support staff.

5. Disaster Recovery Plan
   - The system includes a disaster recovery and incident response plan to restore services and maintain data integrity during unexpected outages or failures.
   - Maintenance and Support Controls: Implement automatic backups for databases and application data, and conduct regular disaster recovery drills to test the plan's effectiveness.
   - Maintenance Metric: Achieve a recovery time objective (RTO) of 1 hour and a recovery point objective (RPO) of 5 minutes for critical services.


## Software modelling

### Use Case and Sequential model

Below are three use cases for the IE Bank system, including their corresponding sequence diagrams.

#### Use Case 1: Create Account
| **Use Case Name** | Create Account |
|-------------------|----------------|
| **Summary**       | A user creates a new account. |
| **Basic Flow**    | 
|                   | 1. User clicks on "Create Account." |
|                   | 2. System requests an account name, currency, and account country. |
|                   | 3. User enters the information. |
|                   | 4. System validates that the details follow the required format. |
|                   | 5. The system creates the account with the provided details and generates a unique account number. |
|                   | 6. The account is saved in the database. |
|                   | 7. The system returns the account details, including account number and balance. |
|                   | 8. System registers the user. |
| **Alternative Flows** | 
|                   | - If any required details are missing, the system displays an error message, and the user re-enters the information. |
| **Extension Points** | None. |
| **Preconditions** | The system is operational and connected to the database. |
| **Postconditions** | A new account is created and stored in the database, with details like ID, name, account number, balance, and status returned. |
| **Business Rules** | - The account must be associated with a valid currency. <br/> - The country must be a valid entry, as determined by system validation. |
| **API Endpoint**  | `POST /accounts` |

**Sequence Diagram: Create Account**
<img width="400" alt="Screenshot 2024-10-15 at 11 32 38 PM" src="https://github.com/user-attachments/assets/10ea2edf-db08-4c36-92f8-a0cb09ffbcb2">


---

#### Use Case 2: Delete Account
| **Use Case Name** | Delete Account |
|-------------------|----------------|
| **Summary**       | The user requests to delete an existing bank account. |
| **Basic Flow**    | 
|                   | 1. The user selects "Delete Account." |
|                   | 2. The system prompts the user for the account ID. |
|                   | 3. The user provides the account ID. |
|                   | 4. The system locates the account and deletes it from the database. |
|                   | 5. The system confirms the deletion of the account. |
| **Alternative Flows** | 
|                   | - If the account ID is invalid or not found, the system displays an error message, and the user re-enters the correct account ID. |
| **Extension Points** | None. |
| **Preconditions** | The account must exist, and the system must be operational. |
| **Postconditions** | The account is permanently removed from the database. The system returns the deleted account details as confirmation. |
| **Business Rules** | - The account must exist before it can be deleted. <br/> - Only active accounts can be deleted. |
| **API Endpoint**  | `DELETE /accounts/{id}` |

**Sequence Diagram: Delete Account**
<img width="417" alt="Screenshot 2024-10-15 at 11 33 00 PM" src="https://github.com/user-attachments/assets/602791d3-552d-4dd3-a3fb-0308089e761c">


---

#### Use Case 3: Update Account
| **Use Case Name** | Update Account |
|-------------------|----------------|
| **Summary**       | The user requests to update an existing bank account by modifying its name. |
| **Basic Flow**    | 
|                   | 1. The user selects "Update Account." |
|                   | 2. The system requests the account ID and the new account name. |
|                   | 3. The user provides the required details. |
|                   | 4. The system validates the new details. |
|                   | 5. The system updates the account information in the database. |
|                   | 6. The system returns the updated account details, including ID, name, and account number. |
| **Alternative Flows** | 
|                   | - If required fields are missing or invalid, the system displays an error message, and the user re-enters the information. |
| **Extension Points** | None. |
| **Preconditions** | The account must exist in the system, and the database must be accessible. |
| **Postconditions** | The account details are updated in the database, and the updated information is returned to the user. |
| **Business Rules** | - The account must exist before it can be updated. <br/> - The new account details must be valid according to the system’s rules. |
| **API Endpoint**  | `PUT /accounts/{id}` |

**Sequence Diagram: Update Account**

<img width="405" alt="Screenshot 2024-10-15 at 11 33 19 PM" src="https://github.com/user-attachments/assets/94526c0d-f4ec-495a-b8a0-084804862dbf">

### Entity relationship diagram
<img width="296" alt="Screenshot 2024-10-15 at 11 33 39 PM" src="https://github.com/user-attachments/assets/0f15b393-a4f0-49f5-93a6-ef6e592c4027">



### Data flow diagram

<img width="660" alt="Screenshot 2024-10-15 at 11 33 55 PM" src="https://github.com/user-attachments/assets/cfeff072-520e-4dd2-a7a3-6a67618514b4">

## Design

### Infrastructure Architecture design

<img width="791" alt="Screenshot 2024-10-15 at 10 45 49 PM" src="https://github.com/user-attachments/assets/d2072638-0a8d-4c49-823c-cdef76f92cdf">

### Architecture Overview

This diagram outlines the architecture of the IE Bank application across both development (DEV) and User Acceptance Testing (UAT) environments, utilizing GitHub, Azure resources, and identity management components. Below is a description of each component:

#### 1. GitHub (IE-BCSAI-2024)
   - Contains three repositories: 
     - `ie-bank-fe` (frontend), `ie-bank-be` (backend), and `ie-bank-infra` (infrastructure).
     - Each repository uses **secrets** named `AZURE_CREDENTIALS` to securely store and access the credentials required to interact with Azure services.

#### 2. Resource Groups (IEBANK-DEV & IEBANK-UAT)
   - Each environment (DEV and UAT) has a corresponding **resource group** in the Azure subscription `Azure Simple IE Instituto de Empresa, S.L.`. 
   - Resource groups contain all the resources required for each environment.

#### 3. App Service Plans (`makiwarner-asp-dev` & `makiwarner-asp-uat`)
   - App Service Plans define the compute resources for the **App Services** (frontend and backend) in each environment.
   - DEV environment includes `makiwarner-fe-dev` and `makiwarner-be-dev` for the frontend and backend services.
   - UAT environment includes `makiwarner-fe-uat` and `makiwarner-be-uat` for the frontend and backend services.

#### 4. PostgreSQL Flexible Server
   - Each environment has its own **PostgreSQL database**:
     - `makiwarner-dbsrv-dev` for DEV, containing the database `makiwarner-fe-dev`.
     - `makiwarner-dbsrv-uat` for UAT, containing the database `makiwarner-fe-uat`.
   - These databases store account and application data, with flexibility for scaling and performance adjustments.

#### 5. Azure Identity Management (Entra ID Tenant)
   - Managed within the **IE Instituto de Empresa, S.L.** tenant.
   - Users and service principals are assigned specific roles:
     - **Service Principal (`BCSAI-DEVOPS-STUDENTS-B-DEV`)**: Manages access to resources for automation and integration tasks.
     - **Group (`BCSAI-DEVOPS-STUDENTS-B-DEV`)**: Provides access management for users working with the development and UAT environments.
  

#### 6. Secrets and Access Control
   - **Secrets** stored in GitHub repositories (`AZURE_CREDENTIALS`) are used to authenticate and access Azure resources securely during deployments and updates.
   - The **Service Principal** and **Group** facilitate secure communication and operations between GitHub actions and Azure, automating deployment and resource management.

This setup ensures that the development and UAT environments are isolated, while enabling efficient deployment, monitoring, and access control using Azure’s cloud services and GitHub for version control and automation.



### GUI mockups

User Interface Structure: 

<img width="782" alt="Screenshot 2024-10-15 at 10 52 54 PM" src="https://github.com/user-attachments/assets/ec1abdf6-40b3-474c-a991-f03fc9adad70">

Upon entering the application, users will be greeted with a "Welcome" page with an inviting green button that states "Go to accounts page." Upon clicking the button, they are redirected to the Accounts page where they have another inviting button to "Create Account."

<img width="784" alt="Screenshot 2024-10-15 at 10 54 55 PM" src="https://github.com/user-attachments/assets/3e65f63e-ab04-4926-a5f3-b5569aef1b3b">

When they click this, they are prompted with an input space to enter "Account Name," "Currency," and the new addition, "country."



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
