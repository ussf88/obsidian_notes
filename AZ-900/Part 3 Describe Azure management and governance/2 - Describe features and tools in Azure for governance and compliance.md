- **Compliance (External Laws & Industry Standards)** Compliance is meeting legal, regulatory, or third-party requirements. It answers: _“Does our cloud setup follow external laws and security frameworks?”_
- **Governance (Internal Rules & Management)**: Governance is the mechanism your organization uses to maintain control, consistency, and cost management over its cloud resources. It answers: _“How do we make sure our teams build things the right, secure, and cost-efficient way?”_

	- **Core Focus:** Enforcing corporate standards, preventing mistakes, and organizing resources.
    
	- **Real-World Example:** Ensuring nobody accidentally creates an expensive $5,000/month Virtual Machine or deletes a critical database.
# Describe the purpose of Microsoft Purview
- **Microsoft Purview is a unified data governance and compliance solution designed to map, catalog, protect, and manage sensitive data across on-premises, multi-cloud, and SaaS environments.**
- ![[Pasted image 20260827232515.png]]
- Microsoft 365 features as a core component of the Microsoft Purview risk and compliance solutions. Microsoft Teams, OneDrive, and Exchange are just some of the Microsoft 365 services that Microsoft Purview uses to help manage and monitor your data.
# Describe the purpose of Azure Policy
- Azure Policy is a service in Azure that enables you to create, assign, and manage policies that control or audit your resources. These policies enforce different rules across your resource configurations so that those configurations stay compliant with your standards.
- ![[Pasted image 20260827232735.png]]
- Azure Policy enables you to define both individual policies and groups of related policies, known as initiatives (For example, Azure Policy includes an initiative named Enable Monitoring in Azure Security Center)
- Azure Policy can also prevent noncompliant resources from being created.
- Azure Policy comes with built-in policy and initiative definitions for Storage, Networking, Compute, Security Center, and Monitoring. For example, if you define a policy that allows only a certain size for the virtual machines (VMs) to be used in your environment, that policy is invoked when you create a new VM and whenever you resize existing VMs. Azure Policy also evaluates and monitors all current VMs in your environment, including VMs that were created before the policy was created.
## Describe the purpose of resource locks
- Even with Azure role-based access control (Azure RBAC) policies in place, there's still a risk that people with the right level of access could delete critical cloud resources.
- A resource lock prevents resources from being accidentally deleted or changed.
- Resource locks can be applied to individual resources, resource groups, or even an entire subscription. Resource locks are inherited
- There are two types of resource locks, one that prevents users from deleting and one that prevents users from changing or deleting a resource.
- ![[Pasted image 20260827233211.png]]
## Describe the purpose of the Service Trust portal
The **Microsoft Service Trust Portal (STP)** is basically Microsoft’s public proof center.

When an external auditor or a legal team asks, _"How do we know Microsoft is actually securing data and obeying the law in Azure?"_, the Service Trust Portal is where you go to download the receipts.

It isn't a dashboard for configuring Azure settings, and it isn't an active software tool like Microsoft Purview. It is a public web portal filled with **official compli**