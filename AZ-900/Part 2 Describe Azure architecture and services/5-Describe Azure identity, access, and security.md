# Describe Azure directory services

Microsoft Entra ID is Microsoft's cloud identity and access management service. It lets you sign in and access both Microsoft cloud applications ( your account on the cloud) and cloud applications that you develop ( your employyes can  entra id as to access your custom apps)
it's the cloud version of on prem Active Directory
![[Pasted image 20260820173840.png]]
- you can connect you on prem AD to Msft Entra Id to enjoy a semaless expreince , **Microsoft Entra Connect** synchronizes user identities between on-premises Active Directory and Microsoft Entra ID.
- a domain is a private company space for handling accounts and authz etc ...
- Microsoft Entra Domain Services provides managed domain services — domain join, group policy, LDAP, and Kerberos/NTLM authentication
- old app needs LDAP/Kerberos/domain join without managing domain controllers → **Entra Domain Services**.
- **Entra ID** = modern users/accounts.
- **Domain Services** = gives old apps old-school Active Directory features.
- Entra ID → Entra Domain Services = one-way sync.
# Describe Azure authentication methods
In Azure, common methods include passwords, single sign-on (SSO), multifactor authentication (MFA), and passwordless sign-in.
- Single sign-on (SSO) lets a user sign in once and access multiple trusted applications
- Multifactor authentication (MFA) prompts a user for an extra factor during sign-in, so a compromised password alone isn't enough for access (Microsoft Entra multifactor authentication is a Microsoft service that provides multifactor authentication capabilities.)
- While MFA adds security, passwords themselves remain a usability and risk challenge. Passwordless methods eliminate the password entirely, replacing it with a trusted device plus a biometric signal or PIN.

# Describe Azure external identities
- An external identity is a person, device, or service that exists outside your tenant.(either outside the whole cloud or inside the same cloud but not same tenant, or a client wanting to use your app ) Microsoft Entra External ID includes the capabilities used to securely interact with users beyond your tenant boundary.

- Organizations often need to collaborate with Externals. **External identities** let those users access approved resources by using their existing credentials, while your team still enforces access policies.
- ![[Pasted image 20260820184048.png]]
# Describe Azure conditional access
- Conditional Access is a tool that Microsoft Entra ID uses to allow (or deny) access to resources based on identity signals. ( singlas like user behavior and data)
- ![[Pasted image 20260820184905.png]]
- Conditional Access = **rules/policies you configure**.
- Example:
> 	If user logs in from outside Morocco → require MFA.  
> 	If device is not compliant → block access.  
> 	If user is admin → always require MFA.

# Describe Azure role-based access control
- **Conditional Access:** _"Under what real-time conditions (device health, MFA, network, risk) are you allowed into the front door?"_
    
- **RBAC:** _"Now that you're inside, what specific buttons can you press and what data can you touch?"
- Azure RBAC = **assign roles to users or groups so they get only the permissions they need, instead of managing permissions one by one.**
- So, if you hire a new engineer and add them to the Azure RBAC group for engineers, they automatically get the same access as the other engineers in the same Azure RBAC group
- a scope is a group of one or more resources that we will apply a rbac on , it's a grouping specifially for rbac

- **RBAC = WHO + ROLE + SCOPE**
- **WHO** = user/group
- **ROLE** = what they can do, e.g. Reader, Contributor, Owner ( A defined collection of permissions)
- **SCOPE** = where that role applies

Example:

> Youssef + Reader + Resource Group A

means:

> Youssef can **read** everything inside **Resource Group A**, but not change it.

Another:

> Dev Team + Owner + Subscription

means:

> Dev Team has full control over the **whole subscription**.

# Describe Zero Trust model
Zero Trust is a security model that assumes the worst case scenario and protects resources with that expectation. Zero Trust assumes breach at the outset, and then verifies each request as though it originated from an uncontrolled network.
![[Pasted image 20260820190947.png]]
# Describe defense-in-depth
The objective of defense-in-depth is to protect information and prevent it from being stolen by those who aren't authorized to access it.

A defense-in-depth strategy uses a series of mechanisms to slow the advance of an attack that aims at acquiring unauthorized access to data.

You can visualize defense-in-depth as a set of layers, with the data to be secured at the center and all the other layers functioning to protect that central data layer.

![[Pasted image 20260820191053.png]]

# Describe encryption and key management in Azure
In Azure, encryption is commonly discussed in two forms:

- Encryption at rest protects data when it is stored, such as in databases, disks, and storage accounts.
- Encryption in transit protects data while it moves between services, applications, and users.
- AZ KeyvAULT
	- Azure Key Vault is a service for securely storing and controlling access to:
		- Secrets (such as connection strings and passwords)
		- Encryption keys
		- Certificates
# Describe Microsoft Defender for Cloud
Defender for Cloud is a security posture management and threat protection service. It monitors cloud, on-premises, hybrid, and multicloud resources and provides recommendations and alerts to improve security posture.
