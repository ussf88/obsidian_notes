# 2 - Describe the benefits of using cloud services

- uptime (or availability)
- ability to handle demand (or scale).

## High availability

![[Pasted image 20260829154633.png]]

each service has an sla that msft garantuues , you should take that into consideration when desging your cloud arch

👉 **Azure SLAs are predefined per service, BUT a service can have different SLAs depending on how you configure/deploy it.**

👉 SLA depends on:

- ✅ **Service type**
- ✅ **Service tier**
- ✅ **Architecture (redundancy, zones, regions)**

## Scalability

![[Pasted image 20260829154710.png]]

#### 1. Is Azure scaling really that fast?

👉 **Yes — it can be very fast (seconds to minutes)**  
But it depends on **how it's configured**
#### ✅ Two types of scaling:

##### 🟦 1. Vertical Scaling (Scale Up)

- Add more power to a machine (CPU, RAM)
- Example: upgrade VM size

⏱️ Speed:

- ❗ Usually **manual**
- ❗ Requires **restart → slower (minutes)**
##### 🟩 2. Horizontal Scaling (Scale Out)

- Add more instances (more VMs / containers)

⏱️ Speed:

- ✅ Can be **automatic**
- ✅ Can be **very fast (seconds to minutes)**

👉 This is what Azure means MOST OF THE TIME when talking about scalability
##### ⚙️ 2. Can scaling be automatic?

👉 **YES — this is called _Auto-scaling_**

Azure can:

- Detect CPU usage 📈
- Detect traffic spikes 🌐
- Automatically add/remove resources

##### ✅ Example:

You configure:

```text
If CPU > 70% → add 2 instances
If CPU < 30% → remove instances
```

👉 Azure reacts automatically ✅  
👉 No human intervention ✅

##### 🔄 4. Can resources be reduced quickly?

👉 **Yes — and this is called scaling down**

Example:

- Traffic drops at night 🌙
- Azure automatically removes instances

✅ Saves money  
✅ Happens automatically (if configured)  
👉 Azure does NOT auto-scale by default in all services

You must:

- ✅ Enable auto-scaling
- ✅ Define rules (CPU, memory, requests)

## Reliability

![[Pasted image 20260829154818.png]]

Reliability is the ability of a system to recover from failures and continue to function

In some cases, your cloud environment itself will automatically shift to a different region for you, with no action needed on your part. You’ll learn more about how Azure leverages global scale to provide reliability later in this series.

NB :

- **uptime, downtime, SLA, always accessible** → **High Availability**
- **failures, resiliency, fault tolerance, recovery** → **Reliability**

# Predictability

predictability can be focused on performance predictability or cost predictability.

- Performance predictability focuses on predicting the resources needed to deliver a positive experience for your customers. Autoscaling, load balancing, and high availability are just some of the cloud concepts that support performance predictability.
- Cost predictability is focused on predicting or forecasting the cost of the cloud spend. With the cloud, you can track your resource use in real time, monitor resources to ensure that you’re using them in the most efficient way, and apply data analytics to find patterns and trends that help better plan resource deployments. You can even use tools like the Azure Pricing Calculator to get an estimate of potential cloud spend.

# security and governance


> **Governance** is the set of policies, rules, and processes used to **ensure cloud resources are used properly, securely, and in compliance with standards or regulations**.

##### ✅ Key idea

👉 “Controlling how things are used”

---

##### 🔷 Examples in Azure

- Azure Policy (enforce rules)
- Resource locks (prevent deletion)
- Role-Based Access Control (RBAC)
- Cost management limits

# Manageability

There are two types of manageability:

## 1 Management of the cloud

Managing the **cloud infrastructure itself** (the underlying hardware, data centers, networking).

---

### 🔑 Who does it?

👉 **Microsoft (Azure provider)**

---

#### ✅ What it includes:

- Physical servers
- Data centers
- Networking infrastructure
- Hardware maintenance

## 2 Management in the cloud

#### ✅ Definition

> Managing the **applications, data, and services you deploy in the cloud**

---

##### 🔑 Who does it?

👉 **You (the customer)**

---

#### ✅ What it includes:

- Your applications
- Virtual machines
- Databases
- Configurations
- Users and permissions

# Sustainability

**Sustainability in the cloud** means using cloud resources in a way that **reduces environmental impact**, especially by lowering **energy consumption and carbon emissions**.


For example, a development environment that runs only during business hours can be automatically shut down overnight and on weekends. This practice reduces unnecessary consumption while still meeting team needs.
