# Describe factors that can affect costs in Azure
![[Pasted image 20260826223530.png]]
- Resource type examples:
	-  With a storage account, you choose options that affect the price, such as the type of data stored (for example, blob storage for files and images), how fast you need to access it, how many backup copies to keep, and which region to use. Creating the same storage account in different regions may show different costs and changing any of the settings may also impact the price.

	- With a virtual machine (VM), you may have to consider licensing for the operating system or other software, the processor and number of cores for the VM, the attached storage, and the network interface. Just like with storage, provisioning the same virtual machine in different regions may result in different costs.
- Consumption :
	- Azure offers pay-as-you-go , youy pay how much you used in each payment cycel (like wtaer or elec)
	- Azure also offers discount options for predictable workloads. With Reservations, you can commit to specific resources for one- or three-year terms to reduce cost. Reservations can apply to services such as virtual machines, databases, and storage.
	- If you have workloads that can handle interruptions, such as a batch data processing job, Azure Spot Virtual Machines can help reduce cost further. Spot pricing uses unused Azure capacity at lower prices, but those workloads can be evicted when Azure needs the capacity back.
	- Savings Plan ; you commit to spend an amount of money for compyte per hour , like i'll pay 2$/hour for 1 year for compute , and then you gte access to a list of eligble discounted vms
	- ![[Pasted image 20260826223926.png]]
- Maintenance
	- The flexibility of the cloud makes it possible to rapidly adjust resources based on demand. Using resource groups can help keep all of your resources organized. To control costs, it’s important to maintain your cloud environment. For example, every time you provision a VM, additional resources such as storage and networking are also provisioned. If you deprovision the VM, those additional resources may not deprovision at the same time, either intentionally or unintentionally. By keeping an eye on your resources and making sure you’re not keeping around resources that are no longer needed, you can help control cloud costs.
- Geography :
	- The cost of power, labor, taxes, and fees vary depending on the location. Due to these variations, Azure resources can differ in costs to deploy depending on the region.

	- Network traffic is also impacted based on geography. For example, it’s less expensive to move information within Europe than to move information from Europe to Asia or South America.
-  Subscription type
	- Some Azure subscription types also include usage allowances, which affect costs. For example, an Azure free trial subscription provides access to a number of Azure products that are free for 12 months. It also includes credit to spend within your first 30 days of sign-up. You'll get access to more than 25 products that are always free (based on resource and region availability).

- Azure Marketplace

	- Azure Marketplace lets you purchase Azure-based solutions and services from third-party vendors. This could include a preconfigured web server, a virtual machine with specialized software already installed, or a managed backup solution. When you purchase products through Azure Marketplace, you may pay for not only the Azure services that you’re using, but also the services or expertise of the third-party vendor. Billing structures are set by the vendor.
# Explore the pricing calculator
-  helps you estimate potential Azure expenses. You can access it online and build out a configuration (is for information purposes only. The prices are only an estimate)
# Describe the Microsoft Cost Management tool
- Cost Management is a set of tools that helps organizations analyze, monitor, and manage Azure costs to avoid accidents where you may accidently provision new resources for example
- Cost Management provides the ability to quickly check Azure resource costs, create alerts based on resource spend, and create budgets that can be used to automate management of resources.
![[Pasted image 20260826224903.png]]

# Describe the purpose of tags
- One way to organize related resources is to place them in their own subscriptions. You can also use resource groups to manage related resources. Resource tags are another way to organize resources. Tags provide extra information, or metadata, about your resources.
![[Pasted image 20260826225124.png]]
- A resource tag consists of a name and a value. You can assign one or more tags to each Azure resource. ( example Env : Prod , Cost: High etc....)

# Describe cost optimization options in Azure
Use this quick decision pattern:

- Choose Reservations for predictable, long-running workloads with stable resource needs.
- Choose Azure savings plan for compute when usage is steady but you need more flexibility across compute services.
- Choose Spot pricing for fault-tolerant or interruptible workloads where lowest cost is the top priority.
- 