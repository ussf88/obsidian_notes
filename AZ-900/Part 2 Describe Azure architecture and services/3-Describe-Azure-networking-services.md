we explore capabilities for communication within Azure resources, between Azure and on-premises environments, and across internet-connected clients.

# Networking Concepts

##### ✅ Private IP

- Used **inside** a network (like inside a VNet).
- Not directly reachable from the internet.
- Examples: `10.0.0.4`, `192.168.1.10`, `172.16.5.20`

##### ✅ Public IP

- Reachable from the internet (if allowed by rules).
- Azure resources can have public IPs (VMs, Load Balancer, etc.).

![[Pasted image 20260830195136.png]]



#### CIDR notation (the “/16”, “/24” stuff)

Azure VNets and subnets are defined using CIDR blocks like:

- `10.0.0.0/16` → big network (65,536 addresses)
- `10.0.1.0/24` → smaller network (256 addresses)

##### Why you need this:

Because Azure asks you to define:

- **VNet address space** (big range)
- **Subnets** (smaller ranges inside it)

**Rule of thumb:** Bigger `/number` = smaller network  
`/24` is smaller than `/16`.

### VNet and Subnets

A VNet is Azure's version of a private network. Resources inside a VNet can communicate with each other.

Inside a VNet you can have different subnets.

Resources in different VNets by default cannot talk to each other, but that's overridable.

**By default, resources in different subnets inside the same VNet can communicate with each other.** Subnets _do matter_, but mostly for **organization, security, and routing control**.

A **VNet** is like a building.  
**Subnets** are like floors or departments.

You create subnets to:

- Separate workloads (web tier vs DB tier)
- Apply different security rules (NSGs)
- Control routing

Example:

```text
VNet: 10.0.0.0/16
  - Subnet-Web: 10.0.1.0/24
  - Subnet-DB: 10.0.2.0/24
```

# Azure virtual networking

Azure virtual networks provide the following key networking capabilities:

## Isolation and segmentation

- You can create multiple isolated VNets.
- For a VNet, you define a private address range. This range is not internet-routable and exists only privately.
- That range can be divided into subnets, where each subnet gets a smaller range.

## Internet communications

- You can enable incoming connections from the internet by assigning a public IP address to an Azure resource, or by putting the resource behind a public load balancer.
- in cloud infrastructure, a Load Balancer also acts as a **front door and networking proxy**.
- Putting a database( or other resources) behind a load balancer is a very common pattern in cloud architecture.

## Communicate between Azure resources

Two ways of doing it:

- Through VNet: resources in the same VNet can communicate, and also some special services like App Service Environment for Power Apps, Azure Kubernetes Service, and Azure virtual machine scale sets.
- Through service endpoint: services like Azure SQL DB and other PaaS services can be configured to only accept incoming requests from a specific private VNet.

## Communicate with on-premises resources

Azure VNet lets you link on-prem resources with Azure resources in a two-way bidirectional way. Three choices:

- **Point-to-site VPN:** lets you create a secure connection to an Azure VNet **from an individual client computer**. The connection is started from that client. It initiates an encrypted VPN, travels over the internet, and connects only one PC to Azure.
- **Site-to-site VPN:** lets you connect your on-prem network to an Azure private VNet. Azure can appear like a local network. Your **on-prem network** and an **Azure virtual network** connect using VPN gateways. It travels over the internet and connects the whole network to Azure.
- **Azure ExpressRoute:** provides dedicated private connectivity to Azure that doesn't travel over the internet.

ExpressRoute is useful for environments where you need greater bandwidth and even higher levels of security. It connects the whole network to Azure.

## Route network traffic

- By default Azure routes traffic automatically.
- You can customize it using route tables, BGP, and UDR.

## Filter network traffic

To filter and allow/deny packets between subnets, there are two options:

- **Network security groups:** a group of resource rules for what to accept and what not to accept based on IP, etc.
- **Network virtual appliances:** special VMs acting like a firewall for more control.

## Connect virtual networks

You can link virtual networks together by using virtual network peering.

Peering allows two virtual networks to connect directly to each other. Network traffic between peered networks is private and travels on the Microsoft backbone network, never entering the public internet.

Peering enables resources in each virtual network to communicate with each other. These virtual networks can be in separate regions, which lets you create a global interconnected network through Azure.

# Describe Azure virtual private networks

A VPN uses an encrypted tunnel to connect 2 private networks.

### VPN gateway

- A gateway is an entry/exit point between two different systems.
- Azure VPN Gateway is the door between on-prem and Azure VNet.
- It's deployed on a subnet of the VNet and enables point-to-site, site-to-site, and network-to-network connections.
- You can deploy only one VPN gateway in each virtual network. However, you can use one gateway to connect to multiple locations, which includes other virtual networks or on-premises datacenters.
- When setting up a VPN gateway, you must specify the type of VPN, either:
  - policy-based: specifies statically the IP addresses of packets that should be encrypted
  - route-based
### LocalNtework Gateway :
- Imagine your company has a physical office with its own servers and computers—that’s your **on-premises network**. At the same time, you have resources running up in Microsoft’s cloud—that’s your **Azure virtual network**.

- To get them to talk to each other securely over the internet, you build a **Site-to-Site VPN**, which is just a secure, encrypted tunnel connecting your office router to the cloud.

- Because Azure lives entirely in the cloud, it can't physically touch your office. So, to configure the tunnel, Azure forces you to create specific software objects to represent both ends:

	1. **Virtual Network Gateway:** This sits _inside_ Azure and acts as Azure's door/router for the tunnel.
    
	2. **Local Network Gateway:** Despite the word "local," this is an object **inside Azure**. You feed it your physical office's public IP address and network range so Azure knows where the other side of the tunnel is. It's essentially Azure's digital placeholder or map pointer representing your real-world office.


### High availability

To keep VPN Gateway highly available, these are the options:

- Active/Standby: the default when you deploy a VPN gateway

![[Pasted image 20260830200025.png]]

- Active/Active

![[Pasted image 20260830200041.png]]

- If AZ enabled:

![[Pasted image 20260830200058.png]]

# Describe Azure ExpressRoute

It lets you connect your on-premises environment to Microsoft cloud securely without going through the public internet.

It uses a connectivity provider (like your ISP or someone else; it's hardware-based).

![[Pasted image 20260830200140.png]]

You can enable ExpressRoute Global Reach to exchange data across your on-premises sites by connecting your ExpressRoute circuits.

For example, suppose you have an office in Asia and a datacenter in Europe, both with ExpressRoute circuits connecting them to the Microsoft network. You can use ExpressRoute Global Reach to connect those two facilities, allowing them to communicate without transferring data over the public internet.

# Describe Azure DNS

**Which Azure service hosts DNS domains?**

- ✅ Azure DNS

**What does DNS do?**

- ✅ Resolves names to IP addresses

|**Record**|**Points To**|**Primary Purpose**|
|---|---|---|
|**A / AAAA**|IP Address (IPv4 / IPv6)|Point domain directly to a web server/VM.|
|**CNAME**|Domain Name|Alias one domain to another (e.g., PaaS app URL).|
|**MX**|Mail Server Domain|Route incoming emails.|
|**TXT**|Plain Text String|Domain verification & email anti-spam security.|
|**NS**|Authoritative DNS Server|Delegates DNS management for the domain.|

## Alias records

Azure DNS also supports alias record sets. You can use an alias record set to refer to an Azure resource, such as an Azure public IP address, an Azure Traffic Manager profile, or an Azure Content Delivery Network (CDN) endpoint.

If the IP address of the underlying resource changes, the alias record set seamlessly updates itself during DNS resolution. The alias record set points to the service instance, and the service instance is associated with an IP address.
