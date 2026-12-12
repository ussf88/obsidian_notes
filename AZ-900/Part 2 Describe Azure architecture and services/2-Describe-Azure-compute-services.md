You learn about core compute choices such as virtual machines, containers, and Azure Functions.

# Azure virtual machines

- You can run virtualized servers in Azure as Infrastructure as a Service (IaaS). Like a physical server, you control the operating system and installed software.
- You can deploy VMs quickly from prebuilt images. An image is a template that already includes an operating system and tools such as web-hosting components.
- Common VM use cases include:
  - **Testing and development**: Create different OS and app configurations quickly, then remove the VM when testing is complete.
  - **Cloud application hosting**: Run applications in Azure and scale capacity up or down as demand changes.
  - **Datacenter extension**: Extend an on-premises network into Azure and host workloads in a connected virtual network.
  - **Disaster recovery**: Keep failover capacity in Azure and run critical workloads there if your primary site is unavailable.
  - **Lift-and-shift migration**: Move existing server workloads with minimal application redesign.
- VMs are grouped into families (each family offers a different kind of optimization for a specific workload).
- The following table highlights common use cases for Azure VM families.

| Family | Typical focus | Example use |
|---|---|---|
| B-series | Burstable, cost-efficient | Dev/test workloads with occasional CPU spikes |
| D-series | General purpose | Web servers, app servers |
| E-series | Memory optimized | In-memory databases, analytics workloads |
| F-series | Compute optimized | CPU-intensive application tiers |
| M-series | Large memory footprint | Large enterprise databases |
| L-series | Storage optimized | High-throughput storage and data processing |
| N-series | GPU enabled | AI training/inference and graphics workloads |

Each VM also has options that you can customize based on your needs. You can adjust the number of virtual CPUs (vCPUs), the amount of RAM, and the storage disk configuration.

![[Pasted image 20260830191730.png]]

VMs carry meaningful names, for example:

![[Pasted image 20260830191741.png]]

Resource groups let you manage resources logically and for permissions / management, for example when there is also a runtime/architecture/behavior grouping.

## Virtual machine scale sets

Used for scaling, they let you create and manage groups of **identical**, load-balanced VMs.

With no scale sets, you must manually keep VM configuration consistent, monitor utilization, and adjust instance counts. Scale sets centralize configuration and can automatically scale out or in based on demand or schedules. They also integrate with load balancing so traffic is distributed efficiently. This can be done automatically via auto-scaling or manually.

Even when scaling manually, scale sets are a great option for VM scaling because they offer templates to create identical VMs and provide load balancing.

Important: since VMs can be scaled down (destroyed when load is low), VMs shouldn't handle state or data on their disks. When destroyed, you don't want to lose anything. Data and state should be centralized in a DB, cache, or file share outside the VMs. Scale-set VMs are designed to be stateless, replaceable, and identical.

## Virtual machine availability sets
- avaiuability sets are vms that all runs at the same time ( not nessecarly on standby) but they're not really scaling cause it's static they don't scale up or down from the intitial config unless you manually intervene 

Virtual machine availability sets improve VM resiliency inside a region. They reduce the chance that all VMs are affected by one maintenance event or hardware failure.

Availability sets spread VMs through:

- **Update domains**: VMs that can be rebooted together during planned maintenance.
- **Fault domains**: VMs that share a potential power or network failure point.
- 👉 ❌ You do NOT manually place VMs into specific domains.
- 👉 ✅ Azure handles the placement automatically.

When creating an Availability Set, you choose:

- Number of **Fault Domains** (FDs)
- Number of **Update Domains** (UDs)

Use availability sets for VM-level redundancy. In regions that support Availability Zones, zone-based designs are often preferred because they provide broader failure isolation. Availability sets themselves don't add cost; you pay for the VM instances.

# Scale Sets vs Availability Sets

👉 ❌ **You do NOT combine Availability Sets with Scale Sets.**

👉 ✅ **Scale Sets already handle availability internally.**

- **Availability Set** = for manually created VMs
- **Scale Set** = already a managed distributed system
- Scale Set already replaces: Availability Set + scaling + load balancing
- VM Scale Set + Availability Zones ✅ Yes. This is actually common.

When you create a **Scale Set**, you choose:

```text
Where should these VMs be placed?
```

And here's where AZ comes in.

✅ Option 1: No AZ (default simple mode)

```text
Scale Set (3 VMs)
  ➜ All in same datacenter
```

👉 Risk:

- Datacenter dies → everything dies ❌

---

✅ Option 2: With Availability Zones

```text
Scale Set (3 VMs)
  VM1 → Zone 1
  VM2 → Zone 2
  VM3 → Zone 3
```

👉 Now:

- Zone 1 fails → VM2 & VM3 still running ✅
- System survives ✅

👉 **Scale Set uses Availability Zones internally**

👉 ❌ **No — when you use Availability Zones, you do NOT deal with fault domains or update domains.**

👉 ✅ **Availability Zones replace Availability Set concepts.**

**Do I need more VMs automatically?** → **Scale Set**

**Do I need protection against hardware/rack failure?** → **Availability Set**

**Do I need protection against an entire datacenter failure?** → **Availability Zone**

# Describe Azure virtual desktop

Azure Virtual Desktop = a cloud service that delivers full desktops or apps to users remotely.

- A **full Windows desktop** (like logging into a remote PC)
- **OR**
- Individual apps (like just Excel, Chrome, your internal app)

It uses RDP as the protocol.

Provides:

- ✅ Access broker (decides where you connect)
- ✅ Load balances users
- ✅ Supports many users per VM
- ✅ Centralized management
- ✅ Secure access without exposing VMs publicly
- ✅ Multiple users can share ONE VM

AVD is NOT about:

- your backend services ❌
- your APIs ❌

---

👉 It is about:

> **Where do users run their desktop and apps?**

Example:

```text
User laptop (just a screen)
↓
Connects to Azure
↓
Desktop runs in cloud VM
```

## ✅ Centralized environment

- All users use the same setup
- Same software, same versions

---

## ✅ Security

- Data stays in Azure
- Nothing stored on user devices

---

## ✅ Remote work

- Access from anywhere

---

## ✅ No powerful laptops needed

- Cheap devices
- Compute happens in cloud

So, not for the dev or infrastructure part, but for the user part.

## Azure containers

Containers are a virtualization environment. Much like running multiple virtual machines on a single physical host, you can run multiple containers on a single physical or virtual host. Unlike virtual machines, you don't manage the operating system for a container. Each virtual machine runs its own operating system that you can connect to and manage.

One of the most popular container engines is Docker, and Azure supports Docker.

### Azure Container Instances

Azure Container Instances offer the fastest and simplest way to run a container in Azure, without managing any virtual machines or adopting extra services. Azure Container Instances are a Platform as a Service (PaaS) offering. You upload your containers and the service runs them for you.

### Azure Container Apps

Azure Container Apps are similar in many ways to a container instance. They let you get up and running right away, they remove the container-management overhead, and they're a PaaS offering. Container Apps also include built-in load balancing and scaling, so your design can adapt to changing demand.

### Azure Kubernetes Service

Azure Kubernetes Service (AKS) is a container orchestration service. An orchestration service manages the lifecycle of containers. When you're deploying a fleet of containers, AKS can make fleet management simpler and more efficient.

![[Pasted image 20260830192252.png]]

Containers are often used to create solutions that use a microservice architecture. In this architecture, you break solutions into smaller, independent pieces. For example, you might split a website into a container hosting your front end, another hosting your back end, and a third for storage. This split lets you maintain, scale, or update each part of your app independently.

Imagine your website back end reaches capacity, but the front end and storage aren't stressed. With containers, you can scale the back end separately to improve performance. You can also change the storage service or modify the front end without affecting the other components.

# Azure Functions

Serverless (FaaS - Functions as a Service)

You don't manage:

- Hardware ✅
- OS ✅
- Runtime ✅
- Scaling ✅
- Capacity ✅

✅ You only provide **code (function)**

✅ Runs **only when triggered**

✅ **Auto-scales instantly**

✅ **Stops when not used**

![[Pasted image 20260830192418.png]]

Using Azure Functions is ideal when you're only concerned about the code running your service and not about the underlying platform or infrastructure. Functions are commonly used when you need to perform work in response to an event (often via a REST request), timer, or message from another Azure service, and when that work can be completed quickly, within seconds or less.

Functions scale automatically based on demand, so they may be a good choice when demand is variable.

Azure Functions runs your code when it's triggered and automatically deallocates resources when the function finishes. In this model, Azure charges you only for the CPU time used while your function runs.

Functions can be either stateless or stateful. When they're stateless (the default), they behave as if they restart every time they respond to an event. When they're stateful (called Durable Functions), the runtime passes a context through the function to track prior activity.

# AI, machine learning, and IoT/Edge services

Categories include:

- Azure AI services: for common AI usage like speech, language, and vision processing, to use with an API without needing your own model.
- There is also Azure OpenAI Service, another AI option in Azure that supports generative AI scenarios, such as chat.
- Agentic AI patterns: not really a category, more of a pattern that can be built on top of previous services + context and tools for AI to become an agent.
- Azure Machine Learning: to train your own model.
- IoT and Edge services: to monitor, connect, and manage IoT devices.

# Azure App Service

You can use VMs or containers to host your app, but you can also use App Service with less effort and less control.

![[Pasted image 20260830192545.png]]

It lets you host:

- Web apps in ASP.NET, Java, etc.
- API apps: REST, GraphQL, etc.
- WebJobs: background jobs/scripts that run without GUI (no HTTPS needed)
- Mobile app backends: it offers an experience like Firebase

App Service handles:

- Deployment and management are integrated into the platform.
- Endpoints can be secured.
- Sites can be scaled quickly to handle high traffic loads.
- Built-in load balancing and Traffic Manager provide high availability.
