### Identity Authentication Service (IAS)
**Function:** Handles user logins and authentication to applications and services.
**Key features:**
- Enables single sign-on (SSO) and multi-factor authentication (MFA).
- Acts as a proxy to corporate identity providers (like Azure AD) or can manage its own user base.
- Provides consistent security policies and branding for login screens.
- Supports protocols like SAML 2.0 and OpenID Connect. 

### Identity Provisioning Service (IPS)
**Function:** Automates the provisioning and de-provisioning of users and their identities across different systems.
**Key features:**
- Syncs user data (like user ID, name, and attributes) between systems.
- Transforms and filters identity data from source to target systems.
- Manages the user identity lifecycle for both cloud and on-premise systems. 
<br>
![alt text](image-1.png)

### SAP Cloud Identity Services (CIS)
CIS serves as an  suite combining both IAS and IPS, offering a unified experience for managing authentication, provisioning, and integration with third-party identities. CIS is the standard for all new SAP BTP landscapes, providing a streamlined, policy-driven IAM layer