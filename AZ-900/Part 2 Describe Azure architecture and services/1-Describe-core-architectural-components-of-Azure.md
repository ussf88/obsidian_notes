# Azure Accounts

![[Pasted image 20260829222740.png]]

To create and use Azure services, you need an Azure subscription. When you're working with your own applications and workloads, you create an Azure account, and a subscription is created for you. After you've created an Azure account, you're free to create additional subscriptions. For example, your team might use a single Azure account and separate subscriptions for development, testing, and production workloads. After you've created an Azure subscription, you can start creating Azure resources within each subscription.

# Describe Azure physical infrastructure

- **Geography** = compliance boundary
- **Region** = deployment location
- **Zone** = redundancy inside region
- **Datacenter** = physical facility

![[Pasted image 20260829222830.png]]

**A region is a geographic Azure location made of one or more datacenters** connected with low-latency networking, and you usually choose the region based on latency, compliance, and service availability.

A region having multiple datacenters does NOT automatically mean Azure guarantees they are isolated enough from each other.

```text
Region
├─ Datacenter
├─ Datacenter
└─ Datacenter
```

Those datacenters might:

- Share power infrastructure
- Share networking infrastructure
- Be physically close together
- Not be exposed to customers as separate failure domains

So if something major fails, multiple datacenters could be affected.

If the region supports them (AZ-enabled), **availability zones** are physically separate isolated locations inside that same region, used mainly for redundancy and fault isolation. They are close enough for low latency, but far enough apart to reduce shared failure risk.

```text
Region (West Europe)
├─ Zone 1
│  └─ Datacenter(s)
├─ Zone 2
│  └─ Datacenter(s)
└─ Zone 3
   └─ Datacenter(s)
```

A **zone** can contain **one or more datacenters**.

A **datacenter** is the actual physical facility with servers, power, cooling, and networking.

Example:

```text
Geography: Europe
└─ Region: France Central (Paris area)
   ├─ Availability Zone 1
   │  └─ Datacenter A, B
   ├─ Availability Zone 2
   │  └─ Datacenter E
   └─ Availability Zone 3
      └─ Datacenter D, C
```

## Distance summary

| Level | Typical distance |
|---|---|
| Servers in same datacenter | meters |
| Datacenters in same zone | same site |
| Different zones (same region) | several km – < 100 km |
| Different regions (e.g. France Central ↔ North Europe) | hundreds of km |

## Availability Zone and redundancy

- When provisioning a resource, you always get to choose the region. Geography is almost never an option, nor is the datacenter; zone depends on the service.

When you run your own on-premises infrastructure, setting up redundancy means buying and maintaining duplicate hardware. With Azure, you can protect your workloads by spreading them across availability zones within a region.

Azure services that support availability zones fall into three categories:

![[Pasted image 20260829223052.png]]

- **Zonal services:** You pin the resource to a specific zone (for example, VMs, managed disks, IP addresses). The resource is pinned to **one specific zone**. Azure does **not** automatically make that resource zone-resilient for you. If you want resiliency, **you** deploy separate resources in multiple zones and handle replication / traffic / failover.

  Example:
  - VM in Zone 1
  - Another VM in Zone 2
  - Optionally another in Zone 3
  - Load balancer or your app logic directs traffic/failover

- **Zone-redundant services:** The platform replicates automatically across zones (for example, zone-redundant storage, SQL Database). Azure itself spreads/replicates the resource across multiple zones and handles failover automatically if one zone has an outage.

  Example idea:
  - Zone-redundant storage
  - Some PaaS services like Azure SQL Database in supported configurations

- **Non-regional services:** Services are always available from Azure geographies and are resilient to zone-wide outages as well as region-wide outages.

Even with the additional resiliency that availability zones provide, it's possible that an event could be so large that it impacts multiple availability zones in a single region. To provide even further resilience, Azure has Region Pairs.

## Region Pairs

Most Azure regions are paired with another region within the same geography (such as US, Europe, or Asia) at least 300 miles away. This approach allows for the replication of resources across a geography that helps reduce the likelihood of interruptions because of events such as natural disasters, civil unrest, power outages, or physical network outages that affect an entire region.

For example, if a region in a pair was affected by a natural disaster, services would automatically fail over to the other region in its region pair.

Not all Azure services automatically replicate data or automatically fall back from a failed region to cross-replicate to another enabled region. In these scenarios, recovery and replication must be configured by the customer.

![[Pasted image 20260829223212.png]]

- If an extensive Azure outage occurs, one region out of every pair is prioritized to make sure at least one is restored as quickly as possible for applications hosted in that region pair.
- Planned Azure updates are rolled out to paired regions one region at a time to minimize downtime and risk of application outage.
- Data continues to reside within the same geography as its pair (except for Brazil South) for data-residency and compliance purposes.
- Most regions are paired in two directions, meaning they are the backup for the region that provides a backup for them (West US and East US back each other up). However, some regions, such as Brazil South, are paired in only one direction. In a one-direction pairing, the Primary region does not provide backup for its secondary region. Brazil South is unique because it's paired with a region outside of its geography. Brazil South's secondary region is South Central US. The secondary region of South Central US isn't Brazil South.
- Additionally, some regions (such as Italy North, Poland Central, and Occupied Palestine Central) don't have a traditional region pair and instead rely on availability zones and geo-redundant storage for resiliency.

In addition to regular regions, Azure also has **sovereign regions**.

# Describe Azure management infrastructure

The management infrastructure includes Azure resources and resource groups, subscriptions, and accounts. Understanding this hierarchy helps you organize resources, control who can access what, and manage costs as your Azure usage grows.

### Resources and resource groups

A resource is the basic building block of Azure. Anything you create, provision, or deploy is a resource. VMs, virtual networks, databases, and Azure AI services are all examples of resources.

Resource groups are groupings of resources. Every resource must belong to exactly one resource group. You can move some resources between groups, but a resource is only associated with one group at a time. Resource groups can't be nested, and they can't be renamed after creation, so choose a clear naming convention from the start.

Actions you apply to a resource group affect all resources inside it. Deleting a resource group deletes everything in it. Granting or denying access applies to all its resources.

For example, if you're setting up a temporary dev environment, grouping all the resources together lets you delete the entire group when you're done. If you're running multiple projects, create a separate resource group for each so each team only sees and manages its own resources.

There are no hard rules for structuring resource groups — choose the approach that works best for your situation.

![[Pasted image 20260829225342.png]]

### Subscriptions

Subscriptions are a unit of **management, billing, and scale**.

Every resource group has a parent and exactly one parent subscription.

An account can have multiple subscriptions, but only one is required. In a multi-subscription account, you can configure different billing models and access policies. There are two types of subscription boundaries:

- **Billing boundary:** Determines how an Azure account is billed. You can create multiple subscriptions for different billing requirements. Azure generates separate billing reports and invoices for each subscription.
- **Access control boundary:** using RBAC

![[Pasted image 20260829225422.png]]

You might create additional subscriptions to separate:

- **Environments:** Subscriptions for lifecycle stages such as sandbox, development, test, and production. Access control occurs at the subscription level, making this a natural boundary.
- **Team and workload boundaries:** Give each project its own subscription so costs are easy to track, or separate sandbox environments from production.
- **Billing:** Create subscriptions to track costs separately — for instance, one for production workloads and another for development and testing.

### Azure management groups

Resources go into resource groups, and resource groups go into subscriptions. For a small environment, that's enough.

But for larger environments, we need Azure Management Groups (AMGs).

AMGs sit above subscriptions. Each subscription has one parent and exactly one AMG parent. AMGs can be nested up to 6 levels deep, excluding the root management group and the subscription level.

Every Microsoft Entra tenant has a single top-level Tenant Root Group. All other management groups and subscriptions fold up to this root group, which lets you apply governance policies globally. When you apply a rule to an AMG, all subscriptions and other AMG children inherit it (and therefore every subsequent resource and resource group). The resource or subscription owner can't override it, which strengthens governance.

- Each management group and subscription can have only one parent.

Example:

![[Pasted image 20260829225600.png]]
