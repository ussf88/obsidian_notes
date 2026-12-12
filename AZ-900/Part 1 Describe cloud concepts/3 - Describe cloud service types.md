# 3- Describe cloud service types

# Infrastructure as a Service

Infrastructure as a service (IaaS) is the most flexible category of cloud services. It provides the maximum amount of control for your cloud resources. In an IaaS model, the cloud provider is responsible for maintaining the hardware, network connectivity to the internet, and physical security. You're responsible for everything else including OS, Patches, Runtime, Apps, data etc


Common scenarios where IaaS might make sense include:

- **Lift-and-shift migration**: You set up cloud resources similar to your on-premises datacenter, and then move your workloads to the IaaS infrastructure.
- **Testing and development**: You need to rapidly replicate established configurations for development and test environments. You can start up or shut down different environments rapidly with an IaaS structure while maintaining complete control.

# Platform as a Service

Platform as a service (PaaS) is a middle ground between renting space in a datacenter (infrastructure as a service) and paying for a complete and deployed solution (software as a service). In a PaaS environment, the cloud provider maintains the physical infrastructure, physical security, and connection to the internet. They also maintain the operating systems, middleware, development tools, and analytics services that make up a cloud solution. In a PaaS scenario, you don't have to worry about the licensing or patching for operating systems and databases.

PaaS gives you a **platform where you deploy your app without managing infrastructure**

### ✅ Real Example (this will make it click)

#### 🟦 Azure App Service

You:

- upload your app (Node.js / Python / .NET)

Azure:

- runs it ✅
- scales it ✅
- handles OS ✅
- load balances ✅

👉 You don’t touch servers at all

---

#### 🟩 Another Example: Azure SQL Database

You:

- create database
- use it

Azure:

- manages server ✅
- backups ✅
- patching ✅
- scaling ✅

# Software as a Service

Software as a service (SaaS) is the most complete cloud service model from a product perspective. With SaaS, you're essentially renting or using a fully developed application. Email, financial software, messaging applications, and connectivity software are all common examples of a SaaS implementation.


SaaS = a fully managed software service that can be consumed either by humans (UI) or by applications (API)

Common scenarios for SaaS include:

- Email and messaging.
- Productivity applications.
- Finance and expense tracking.
