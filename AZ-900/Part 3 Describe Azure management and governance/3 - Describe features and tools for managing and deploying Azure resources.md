This module introduces you to features and tools for managing and deploying Azure resources.
# Describe tools for interacting with Azure
![[Pasted image 20260827234725.png]]
- **Azure CLI** is a cross-platform command-line tool using standard Unix-style commands (starting with `az`) that outputs raw JSON, making it ideal for Linux environments, Bash scripts, and CI/CD pipelines. (installed)

- **Azure PowerShell** is an official module of cmdlets using a strict `Verb-Noun` format (such as `New-AzVM`) that outputs structured .NET objects, making it ideal for Windows administrators and PowerShell-based automation pipelines. (installed)

- **Azure Cloud Shell** is a browser-accessible, pre-authenticated terminal hosted in Azure that requires zero local installation and comes pre-loaded with both Azure CLI and Azure PowerShell, using an attached Azure Storage account to save your scripts. (from web ui)
- **Azure Cloud Shell is the hosting container / environment:** It is simply the interactive terminal in your browser. It does not have its own unique command syntax; it is just a cloud workstation.
    
- **Azure CLI and Azure PowerShell are the executable tools inside it:** When Cloud Shell opens, you are prompted to pick an environment—**Bash** (which comes with Azure CLI pre-installed) or **PowerShell** (which comes with Azure PowerShell cmdlets pre-installed).
## Describe the purpose of Azure Arc
![[Pasted image 20260827235357.png]]
## Describe Azure Resource Manager and Azure ARM templates
- When a user sends a request from any of the Azure tools, APIs, or SDKs, Azure Resource Manager receives the request. Azure Resource Manager authenticates and authorizes the request. Then, Azure Resource Manager sends the request to the Azure service, which takes the requested action. You see consistent results and capabilities in all the different tools because all requests are handled through the same API.
- ![[Pasted image 20260827235542.png]]
-  A Resource Manager template is a JSON file that defines what you want to deploy to Azure.
- Infrastructure as code (IaC) means managing infrastructure through code and templates instead of manual configuration. At a fundamentals level, this can start with Azure CLI or Azure PowerShell and grow into repeatable environment deployments by using Azure Resource Manager templates and Bicep.
- Bicep is a declarative language for deploying Azure resources through ARM. Compared to JSON ARM templates, Bicep is generally simpler and more concise.
- these files can be passed through the cli commands or rest api etc ...