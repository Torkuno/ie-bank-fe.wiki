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
### Non-Functional Requirements
#### Security
#### Availability and Reliability
#### Recoverability
#### Business Continuity
#### Cost Management
## Software Modeling
### Use Case and Sequential Model
### Entity Relationship Diagram
### Data Flow Diagram
## Design
### Infrastructure Architecture Design
### GUI Mockups
### Environmental Design
### Release Strategy
## Software Quality Assurance (SQA)
### Test Plan