## Introduction
### General System Description
This is application is designed to store and manage bank accounts from IE University Bank. It is managed by three modules: a frontend, a backend, and an infrastructure module, all of them being hosted through GitHub and Microsoft Azure. Additionally, this project uses a PostgreSQL database and a backend Python app made with Flask which connects to the frontend built with vue.js.

### System Context
The three mentioned modules will be deployed using GitHub workflows, later combining in an Azure cloud environment, becoming available to be accessed by users.

### Assumptions
- Microsoft Azure will have all the hardware required for continuously hosting this application.
- Users will access the application through an internet connection while using standard modern browsers such as Edge, Chrome, or Firefox.
- Future updates will be deployed through GitHub and later automatically uploaded to Azure when they are deemed stable and presentable.

### Constraints
- The application must be built and maintained with technologies fully adopted by IE University.
- Certain sensitive variable values must be stored within GitHub secrets.
- Deployments must be made using GitHub workflows and Azure.

## Software Requirements
### Functional Requirements
1. The website must show the Home page at the root URL.
2. The Home page must have a button that will let the user navigate to the Accounts page.
3. The Accounts page must have a button that will let the user return to the Home page.
4. Through the use of buttons and forms, the user should be able to create new accounts and specify a name, currency type, and country for the account.
5. The Accounts page must contain a button that allows the user to modify accounts' names, as well as another button to delete the accounts.
6. The frontend must always be able to connect to the backend for the purpose of creating, editing, and deleting accounts.
7. The backend must be able to send and receive JSON data.
8. The system must be able to execute test cases during deployment.
9. All application modules should support GitHub workflows and deployment to Azure, as well as monitoring through Azure.

### Non-Functional Requirements
#### Security
1. Data must travel encrypted using HTTPS.
2. The account system must integrate a verification system for account management.
3. GitHub branch protection rules must be respected in order to avoid deployment issues.
4. Accounts database must be secured from external bad actors.

#### Availability and Reliability
1. The application must be accessible through an internet connection from regions where IE Bank operates.
2. Minor outages should be restored urgently within minutes.
3. Large destructive outages should be restored within less than 12 hours.
4. Customers must receive notice of scheduled system downtime 14 and 7 days before maintenance periods.

#### Recoverability
1. Data must be regularly backed up every day in case of a system compromise or failure.
2. The system should be periodically tested for data recoverability.
3. The system should record logs of actions and events that happen during system failure and recovery.

#### Business Continuity
1. The UAT and PROD environments must be available for testing application deployment.
2. The system should be replicated in multiple zones in order to reinforce fallback procedures.
3. IE Bank must prepare a contingency plan to ensure continuous operations of businesses during system failure.

#### Cost Management
- IE Bank has outsourced server hosting to Azure to lower server maintenance costs.
- Azure resources must be monitored to avoid overspending.

## Software Modeling
### Use Case and Sequential Model
<img width="841" alt="sequential_model" src="https://github.com/user-attachments/assets/865d8dd5-b6d2-4868-93e7-5ef90da9c163">

### Entity Relationship Diagram
<img width="1126" alt="ers" src="https://github.com/user-attachments/assets/3ff23151-2efd-4d07-bfb6-c8470b3ff125">

### Data Flow Diagram
<img width="724" alt="data_flow" src="https://github.com/user-attachments/assets/a720a89e-ad25-41df-86f2-57c25951842f">

## Design
### Infrastructure Architecture Design
![architecture_design](https://github.com/user-attachments/assets/989f8445-c65d-430d-a7f5-4181ca8a0340)

### GUI Mockups
_Home page_
<img width="1280" alt="home_page" src="https://github.com/user-attachments/assets/575c3d4f-fabf-4d93-84dc-c1b55db8a84d">

_Accounts page_
<img width="1280" alt="accounts_page" src="https://github.com/user-attachments/assets/dc99baff-611c-4759-8791-128ed1ac4141">

### Environmental Design
- `local`
  - Used for early testing of new ideas and bug fixes. Total local control of variables and code running process.
- `dev`
  - Used for testing new features and fixes in a remote environment. Developers use this stage to make sure that the code building and deployment process proceeds well through automation.
- `uat`
  - Similar to `dev`, but changes are more refined and ready for deployment. This environment is used to check changes with executives and other staff who hasn't worked closely with the code.
- `prod`
  - The system is complete and ready to be used and interacted with by users.

### Release Strategy
Through the development process, changes are uploaded to GitHub and later deployed to different environments to Azure though the use of GitHub workflows. Furthermore, branch protection rules ensures that pull requests, branch merging, and environment advances are reviewed by multiple developers, ensuring the maintaining of the quality standard.

## Software Quality Assurance (SQA)
### Test Plan
The system will include tests for important features such as adding, modifying, and deleting accounts while testing for both common cases and edge cases. This helps ensure that the frontend and backend continue communicating without issue.