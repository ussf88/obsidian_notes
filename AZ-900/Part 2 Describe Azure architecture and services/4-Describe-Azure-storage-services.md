# Describe Azure storage accounts

![[Pasted image 20260830201624.png]]

- A storage account provides a unique namespace for your Azure Storage data that's accessible from anywhere in the world over HTTP or HTTPS.
- Account types determine the possible properties of the underlying storage.

![[Pasted image 20260830201809.png]]

- Endpoints to access your storage services are constructed like this:

![[Pasted image 20260830202623.png]]

# Describe Azure storage redundancy

Azure Storage keeps multiple copies of data to protect against hardware failures, outages, etc. Redundancy choices determine availability, durability, and cost.

When choosing a redundancy option, you need to answer 3 questions:

- How is data replicated in the primary region?
  - **LRS (Locally Redundant Storage):** replicates your data three times within a single datacenter (multiple racks).
  - **ZRS (Zone-Redundant Storage):** for AZ-enabled regions, it replicates data 3 times across 3 different availability zones.

- Is data replicated in a secondary region?
  - Secondary region is based on region pairs.
  - **GRS (Geo-Redundant Storage):** LRS in both regions.

![[Pasted image 20260830202756.png]]

  - **GZRS (Geo-Zone-Redundant Storage):** ZRS in the primary region and LRS in the secondary region.

![[Pasted image 20260830202817.png]]

- Do you need read access to the secondary region in case the primary stops working?
  - GRS and GZRS protect against regional outages by replicating data to a secondary location.
  - To read secondary-region data before failover, enable **Read-Access Geo-Redundant Storage (RA-GRS)** or **Read-Access Geo-Zone-Redundant Storage (RA-GZRS)**.
  - The data in your secondary region may not be up to date due to RPO.
  - The interval between the most recent writes to the primary region and the last write to the secondary region is known as the **Recovery Point Objective (RPO)**.

# Describe Azure storage services

![[Pasted image 20260830202922.png]]

- **Azure Blobs:** A massively scalable object store for large volumes of text and binary data. Also includes support for big data analytics through Data Lake Storage Gen2.
  - **Hot access tier:** Optimized for storing data that is accessed frequently (for example, images for your website).
  - **Cool access tier:** Optimized for data that is infrequently accessed and stored for at least 30 days (for example, invoices for your customers).
  - **Cold access tier:** Optimized for storing data that is infrequently accessed and stored for at least 90 days.
  - **Archive access tier:** Appropriate for data that is rarely accessed and stored for at least 180 days, with flexible latency requirements (for example, long-term backups).
- **Azure Files:** Managed file shares for cloud or on-premises deployments.
- **Azure Queues:** A messaging store for reliable messaging between application components.
- **Azure Disks:** Block-level storage volumes for Azure VMs.
- **Azure Tables:** NoSQL table option for structured, non-relational data.

# Identify Azure data migration options

Understand how to get your data into Azure. Azure supports both real-time migration of infrastructure, applications, and data using Azure Migrate, as well as asynchronous migration of data using Azure Data Box.

![[Pasted image 20260830203208.png]]

## Azure Migrate

Azure Migrate is a service that helps you migrate from an on-premises environment to the cloud over the internet.

## Azure Data Box

Azure Data Box can be used to import data into Azure or export data from Azure.

Azure Data Box is a physical migration service that helps transfer large amounts of data in a quick, inexpensive, and reliable way.

The secure data transfer is accelerated by shipping you a proprietary Data Box storage device that has a maximum usable storage capacity of 80 terabytes. The Data Box is transported to and from your datacenter via a regional carrier. A rugged case protects and secures the Data Box from damage during transit.

If you're transferring data into Azure, the data is automatically uploaded once Microsoft receives the Data Box back.

# Identify Azure file movement options

In addition to large-scale migration using services like Azure Migrate and Azure Data Box, Azure also has tools designed to help you move or interact with individual files or small file groups. Among those tools are AzCopy, Azure Storage Explorer, and Azure File Sync.

![[Pasted image 20260830203307.png]]

## AzCopy

AzCopy is a command-line utility that you can use to copy blobs or files to or from your storage account.

## Azure Storage Explorer

Azure Storage Explorer is a standalone app that provides a graphical interface to manage files and blobs in your Azure Storage Account. It works on Windows, macOS, and Linux operating systems and uses AzCopy on the backend.

## Azure File Sync

A **synchronization service**, not a copy tool.

Use it when:

- You have an on-premises file server.
- You want Azure Files to stay synchronized with it.
