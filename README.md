# Azure SOC Lab

## Objective

Built a Security Operations Center (SOC) lab environment in Microsoft Azure to simulate real-world security monitoring, threat detection, and incident response workflows. This project demonstrates hands-on experience with cloud SIEM deployment, log ingestion, and security analytics.

## Skills Demonstrated

- Cloud security architecture and deployment (Microsoft Azure)
- SIEM deployment and configuration (Microsoft Sentinel)
- Log Analytics workspace setup and log ingestion
- Windows security event collection via Data Collection Rules (DCR)
- Network segmentation and secure remote access (Azure Bastion)
- Infrastructure as Code (ARM Templates)
- KQL (Kusto Query Language) for security analytics

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Resource Group: RG-SOC-LAB              │
│                    Region: North Europe                  │
│                                                         │
│  ┌─────────────────┐    ┌──────────────────────────┐    │
│  │  Virtual Network │    │  Log Analytics Workspace  │    │
│  │  vnet-soc-labs   │    │  logss-soc-lab            │    │
│  │  10.0.0.0/16     │    │                          │    │
│  │                  │    │  ┌──────────────────────┐ │    │
│  │  ┌────────────┐  │    │  │ Microsoft Sentinel   │ │    │
│  │  │ Default    │  │    │  │ (SecurityInsights)   │ │    │
│  │  │ Subnet     │  │    │  └──────────────────────┘ │    │
│  │  └────────────┘  │    └────────────┬─────────────┘    │
│  └────────┬─────────┘                 │                  │
│           │                           │                  │
│  ┌────────┴─────────┐    ┌────────────┴─────────────┐    │
│  │  Azure Bastion   │    │  Data Collection Rule     │    │
│  │  (Developer SKU) │    │  DCR-windowsss            │    │
│  │  Secure RDP/SSH  │    │  Windows Security Events  │    │
│  └──────────────────┘    └──────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

| Component | Resource Name | Purpose |
|-----------|--------------|---------|
| **Resource Group** | `RG-SOC-LAB` | Contains all SOC lab resources |
| **Virtual Network** | `vnet-soc-labs` | Network isolation for lab VMs (10.0.0.0/16) |
| **Azure Bastion** | `vnet-soc-labs-bastion` | Secure remote access to VMs without public IPs |
| **Log Analytics Workspace** | `logss-soc-lab` | Centralized log collection and query engine |
| **Microsoft Sentinel** | `SecurityInsights(logss-soc-lab)` | Cloud-native SIEM for threat detection & response |
| **Data Collection Rule** | `DCR-windowsss` | Collects Windows Security Events from monitored VMs |

## Setup & Deployment

### Prerequisites
- Azure subscription
- Azure CLI or Azure Portal access

### Deploy via ARM Template
```bash
# Create the resource group
az group create --name RG-SOC-LAB --location northeurope

# Deploy the infrastructure
az deployment group create \
  --resource-group RG-SOC-LAB \
  --template-file arm-templates/template.json
```

### Manual Setup
1. Create a Resource Group in North Europe
2. Deploy a Virtual Network with a default subnet
3. Enable Azure Bastion for secure VM access
4. Create a Log Analytics Workspace
5. Enable Microsoft Sentinel on the workspace
6. Configure Data Collection Rules for Windows Security Events

## Lab Components

### Microsoft Sentinel (SIEM)
- Deployed as the primary SIEM solution on top of Log Analytics
- Configured to ingest and analyze security events
- Enables creation of analytics rules, workbooks, and automated responses

### Log Analytics Workspace
- Central repository for all security logs
- Configured with 30-day retention
- Pre-built saved searches for log management and security analysis
- Supports KQL queries for threat hunting

### Data Collection Rule (Windows Events)
- Collects Windows Security Events from monitored VMs
- Streams data directly to the Log Analytics workspace
- Tagged and managed by Sentinel

### Azure Bastion
- Developer SKU for cost-effective secure access
- Eliminates need for public IPs on lab VMs
- Provides RDP/SSH access through the Azure Portal

## Technologies Used

- **Microsoft Azure** — Cloud platform
- **Microsoft Sentinel** — Cloud-native SIEM & SOAR
- **Log Analytics Workspace** — Log ingestion and KQL query engine
- **Azure Bastion** — Secure remote access
- **Azure Virtual Network** — Network segmentation
- **Data Collection Rules** — Windows event log collection
- **ARM Templates** — Infrastructure as Code
- **KQL** — Kusto Query Language for security analytics

## Author

**Mahir Tawer**
