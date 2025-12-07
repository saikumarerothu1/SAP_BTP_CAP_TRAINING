# SAP Cloud Identity Services 
SAP Cloud Identity Services (CIS) is a cloud-based identity and access management solution within SAP BTP that helps organizations manage user authentication, single sign-on (SSO), identity provisioning, and user lifecycle management across multiple SAP and non-SAP applications.
## 1. Users & Authorizations Section

### 1.1 User Management 

**Purpose**: Central repository for creating and managing individual user accounts. Stores user information including ID, email, name, contact details, and custom attributes. Administrators create user profiles, set passwords, and manage user lifecycle from creation to deactivation.

### 1.2 Groups 
**Purpose**: Organize users into logical collections for simplified authorization management. Groups allow administrators to assign permissions collectively—when a user joins a group, they automatically receive all group permissions. Reduces management overhead by enabling group-based access control instead of individual user assignment.

### 1.3 Administrators 
**Purpose**: Designate users with administrative permissions to manage the tenant. Administrators can be assigned different role levels including full tenant administrator, application manager, user manager, identity provider manager, and tenant manager. Controls who has authority to configure and manage the system.

### 1.4 Import Users

**Purpose**: Bulk import user accounts from external sources using CSV files or APIs. Allows rapid onboarding of multiple users without manual individual account creation. Useful for initial tenant setup or periodic synchronization with HR systems.

### 1.5 Export Users
  
**Purpose**: Export user data from IAS to external formats (CSV, JSON) for backup, audit, or external system integration. Enables data portability and compliance reporting by extracting all user information.

### 1.6 Real-Time Provisioning (0)

**Purpose**: Immediately provision users to connected target systems when they are created or modified in IAS. Enables real-time synchronization without waiting for scheduled batch jobs. Used for time-sensitive applications requiring immediate access provisioning.

### 1.7 Schemas
  
**Purpose**: Define and manage custom user attribute schemas. Schemas extend the standard IAS user attributes (email, name, phone) with organization-specific fields. Allows administrators to capture custom data relevant to their business processes and applications.

### 1.8 Exclude Lists
 
**Purpose**: Maintain lists of users, groups, or email patterns to exclude from provisioning or authentication. Prevents unwanted users from accessing the system. Useful for excluding test accounts, service accounts, or specific user categories from production environments.

---

## 2. Identity Provisioning Section

### 2.1 Source Systems 
**Purpose**: Connect to authoritative identity repositories (HR systems, Active Directory, Azure AD, SAP SuccessFactors). Source systems provide the original user and group data that IPS reads and provisions to target systems. The foundation of identity lifecycle automation.

### 2.2 Target Systems 
**Purpose**: Define destination systems where provisioned user data will be written (cloud apps, on-premise systems, SCIM endpoints). Target systems receive create, update, and delete operations from IPS. Enable identity replication across organizational infrastructure.

### 2.3 Proxy Systems 
**Purpose**: Intermediate systems that act as both source and target. Used in complex federation scenarios where IPS needs to mediate identity synchronization between multiple external systems. Enables advanced provisioning architectures with multiple identity hubs.

### 2.4 Provisioning Logs 
**Purpose**: Record all provisioning job executions including read jobs (pulling data from source systems), write jobs (sending data to target systems), success/failure status, number of users provisioned, and error details. Critical for troubleshooting provisioning failures and auditing identity synchronization.

### 2.5 Reset Provisioning Settings
  
**Purpose**: Clear all transformation rules, mappings, and provisioning job history to start fresh. Used when reconfiguring provisioning logic or cleaning up after pilot implementations. Requires careful consideration as it removes all current provisioning configurations.

---

## 3. Applications & Resources Section

### 3.1 Applications 
**Purpose**: Register and manage applications that require authentication through IAS. Each application entry defines trust relationships, authentication methods, and attribute mappings. Applications can be web apps, mobile apps, APIs, or SAP cloud solutions.

### 3.2 Tenant Settings
  
**Purpose**: Configure global tenant-wide settings including email notification recipients, security alert thresholds, account blocking/deletion rules, password policy enforcement, and session timeout defaults. Controls tenant-level behavior affecting all users and applications.

### 3.3 Terms of Use Documents
**Purpose**: Upload and manage legal/terms of use documents that users must accept during authentication or account access. Enables compliance with legal requirements. Users are presented these documents and must explicitly accept to proceed with login.

### 3.4 Privacy Policy Documents 
**Purpose**: Store and manage privacy policy documents describing data collection, processing, and storage practices. Users can review privacy policies before accepting them. Supports compliance with data protection regulations like GDPR.

### 3.5 Email Templates

**Purpose**: Customize email messages sent to users for password reset, account activation, MFA verification, and other notifications. Templates can include user tokens (name, email) to personalize messages and maintain consistent branding across communications.

### 3.6 Password Policies
**Purpose**: Define password requirements (complexity, length, character types) and enforcement rules (expiration intervals, history, account lockout after failed attempts). Different policies can apply to different user groups or applications. Ensures security standards compliance.

### 3.7 Custom CSS 
**Purpose**: Upload custom CSS stylesheets to customize the appearance of login screens, password reset pages, and other user-facing interfaces. Enables white-label solutions and brand consistency. Organizations can match company colors, logos, and design standards.

### 3.8 Logos 
**Purpose**: Upload company logos displayed on authentication screens and user interfaces. Typically a main logo and favicon. Enhances branding and user recognition while maintaining consistent visual identity across authentication touchpoints.

### 3.9 Tenant Texts
 
**Purpose**: Customize user-facing text strings throughout the IAS interface in multiple languages. Enables localization and customization of labels, button names, error messages, and help text to match organizational terminology and language requirements.

### 3.10 Master Data

**Purpose**: Configure and manage reference data used across the system such as country lists, language codes, company divisions, and other lookup values. Master data ensures consistent categorization and classification throughout IAS.

---

## 4. Identity Providers Section

### 4.1 Corporate Identity Providers  
**Purpose**: Integrate existing enterprise identity management systems for federated authentication. Connect to SAML 2.0 providers, OAuth2/OpenID Connect providers (Azure AD, Okta, Keycloak), LDAP directories, or other SAML IdPs. Enables employees to login with existing corporate credentials.

### 4.2 Social Identity Providers 

**Purpose**: Enable authentication via social networks (Google, Facebook, Apple, GitHub, LinkedIn). Used for consumer-facing applications or B2B scenarios where external partners need to authenticate. Users can login with existing social accounts rather than creating new credentials.

### 4.3 Authentication Providers 
  
**Purpose**: Configure non-federated authentication methods and their properties. Manages how users authenticate directly through IAS using local credentials. Can include username/password authentication, certificate-based authentication, or custom authentication flows.

---

## 5. Monitoring & Reporting Section

### 5.1 Reporting

**Purpose**: Generate compliance and operational reports including user access reports, failed authentication reports, privileged user reports, inactive user reports, provisioning reports, and compliance reports (SOX, GDPR, HIPAA, ISO 27001). Enables audit and governance visibility.

### 5.2 Audit and Change Logs
 
**Purpose**: Access immutable audit trail recording all administrative actions including user creation/deletion, password changes, permission assignments, and system configuration modifications. Tracks who performed each action, when, and what changed. Essential for compliance and forensic investigation.

### 5.3 Troubleshooting Logs
  
**Purpose**: View detailed system logs for authentication events, provisioning job execution, API calls, and system errors. Enables administrators to diagnose authentication failures, provisioning issues, and other system problems by examining detailed event logs with timestamps and context.

