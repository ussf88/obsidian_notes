# 1 - Intro

Cloud computing is the delivery of computing services over the internet.

Because cloud computing uses the internet to deliver these services, it doesn't have to be constrained by physical infrastructure the same way that a traditional datacenter is. That means if you need to increase your IT infrastructure rapidly, you don't have to wait to build a new datacenter—you can use the cloud to rapidly expand your IT footprint.

At a fundamentals level, cloud computing changes infrastructure planning from long procurement cycles to on-demand provisioning. Teams can test faster, recover faster, and adapt capacity as requirements change.

## shared responsibility model

shared responsibility model means the cloud provider and the client share a part of the responsibility for the application, depending the service type chosen the shared part can swing both ways

For some things, the responsibility depends on the situation. If you're using a cloud SQL database, the cloud provider would be responsible for maintaining the actual database. However, you're still responsible for the data that gets ingested into the database. If you deployed a virtual machine and installed an SQL database on it, you'd be responsible for database patches and updates, as well as maintaining the data and information stored in the database. The shared responsibility model is heavily tied into the cloud service types.
![[Pasted image 20260829152927.png]]


## What always stays with you

When using a cloud provider, you're always responsible for:

- The information and data stored in the cloud
- Devices that are allowed to connect to your cloud (cell phones, computers, and so on)
- The accounts and identities of the people, services, and devices within your environment

## What the provider always owns

The cloud provider is always responsible for:

- The physical datacenter
- The physical network
- The physical hosts

## What depends on the service type

Your service model determines responsibility for things like:

- Operating systems
- Network controls
- Applications
- Identity and infrastructure

## ✅ What's a tenant

In Azure (and Microsoft cloud in general), a tenant is basically **your organization's private space** in Microsoft's cloud.

Your organization's data can physically live on the same **hardware** as another organization's data in Azure, but from the cloud and security point of view, they are in completely separate, isolated spaces.

---

## 🧠 How this works (simple but accurate)

### 🔧 Physical level (Microsoft datacenters)

- Azure uses **shared physical infrastructure** (servers, storage, networking)
- Multiple organizations' workloads may run on the same **physical hardware**
- This is called multi-tenancy at the hardware level

➡️ This is normal in cloud computing.

# Cloud Models
![[Pasted image 20260829153246.png]]

## on prem vs private cloud

### 🧱 On-premises (on-prem)

**What it is:**

- Servers and hardware physically located in your company's **datacenter**
- You buy, install, maintain everything

---

### ☁️ Private cloud

**What it is:**

- Cloud principles applied to dedicated infrastructure
- **Single-tenant** (you don't share the hardware with anyone else)
- Can be:
  - In your own datacenter (**on-prem private cloud**)
  - In a provider's datacenter (**hosted private cloud**)

- ✅ **Private cloud CAN run on-prem**

But:

- Not all on-prem is a private cloud

### ✅ Diagram in words

- On-prem + no automation → ❌ not cloud
- On-prem + cloud features (capabilities that let you create, manage, and scale resources on demand, without worrying about physical hardware ie like automation, self service ...) → ✅ private cloud

### ✅ They are independent concepts

- **Deployment model** = *where and how* the cloud is deployed
  - (Private, Public, Hybrid, Multicloud)
  - 
- **Service model** = *what level of service* you consume
  - (IaaS, PaaS, SaaS)

multi cloud : A fourth, and increasingly likely scenario is a multicloud scenario. In a multicloud scenario, you use multiple public cloud providers. Maybe you use different features from different cloud providers. Or maybe you started your cloud journey with one provider and are in the process of migrating to a different provider.

## What are you if you have:

- 1 private cloud
- + 2 public clouds
- all interconnected

👉 You are in a *Hybrid Multicloud* architecture ✅✅

## Azure Arc

Azure Arc is a set of technologies that helps manage your cloud environment. Azure Arc can help manage your cloud environment whether it's a public cloud solely on Azure, a private cloud in your datacenter, a hybrid configuration, or even a multicloud environment running on multiple cloud providers at once.

## Azure VMware Solution

What if you're already established with VMware in a private cloud environment but want to migrate to a public or hybrid cloud? Azure VMware Solution lets you run your VMware workloads in Azure with seamless integration and scalability.

## consumption-based model

Cloud computing operates on a consumption-based model. You pay for the IT resources you use, and nothing more. Instead of buying and maintaining your own datacenter infrastructure, you rent compute power and storage and release those resources when you're done.

In traditional IT budgeting, you may hear the terms capital expenditure (CapEx) and operational expenditure (OpEx). CapEx refers to up-front spending on physical infrastructure like servers, network hardware, and datacenter space. OpEx refers to ongoing spending on services over time. Because you pay for cloud services as you consume them, cloud computing is classified as an operational expense.

Cloud providers use a pay-as-you-go pricing model. You typically pay only for the services you consume.

read more: **Shared responsibility in the cloud - Microsoft Azure | Microsoft Learn**
