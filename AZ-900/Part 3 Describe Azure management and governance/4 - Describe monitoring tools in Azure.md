In this module, you’ll be introduced to tools that help you monitor your environment and applications
# Describe the purpose of Azure Advisor
Azure Advisor evaluates your Azure resources and makes recommendations to help you improve reliability, security, performance, and cost efficiency. Think of it as a personalized best-practices guide built into the Azure portal. Each recommendation includes a suggested action you can take right away, postpone, or dismiss.
##  Describe Azure Service Health
Azure Service Health helps you stay informed about the health of Azure itself and the specific resources you run. It combines three views that narrow in scope from global down to individual resources.
![[Pasted image 20260829012744.png]]
## Describe Azure Monitor
- Azure Monitor is a platform for collecting, analyzing, and acting on data from your Azure resources and applications. It works with Azure, on-premises, and multicloud environments.
- Azure Monitor gathers logs and metrics from your applications, operating systems, and network layers, stores that data centrally, and makes it available through dashboards, queries, and alerts.
- **Log Analytics** is the tool in the Azure portal where you write and run queries against the data Azure Monitor collects.
- **Azure Monitor Alerts** notify you when Azure Monitor detects that a condition you defined has been met. You create an alert rule that specifies the condition, and an action group that controls who gets notified and what happens next.
- Application Insights is an Azure Monitor feature that monitors the performance and usage of your web applications, whether they run in Azure, on-premises, or in another cloud. it can monitor 
	- Request rates, response times, and failure rates
	- Dependency calls and their performance
	- Page load times, user counts, and session trends
- ```mermaid
flowchart LR
    subgraph SH["Azure Service Health"]
        direction TB
        SH_TITLE["Azure Service Health"]
        SH_DESC["Tracks Azure platform outages"]
        SH_TITLE --- SH_DESC
    end

    subgraph MON["Azure Monitor"]
        direction TB
        M_TITLE["Azure Monitor"]
        M_DESC["Collects resource telemetry data"]
        M_TITLE --- M_DESC
        M_DESC --> INS["Application Insights"]
        M_DESC --> LOG["Log Analytics"]
    end

    subgraph ADV["Azure Advisor"]
        direction TB
        A_TITLE["Azure Advisor"]
        A_DESC["Recommends best practice optimizations"]
        A_TITLE --- A_DESC
    end
```