## CAPM

### Introduction to CAPM
CAPM (Cloud Application Programming Model) is an open and opinionated framework provided by SAP to help developers easily build enterprise-grade applications on the SAP Business Technology Platform (SAP BTP).
It provides guidance, tools, reusable libraries, and best practices that make it faster to develop cloud-native business services and applications. CAPM simplifies how developers create data models, write business logic, and expose services, while also supporting integration with both SAP and non-SAP systems.
<br>

![alt text](image.png)

<br>

### Prerequisites for CAPM Development
JavaScript (JS) – Used for writing business logic, handlers, and service implementations.
Node.js – Required runtime for CAPM service layer, deployment, and execution.
CDS (Core Data Services) – Used for defining the application domain model, entities, types, and service exposures.
SAP CLI / SAP Cloud CLI Tools – For deployment, configuration, management of SAP BTP services.
CF (Cloud Foundry) – Required to deploy CAPM applications to SAP BTP Cloud Foundry environment.
Optional Useful Skills
•	YAML (for MTA files)
•	SQL basics (understanding database schemas)
•	Git (for version control)


### CAPM 3-Tier Architecture

CAPM follows a standard 3-tier cloud architecture, which ensures separation of concerns and clean application design:
1. Presentation Layer (App Layer)
The Presentation Layer is the frontend where users see and interact with the application. It includes SAP UI5, Fiori, or non-SAP UIs like React and Angular to display data and capture user actions.
2. Business Logic Layer (Service Layer / SRV Layer)
The Service Layer contains the business logic of the application and handles CRUD operations, validations, and events. It exposes services through OData or REST to connect the UI with the database.
3. Data Layer (DB Layer)
The Data Layer manages data storage, retrieval, and database connectivity using CDS models. It connects to databases like SAP HANA or Postgres to ensure secure and reliable data access.


### App Layer (Frontend Layer)
The App Layer in CAPM supports both SAP standard and non-SAP frontend technologies, enabling developers to build rich, responsive, and enterprise-ready user interfaces.
SAP standard
- SAP Fiori Elements
- SAP Fiori Elements is a template-driven approach where UIs are automatically generated from OData services. This enables rapid development of standardized applications with minimal coding, while ensuring alignment with SAP’s Fiori design principles.
- SAP Fiori Freestyle
- SAP Fiori Freestyle allows developers to build fully custom UI5 applications by manually designing user interfaces and controllers. It offers maximum flexibility to create unique, feature-rich applications tailored to specific business requirements.
Non-SAP standard
- HTML, CSS, and JavaScript
- HTML, CSS, and JavaScript are the core web technologies for creating custom or lightweight frontends. They can embed CAPM services or build fully bespoke user interfaces.
- React.js
- React.js is a component-based JavaScript library from Meta for building dynamic and interactive web interfaces. It works well with CAPM services to create highly responsive single-page applications (SPAs).
- AngularJS / Angular
- AngularJS and Angular are TypeScript-based frameworks for building scalable enterprise apps. They offer modular architecture and structured design for complex projects.

### App Router
The App Router is a critical component used for:
•	Routing incoming requests to the correct application or service.
•	Handling authentication and forwarding tokens using XSUAA.
•	Serving static content such as HTML/JS/CSS files.
•	Securing communication between frontend and backend services within SAP BTP.

### SRV Layer (Service Layer)
JS
Business Logic Implementation – Writing rules and processes that define how your app behaves.
CRUD Operations – Handling Create, Read, Update, and Delete operations on your data.
Event Handling – Managing actions that occur before or after data operations.
Custom Actions and Functions – Implementing specific features that go beyond standard CRUD.
CDS (Core Data Services) in SRV Layer
Database Structure Creation – CDS schema defines the tables and relationships; CAPM creates these in the database.
Local Development with Mock Data – Developers can test services using .csv files before deploying.
Binding to SAP HANA Cloud – Data can be linked to “.hdbtable” or “HDI container” tables.
Local Testing – Developers can run services locally with mock data before deploying to Cloud Foundry.

### Database Agnostic Design
CAPM inherently supports database agnosticism, meaning the same CDS models can run with:
•	SAP S/4HANA
•	Postgres

### XSUAA and Authentication in CAPM
- CAPM applications use XSUAA (Extended Services User Account and Authentication) to manage authentication and enforce role-based access control. Roles are defined in CDS models or in the xs-security.json file, and XSUAA ensures only authorized users can access specific services or data.
Authentication Types Supported in CAPM
- OAuth2 – A standard protocol for secure, token-based authorization to access CAPM services.
- IAS (Identity Authentication Service) – Provides single sign-on (SSO) and identity verification for SAP applications.
- IPS (Identity Provisioning Service) – Manages user provisioning and synchronization across identity systems.
- JWT (JSON Web Token) – A compact token format used to securely transmit user identity and session information.
- UAA Token (User Account and Authentication Token) – Cloud Foundry token used for authentication and securing API calls.



### MBT (Multi-Target Build Tool)
The Multi-Target Build Tool (MBT) is used to build multi-target applications in SAP BTP. It converts the project into build artifacts, resolves dependencies between MTA modules, and executes the necessary build scripts for CAPM services, UI modules, and database modules. MBT produces the final build artifacts that are ready for deployment to the SAP BTP environment.

### MTA (Multi-Target Application) and MTA TAR File
A Multi-Target Application (MTA) project contains multiple modules such as the database module, service (srv) module, application (app) module, and app-router module. The final deployment package is the MTA TAR file (usually with a “.mtar” extension), which is created using the MBT build command. This TAR file bundles all modules, configurations, and descriptors into a single deployable package that can be deployed to SAP BTP using the cf deploy command.


