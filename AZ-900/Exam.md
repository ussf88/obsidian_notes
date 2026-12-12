- Elasticity refers to the ability to scale resources as needed, such as during business hours, to ensure that an application can keep up with demand, and then reducing the available resources during off-peak hours. 
- Agility refers to the ability to deploy new applications and services quickly. 
- High availability refers to the ability to ensure that a service or application remains available in the event of a failure. 
- Geo-distribution makes a service or application available in multiple geographic locations that are typically close to your users.
- Paas and Iaas : pay as you go , Saas : subscription recuring
- An Availability Set does not nessecarly provision identical vms 
-  Kubernetes (and AKS) actually provisions and runs the compute processes hosting your application
- azure blob can serve as backup storage for db files , vm snapshots etc...
- **1. Microsoft Entra ID (Standard / Cloud-Native)**

	- Designed for modern cloud apps.
    
	- Speaks modern web protocols: **OAuth 2.0, OpenID Connect, SAML**.
    
	- It does **not** support traditional Windows domain join, LDAP queries, or Kerberos authentication.
- **2. Microsoft Entra Domain Services (The Legacy Bridge)**
	
	- Designed for older "lift-and-shift" apps moved into Azure VMs that still demand old-school enterprise features like **Domain Join, Group Policy, LDAP, and Kerberos/NTLM**.
	    
	- Instead of forcing you to build Windows Server VMs, install Domain Controller software, and patch them, Microsoft provides this as a **managed service** (you click enable, and Microsoft manages the domain controllers behind the scenes).
- **A budget is an informational threshold, NOT a hard operational spending limit.**

	- **Budgets do not stop your resources.** If your monthly budget is $500 and your usage hits $501, Azure does **not** shut down your VMs, delete your databases, or stop network traffic. Your services keep running, and your bill keeps increasing.
	    
	- **Its purpose is tracking and triggering alerts.** A budget defines the target spending limit you want to stay under so Azure can calculate percentages (e.g., 50%, 80%, 100%, or forecasted to hit 110%).
	- **Budgets:** A planned monetary limit assigned to a scope (like a Subscription or a Resource Group) against which actual and forecasted costs are evaluated.
- **Cost Alerts:** Notifications fired automatically when spending breaches a defined condition. Microsoft tests three specific types of Cost Management alerts:
	
	- **Budget Alerts:** Triggers when actual spending (or forecasted spending) reaches a percentage of your set budget (e.g., "Send an email to the lead engineer when costs reach 80%").
	    
	- **Credit Alerts:** Triggers when prepaid Azure consumption credits (monetary commitment) are running low.
	    
	- **Department Spending Quota Alerts:** Triggers for enterprise agreements when department-level spending thresholds are crossed.
- Azure Cost Management allows you to create and manage cost and usage budgets by monitoring resource demand trends, consumption rates, and cost patterns. It also allows you to use historical data to generate reports and forecast future usage and expenditures.
- data in is always free , data out (either from portal as admin or from your saas app to customers) is paid per GB
- Health advisories are issues that require that you take proactive action to avoid service interruptions ( within azure service health)
- You need to ensure that Azure virtual machines can be deployed only if they have four or less virtual processors.What should you implement?
- Azure files are accessed via their SMB or NFS
- Application Insights is a feature of Azure Monitor that allows you to monitor running applications, automatically detect performance anomalies, and use built-in analytics tools to see what users do on an app.
- policy used to check compliance of created resources , if respurces already created before policy and violates policy , it's not dleeted or anything but fllaged in policy dashboard as non complient , however if the resource comes after polciy and policy type is Deny , the resource is denied , can't be created , if it's Audit type it' allows you to create it , also **Modifications / Updates:** If an existing resource violates a `Deny` policy, any future attempt to edit, reconfigure, or redeploy that resource will be blocked until the violation is resolved.
- **Microsoft Entra Connect Sync** (formerly Azure AD Connect sync) is the tool used to synchronize on-premises Active Directory Domain Services (AD DS) user identities, groups, and credentials to Microsoft Entra ID (formerly Azure AD), creating **hybrid identities**.
- While Application Insights is a component under the Azure Monitor umbrella, their roles in the architecture are strictly divided:

	- **Azure Monitor (Autoscale Engine):** Provides the actual autoscaling service (**Azure Monitor Autoscale**). It defines the rules, evaluates threshold metrics (e.g., CPU percentage, memory, queue depth), and executes the scale-out/scale-in actions on the target resource (such as App Services or Virtual Machine Scale Sets).
    
	- **Application Insights (Telemetry / APM):** An Application Performance Monitoring feature that collects logs, traces, exceptions, and live request performance from your application code. While an Azure Monitor autoscale rule _can_ consume telemetry emitted by Application Insights, Application Insights itself does **not** have an autoscaling engine and cannot scale resources up or down.
	- Azure Monitor Autoscale is specifically designed to manage **horizontal scaling** (adding or removing identical instances) based on schedule or performance metrics (CPU, memory, request count)
- Action groups are the notification backbone for Azure alerts—you set them up once and reuse them across multiple alert rules.
- Action groups are reusable notification channels that you attach to alert rules, so the same team can be notified by multiple different alerts.
-  there are 2 types of alerts , budgets alerts in cost management , and monitoring alerts in monitor , which can be :
	- **Service Health Alerts:** Notify about Microsoft-side events—unplanned cloud outages, planned maintenance windows, or security advisories affecting your region/services.
	    
	- **Activity Log Alerts:** Notify about management events performed inside your subscription—such as someone creating, modifying, or deleting a resource.
	    
	- **Metric Alerts:** Check numerical time-series performance data in real time against a threshold—such as VM CPU usage $> 80\%$ or memory spikes.
	    
	- **Log Alerts (Log Analytics):** Evaluate complex queries written in KQL (Kusto Query Language) against centralized workspace logs—such as finding repeated HTTP 500 error patterns across multiple services.
    
	- **Application Insights Alerts:** Focus directly on application-layer diagnostics—such as response times, failed client requests, page load exceptions, or availability ping tests.
- **Azure Container Instances (ACI)** = **run a container directly**
- **Azure Container Apps (ACA)** = **run a containerized application with scaling and app-management features**